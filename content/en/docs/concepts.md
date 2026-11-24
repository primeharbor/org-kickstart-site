---
title: Concepts
description: Key concepts and architecture behind Org Kickstart.
weight: 4
---

## AWS Organizations Structure

Org Kickstart manages resources in two AWS accounts simultaneously using Terraform's
multi-provider pattern:

- **Management (Payer) Account** — Where Terraform runs. Contains the Organization,
  OUs, SCPs, RCPs, Declarative Policies, CloudTrail, and SSO/Identity Center.
- **Security Account** — A dedicated account that is Delegated Administrator for
  GuardDuty, Inspector, Security Hub, CloudFormation StackSets, and optionally SSO.

## Required Organizational Units

Four OUs are always created and cannot be disabled:

| OU | Purpose |
|----|---------|
| `Governance` | Security and payer accounts |
| `Workloads` | Production workload accounts |
| `Sandbox` | Development accounts with more freedom |
| `Suspended` | Accounts pending closure |

## Policy Types

AWS Organizations supports three types of preventive controls, all managed by Org Kickstart:

| Type | Abbreviation | Scope |
|------|-------------|-------|
| Service Control Policies | SCP | What IAM principals can do |
| Resource Control Policies | RCP | What can be done to resources |
| Declarative Policies | DP | Baseline configuration of AWS services (EC2 only) |

All three are defined using the same Terraform structure and support `.tftpl` templating.

## Security Services

Org Kickstart enables the following security services org-wide, with the Security Account
as delegated administrator, through [`security_hub_configuration`](../security-hub-2/):

- **Security Hub 2.0** — Aggregated security findings, enabled via a `SECURITYHUB_POLICY`
  organization policy.
- **Inspector** — Vulnerability management, enabled via an `INSPECTOR_POLICY` organization
  policy.
- **GuardDuty** — Threat detection (`enable_threat_detection`), with
  `auto_enable_organization_members = "ALL"`.

### Why org-wide policies instead of per-region, per-account resources

Earlier versions used a `security_services` module that was instantiated once per region
and managed GuardDuty and Macie in each account. Every `terraform plan` had to make roughly
*N API calls × regions × accounts*, which gets large fast: plans slowed down and ran into API
throttling as the org grew.

AWS now has better ways to do this. Organization policies and delegated-admin auto-enable
let AWS fan the configuration out to every account and region, so Terraform only manages a
handful of org-level resources. Org Kickstart is opinionated about using those, and the
per-region module was removed. See [Migrating off the legacy security services module](../security-hub-2/#migrating-off-the-legacy-security-services-module).

Macie is no longer managed by Org Kickstart (only the optional `macie_bucket_name` findings
bucket remains).

## Audit Role

A cross-account audit role is deployed to every account via CloudFormation StackSets.
The role trusts the Security Account, allowing centralized read access for security
tools and audits without needing IAM users in every account.

## Account Factory Pattern

New AWS accounts are defined in the `accounts` map in tfvars. The account module
handles everything automatically:

1. Creates the AWS Organizations account
2. Places it in the correct OU
3. Assigns SSO access (via Identity Center group and Permission Set)
4. Sets billing, operations, and security alternate contacts
5. Creates a budget with alert thresholds
6. Applies SCPs/RCPs/Declarative Policies inherited from the parent OU
