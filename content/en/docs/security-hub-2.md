---
title: Security Hub 2.0
description: Configure Security Hub 2.0 prerequisites with the security_hub_configuration block.
weight: 6
---

AWS Security Hub 2.0 is a redesigned version of Security Hub with improved org-wide management,
centralized policy controls, and a built-in cost estimator. Org Kickstart can configure the
management-account prerequisites needed to enable Security Hub 2.0 in your delegated admin
(security) account.

## What Org Kickstart configures

When `security_hub_configuration` is set in your tfvars, Org Kickstart creates:

| Sub-flag | Resource created | Default |
|----------|-----------------|---------|
| `create_cost_estimation_role` | `AwsSecurityHubCostEstimatorCrossAccountRole` IAM role in the management account | `true` |
| `create_org_delegation_policy` | AWS Organizations resource policy granting the security account org-level delegation | `true` |

The full Security Hub 2.0 configuration (standards, controls, aggregation) is managed from the
delegated admin (security) account — Org Kickstart only handles the management-account prerequisites.

## Prerequisites

- Security Hub 2.0 must be enabled in the security account (delegated admin).
- The security account must already be delegated administrator for `securityhub.amazonaws.com`
  (handled by `security_services.disable_securityhub = false` in the existing Security Hub 1.x config,
  or manually via the console / AWS CLI).

## Configuration

Add the `security_hub_configuration` block inside your `organization` object:

```hcl
security_hub_configuration = {
  enable_security_hub_2        = true
  create_cost_estimation_role  = true   # default when block is present
  create_org_delegation_policy = true   # default when block is present
  enable_threat_detection      = true   # default when block is present
  aggregation_region           = "us-east-1"
}
```

Omit the block entirely to skip all Security Hub 2.0 setup. When the block is present, each
boolean sub-field defaults to `true` if not explicitly specified.

## Cost Estimation Role

The `AwsSecurityHubCostEstimatorCrossAccountRole` IAM role allows the Security Hub 2.0
cost estimator in your security (delegated admin) account to read AWS Cost Explorer data
from the management account. This gives you accurate org-wide cost projections in the
Security Hub 2.0 console without switching accounts.

**Role details:**

| Attribute | Value |
|-----------|-------|
| Role name | `AwsSecurityHubCostEstimatorCrossAccountRole` (exact name required by AWS) |
| Created in | Management (payer) account |
| Trusted principal | `AWSServiceRoleForSecurityHub` in the security account |
| Permission | `ce:GetCostAndUsage` |

After Terraform creates the role, navigate to the
[Security Hub 2.0 Cost Estimator](https://console.aws.amazon.com/securityhub/v2/home#/costEstimator)
in the security account to verify the cross-account connection is working. See the
[AWS setup guide](https://docs.aws.amazon.com/securityhub/latest/userguide/setting-up-cross-account-access.html)
for troubleshooting steps.

## Organization Delegation Policy

Security Hub 2.0 requires an AWS Organizations resource policy granting the security
(delegated admin) account permission to read and manage Security Hub policies org-wide.

Org Kickstart creates this policy with the exact statement set required by AWS. The policy
is structured so that additional service delegations can be appended in future releases
without replacing existing statements.

**Actions granted to the security account:**

- `organizations:ListRoots` (on `*`)
- Describe / List organization structure (accounts, OUs, roots, parents, children, tags)
- Read and mutate Security Hub and Inspector policy types
- Tag/untag Security Hub and Inspector policies

The policy trusts the security account root principal (`arn:aws:iam::<security_account_id>:root`),
scoped to resources within your organization.

> **Note:** `aws_organizations_resource_policy` is a singleton per organization. If your
> organization already has a resource policy (e.g., from a previous deployment), Terraform will
> replace it with the one defined here. Review existing policies before enabling this flag.

## Parameter Reference

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `security_hub_configuration` | object | `null` | Top-level block. Absent = no action. |
| `enable_security_hub_2` | bool | `false` | Reserved for future Security Hub 2.0 configuration resources. |
| `create_cost_estimation_role` | bool | `true` | Create the cost estimator cross-account IAM role. |
| `create_org_delegation_policy` | bool | `true` | Create the Organizations resource policy. |
| `enable_threat_detection` | bool | `true` | Reserved for future threat detection configuration. |
| `aggregation_region` | string | `"us-east-1"` | Region for Security Hub 2.0 aggregation (future use). |
