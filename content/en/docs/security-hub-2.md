---
title: Security Hub 2.0
description: Enable Security Hub 2.0 and Amazon Inspector org-wide with the security_hub_configuration block.
weight: 6
---

AWS Security Hub 2.0 is the redesigned version of Security Hub with improved org-wide
management, centralized policy controls, and a built-in cost estimator. It has an improved and generally discounted pricing model, and will be the org-kickstart preferred method going forward.

Org Kickstart configures:
* Security Hub 2.0 with the security account as the delegated admin
* Regional Aggregation
* The IAM Role required for Security Hub Cost Estimation via the console
* The creation of Security Hub and Inspector Organizational Policies to manage these two services
* The Organizations Resource Policy needed to configure the Security Hub and Inspector Organizational Policies from the Delegated Admin (the security) Account
* *Vulnerability Management* with Amazon Inspector, via the Organizational Policy
* *Threat Detection* with Amazon GuardDuty
  * Configure Delegated Administrator to the Security Account
  * Configure the Detector in every enabled region
  * Configure all new AWS accounts to be members in each region
  * Configures the GuardDuty additional services specified in `threat_detection_features`
* *Posture management* with Security Hub CSPM (v1)
  * Configures the regional aggregation
  * Configures the Centralized Configuration
  * Enables the specified Security Hub CSPM Standards


## Configuration

Add the `security_hub_configuration` block inside your `organization` object:

```hcl
security_hub_configuration = {
  enable_security_hub_2                = true
  enable_security_hub_for_all_accounts = true
  enable_inspector_for_all_accounts    = true
  # Amazon Inspector Lambda code scanning is billed separately from standard scanning.
  # Default is false — flip to true to opt in.
  enable_inspector_lambda_code_scanning = false
  create_cost_estimation_role          = true
  create_org_delegation_policy         = true
  enable_threat_detection              = true
  aggregation_region                   = "us-east-1"

  threat_detection_features = {
    enable_ebs_malware_scanning = true
    enable_eks_protection       = true
    enable_s3_protection        = true
    enable_lambda_protection    = true
    enable_rds_protection       = true
    enable_runtime_monitoring   = true
    # enable_eks_runtime_monitoring = true  # legacy — being deprecated in favor of RUNTIME_MONITORING
    # enable_ai_analyst             = true  # preview
  }

  enable_security_hub_cspm = true
  security_hub_cspm_enabled_standard_arns = [
    "arn:aws:securityhub:us-east-1::standards/aws-foundational-security-best-practices/v/1.0.0",
  ]
  # Opt individual controls out of every enabled standard. Discover IDs with
  # `aws securityhub list-security-controls --region <aggregation-region>`.
  security_hub_cspm_disabled_control_identifiers = [
    # "SSM.7",
  ]
}
```

The `threat_detection_features` fields default to `false`, so if that variable is absent that means threat detection is not managed. Each
`enable_*` flag set to `true` creates one `aws_guardduty_organization_configuration_feature`
resource per enabled region with `auto_enable = "ALL"`.

The `security_hub_cspm_enabled_standard_arns` is ignored when `enable_security_hub_cspm = false`.
The region in each ARN must match `aggregation_region`. You can discover other standard ARNs with
`aws securityhub describe-standards --region <aggregation-region>` from the delegated admin
account. See [Enabling Security Hub CSPM standards](#enabling-security-hub-cspm-standards)
below for the full details.

**Constraint:** `enable_security_hub_cspm = true` requires `enable_security_hub_2 = true`
(CSPM central configuration is driven from the v2 delegated admin) *and*
`security_services.disable_securityhub = true` (or the whole `security_services` block
to be absent) so the legacy `security_hub.tf` stack does not collide with the new CSPM
resources on the `aws_securityhub_organization_configuration` singleton. Both are
enforced by variable validations at plan time.



### What Org Kickstart configures

Everything below is driven by the `security_hub_configuration` block in your tfvars. Omit
the block entirely to skip all Security Hub 2.0 setup.

| Sub-flag | What gets created | Default |
|----------|-------------------|---------|
| `enable_security_hub_2` | Delegated admin (`aws_securityhub_organization_admin_account`), `aws_securityhub_account_v2` in the security + payer accounts, and `aws_securityhub_aggregator_v2` in the security account | `false` |
| `enable_security_hub_for_all_accounts` | Applies a SECURITYHUB_POKICY to the root OU to enable Security Hub v2. See [One-shot policies](#one-shot-policies-and-the-tri-state-flags) below | `null` (absent) |
| `enable_inspector_for_all_accounts` |  Applies a INSPECTOR_POKICY to the root OU to enable Amazon Inspector. See [One-shot policies](#one-shot-policies-and-the-tri-state-flags) below | `null` (absent) |
| `enable_inspector_lambda_code_scanning` | Whether the `EnableInspector` policy activates Amazon Inspector **Lambda code scanning** (source-code CVE scans — billed separately from Lambda standard/dependency scanning). Only meaningful when `enable_inspector_for_all_accounts = true`. When false, the policy explicitly disables `lambda_code_scanning` in ALL_SUPPORTED regions; Lambda standard scanning stays on either way | `false` |
| `create_cost_estimation_role` | `AwsSecurityHubCostEstimatorCrossAccountRole` IAM role in the management account | `true` |
| `create_org_delegation_policy` | AWS Organizations resource policy granting the security account org-level delegation | `true` |
| `enable_threat_detection` | Foundational GuardDuty: detector + delegated-admin registration + org auto-enroll config, per region on the security account | `false` |
| `threat_detection_features` | Sub-object of per-feature toggles for extended GuardDuty (S3 Protection, EKS audit logs, EBS malware scanning, RDS login events, Lambda protection, Runtime Monitoring). Each `enable_*` flag creates one `aws_guardduty_organization_configuration_feature` per enabled region with `auto_enable = "ALL"`. All fields default to `false` | `{}` |
| `aggregation_region` | Home region for the aggregator | `"us-east-1"` |
| `enable_security_hub_cspm` | Security Hub CSPM (Cloud Security Posture Management) driven from the v2 delegated admin: creates `aws_securityhub_finding_aggregator` (v1-style, required by Central Configuration), `aws_securityhub_organization_configuration` (`CENTRAL` mode), `aws_securityhub_configuration_policy.org_kickstart_standards`, and the Root OU association. See [Enabling Security Hub CSPM standards](#enabling-security-hub-cspm-standards) below | `false` |
| `security_hub_cspm_enabled_standard_arns` | List of standard ARNs enabled by the `org_kickstart_standards` configuration policy. AWS recommends including the AWS Foundational Security Best Practices ARN. Region in each ARN must match `aggregation_region`. Discover with `aws securityhub describe-standards` | `[]` |
| `security_hub_cspm_disabled_control_identifiers` | List of individual control identifiers (`IAM.6`, `EC2.9`, `SSM.7`, etc.) to opt out of within the enabled standards. Wired into the `org_kickstart_standards` policy's `security_controls_configuration.disabled_control_identifiers`. Discover with `aws securityhub list-security-controls` | `[]` |

`enable_security_hub_2`, `enable_threat_detection`, and `enable_security_hub_cspm`
default to `false` — you must explicitly opt in. The `create_*` flags default to `true`
when the block is present.

## One-shot policies and the tri-state flags

**The important gotcha:** the `SECURITYHUB_POLICY` and `INSPECTOR_POLICY` AWS Organizations
policies are **one-shot actions**. Attaching an *enable* policy turns the service on.
*Detaching* that enable policy does **not** turn it back off — the service stays enabled.
To actually disable a service you have to explicitly attach a *disable* policy.

Because of this quirk, whenever `security_hub_configuration` is present in tfvars Org
Kickstart always creates all four policies as stable resources:

- `EnableSecurityHubV2` (`SECURITYHUB_POLICY`)
- `DisableSecurityHubV2` (`SECURITYHUB_POLICY`)
- `EnableInspector` (`INSPECTOR_POLICY`)
- `DisableInspector` (`INSPECTOR_POLICY`)

Only the **attachments** change based on your flag values. Both
`enable_security_hub_for_all_accounts` and `enable_inspector_for_all_accounts` are
tri-state:

| Flag value | Root attachment | Effect |
|------------|-----------------|--------|
| `true` | Enable policy attached to Root | Service turned on in every account, every region |
| `false` | Disable policy attached to Root | Service actively turned off in every account, every region |
| absent (key not present) | Neither policy attached | Org Kickstart is not managing the root-level state — whatever policy is currently attached (if any) stays attached |

Setting a flag from `true` to `false` swaps the attached policy, which is what you need to
actually reverse the service. Setting it from `true` to *absent* just removes Org
Kickstart's opinion — accounts stay enabled from the last time the enable policy ran.

## Customizing Amazon Inspector scan types

When `enable_inspector_for_all_accounts = true`, the `EnableInspector` `INSPECTOR_POLICY`
activates the following scan types in **ALL_SUPPORTED** regions:

| Scan type | On/off | Controlled by |
|-----------|--------|---------------|
| EC2 scanning | on | `enable_inspector_for_all_accounts` |
| ECR scanning | on | `enable_inspector_for_all_accounts` |
| Code repository scanning | on | `enable_inspector_for_all_accounts` |
| Lambda **standard** scanning (dependency CVEs) | on | `enable_inspector_for_all_accounts` |
| Lambda **code** scanning (source-code CVEs) | *off by default* | `enable_inspector_lambda_code_scanning` |

Lambda code scanning is [billed separately](https://aws.amazon.com/inspector/pricing/) from
Lambda standard (dependency) scanning, so Org Kickstart defaults it to off to avoid quiet
cost creep. Set `enable_inspector_lambda_code_scanning = true` in
`security_hub_configuration` to activate it — the sample above shows both patterns. When
the flag is `false`, the `EnableInspector` policy sets
`lambda_code_scanning.disable_in_regions = ["ALL_SUPPORTED"]` so the scan type is
affirmatively off org-wide, not just "not enabled."

### Overriding at a specific OU or account

The `EnableInspector` policy uses the `@@append` inheritance operator with
`@@operators_allowed_for_child_policies = ["@@all"]` on every node, so you can attach
your own `INSPECTOR_POLICY` at any OU or individual account to enable, disable, or
region-scope any of the five scan types without editing the module. AWS's docs describe
the [full syntax](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_inspector_syntax.html);
the minimum policy body to turn Lambda code scanning back on in one OU (given the module's
default-off) looks like:

```json
{
  "inspector": {
    "enablement": {
      "lambda_standard_scanning": {
        "lambda_code_scanning": {
          "enable_in_regions":  { "@@assign": ["ALL_SUPPORTED"] },
          "disable_in_regions": { "@@assign": [] }
        }
      }
    }
  }
}
```

Attach that to the OU with `aws_organizations_policy` +
`aws_organizations_policy_attachment` (or via `aws organizations attach-policy` on the CLI).
The child's `@@assign` replaces the parent's `@@append` list for `lambda_code_scanning`
only, and the other scan types keep inheriting from the module's Root policy.


## Enrolling existing accounts as GuardDuty members

`auto_enable_organization_members = "ALL"` in `aws_guardduty_organization_configuration`
is documented as enrolling every existing org account plus every future one. In practice
it only fires for future accounts. Existing accounts that were never members (or that
were explicitly disassociated via `DeleteMembers` — including the ones cleaned up by the
`wipe_sechub_v2.py` / `wipe_sechub_cspm.py` scripts) stay unenrolled indefinitely.

The one-time fix is an explicit `CreateMembers` API call from the delegated admin for
each existing account in each region. Ship this as a script rather than Terraform
because per-account-per-region `aws_guardduty_member` resources don't scale to orgs
with hundreds of accounts.

Run once after a fresh setup or after any wipe-and-restore:

```bash
# From the payer account with default credentials configured
$ examples/local-deploy/scripts/enable_existing_guardduty_accounts.sh
```

The script:

1. Discovers the GD delegated admin via `list-organization-admin-accounts` (from the payer).
2. Enumerates every ACTIVE non-admin org account.
3. Assumes `OrganizationAccountAccessRole` into the delegated admin.
4. For every enabled region, calls `CreateMembers` with the account list (batched in
   groups of 50 to fit the API limit).

Safe to re-run: accounts already enrolled come back in `UnprocessedAccounts` with an
"already a member" message, logged as warnings but not treated as failures.

Once every account has been enrolled once, `auto_enable_organization_members = "ALL"`
handles the ongoing maintenance — new accounts joining the org get detectors
automatically, and any features you turn on in `threat_detection_features` propagate to
them without another manual step. This one-shot is a fresh-setup / post-wipe action, not
part of steady-state operation.

## Per-account opt-out

Set `security_hubv2_optout`, `security_hub_cspm_optout`, or `inspector_optout` to `true`
on any account in your `accounts` map to attach the corresponding disable/no-standards
policy directly to that account:

```hcl
accounts = {
  dev = {
    account_name             = "my-dev-account"
    account_email            = "aws+dev@example.com"
    parent_ou_name           = "Workloads"
    security_hubv2_optout    = true   # attach DisableSecurityHubV2 directly to this account
    security_hub_cspm_optout = true   # attach org_kickstart_no_standards directly to this account
    inspector_optout         = true   # attach DisableInspector directly to this account
  }
}
```

All three flags default to `false`. When `false` or omitted, Org Kickstart does nothing
for that account — inheritance from the Root attachment (if any) takes its course.

The three flags cover **three independent per-account states** — Security Hub v2
enablement, CSPM configuration, and Inspector enablement — because AWS treats them as
independent. Setting `security_hubv2_optout = true` alone does **not** stop CSPM standards
from running in that account (CSPM is governed by the configuration policy, not by SH v2
enablement), so if your goal is "no findings from this account" you generally want both
`security_hubv2_optout = true` and `security_hub_cspm_optout = true`.

**`security_hubv2_optout = true`** — attaches the pre-created `DisableSecurityHubV2`
`SECURITYHUB_POLICY` (`disable_in_regions = ["ALL_SUPPORTED"]` via `@@assign`) directly to
the account. The direct attachment overrides Root-level enable inheritance for just that
account.

**`security_hub_cspm_optout = true`** — attaches the pre-created
`org_kickstart_no_standards` CSPM configuration policy directly to the account. That
policy has `service_enabled = true` and an empty `enabled_standard_arns` list — Security
Hub CSPM stays wired up, but no standards run and no CSPM control findings are generated
for the account. The more-specific policy association supersedes the Root-level
`org_kickstart_standards` inheritance. Only meaningful when
`enable_security_hub_cspm = true`.

**`inspector_optout = true`** — attaches the pre-created `DisableInspector`
`INSPECTOR_POLICY` (all five scan types disabled in ALL_SUPPORTED regions) directly to
the account.

For all three, the semantics vs. Root are the same:

- If Root has the *enable* policy → direct opt-out overrides it for this account, rest of
  org stays enabled.
- If Root has the *disable*/no-standards policy → direct attachment is redundant but
  harmless.
- If Root has nothing attached → direct attachment explicitly disables this one account
  without touching the rest of the org.

There is currently no symmetric per-account opt-in — an account cannot be selectively
enabled while Root has the disable policy attached.

## The Cost Estimator Role

`AwsSecurityHubCostEstimatorCrossAccountRole` allows the Security Hub 2.0 cost estimator in
your security (delegated admin) account to read AWS Cost Explorer data from the management
account.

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

AWS's Security Hub 2.0 walkthrough tells you to attach an Organizations resource policy
that grants the security (delegated admin) account permission to read and manage Security
Hub and Inspector policies org-wide. **That policy is only strictly required if the
delegated admin needs to create or modify these org policies directly** — for example, via
the Security Hub console or the AWS CLI running in the security account.

Org Kickstart creates the `SECURITYHUB_POLICY` and `INSPECTOR_POLICY` resources itself
(running as the management account, which already has full Organizations permissions), so
technically the delegation policy is not required for Org Kickstart to function. We create
it anyway when `create_org_delegation_policy = true` (the default) because:

- The AWS setup documentation expects it to be present.
- Some Security Hub console workflows still hit the delegated admin permissions path.
- The statement set is designed to be extended as additional services need org-level
  delegation.

If you're 100% managing org policies from Terraform running in the
management account, the delegation policy should not be needed. If you try `create_org_delegation_policy = false` and hit
a failure that traces back to a missing delegation permission, please open an issue.

**Actions granted to the security account:**

- `organizations:ListRoots` (on `*`)
- Describe / List organization structure (accounts, OUs, roots, parents, children, tags)
- Read and mutate Security Hub and Inspector policy types
- Tag / untag Security Hub and Inspector policies

The policy trusts the security account root principal
(`arn:aws:iam::<security_account_id>:root`), scoped to resources within your organization.

> **Note:** `aws_organizations_resource_policy` is a singleton per organization. If your
> organization already has a resource policy (e.g., from a previous deployment), Terraform
> will replace it with the one defined here. Review existing policies before enabling this
> flag.

## Enabling Posture Management (Security Hub CSPM) standards

Security Hub CSPM (Cloud Security Posture Management) is enabled and configured through the
same `security_hub_configuration` block via three fields:

```hcl
security_hub_configuration = {
  enable_security_hub_2 = true

  enable_security_hub_cspm = true
  security_hub_cspm_enabled_standard_arns = [
    "arn:aws:securityhub:us-east-1::standards/aws-foundational-security-best-practices/v/1.0.0",
  ]
  security_hub_cspm_disabled_control_identifiers = [
    "SSM.7",   # example: opt out of the SSM.7 control across every enabled standard
  ]
}
```

When `enable_security_hub_cspm = true`, Org Kickstart creates four resources in the
delegated admin (the security account), in the `aggregation_region`:

1. `aws_securityhub_finding_aggregator.securityhub_cspm` — the v1-style finding aggregator
   (`linking_mode = "ALL_REGIONS"`). This is a distinct resource from
   `aws_securityhub_aggregator_v2` — AWS's Central Configuration API rejects
   `UpdateOrganizationConfiguration` with `ResourceNotFoundException: Finding Aggregator
   must be created to enable Central Configuration` unless this specific aggregator exists,
   so both aggregators end up in the config.
2. `aws_securityhub_organization_configuration.securityhub_cspm` — sets the org to central
   configuration mode (`configuration_type = "CENTRAL"`).
3. `aws_securityhub_configuration_policy.org_kickstart_standards` — a configuration policy
   whose `enabled_standard_arns` comes from `security_hub_cspm_enabled_standard_arns`.
4. `aws_securityhub_configuration_policy_association.org_kickstart_standards_root` — attaches
   that policy to the Root OU, so every existing and future account in the org inherits it.

### AWS Foundational Security Best Practices

AWS recommends enabling the **AWS Foundational Security Best Practices** (FSBP) standard
whenever CSPM is turned on. The ARN is region-scoped and matches your `aggregation_region`:

```
arn:aws:securityhub:<aggregation-region>::standards/aws-foundational-security-best-practices/v/1.0.0
```

For a `us-east-1` aggregation region, that's exactly the ARN shown in the example above.

### Discovering other standard ARNs

Run this from the delegated admin (security) account against your aggregation region:

```bash
aws securityhub describe-standards --region us-east-1
```

The output lists every available standard (CIS, NIST SP 800-53, NIST SP 800-171, PCI DSS,
AI Security Best Practices, AWS Resource Tagging, etc.) with its `StandardsArn`. Copy the
ARNs you want into `security_hub_cspm_enabled_standard_arns` — one entry per standard.

See the AWS reference at [Standards reference for Security Hub CSPM](https://docs.aws.amazon.com/securityhub/latest/userguide/standards-available.html)
and the CLI docs for [`describe-standards`](https://docs.aws.amazon.com/cli/latest/reference/securityhub/describe-standards.html).

### Constraints

Two variable validations enforce sane combinations:

- `enable_security_hub_cspm = true` requires `enable_security_hub_2 = true` — CSPM central
  configuration is driven from the v2 delegated admin, so v2 must be up first.
- `enable_security_hub_cspm = true` requires `security_services.disable_securityhub = true`
  (or the `security_services` block to be absent). Otherwise the legacy `security_hub.tf`
  stack and the new CSPM resources in `security_hub_2.tf` would both try to manage
  `aws_securityhub_organization_configuration`, which is a per-account per-region singleton.

### Disabling individual controls

Some controls are too noisy or too low-value for your environment (a common example is
`SSM.7` which is non-compliant in all regions by default). You can opt individual controls out of
*every* enabled standard by listing their identifiers in
`security_hub_cspm_disabled_control_identifiers`:

```hcl
security_hub_cspm_disabled_control_identifiers = [
  "SSM.7", # SSM documents should have the block public sharing setting enabled
  "IAM.6", # Hardware MFA should be enabled for the root user
]
```

The list is passed straight through to the `org_kickstart_standards` configuration
policy's `security_controls_configuration.disabled_control_identifiers`, which AWS
Security Hub CSPM then propagates to every account under the Root OU association.

Discover the exact identifiers (they use the `<Service>.<Number>` form, e.g. `IAM.6`,
`EC2.9`, `SSM.7`) with, from the delegated admin account:

```bash
aws securityhub list-security-controls --region us-east-1
```

The output includes each control's `SecurityControlId` (what goes in this list),
`Title`, and current `SecurityControlStatus`.

**Scope note:** this disables the listed controls org-wide, across every account
inheriting the Root OU association. There is currently no per-OU or per-account
override plumbed through the module — for finer-grained control, attach an additional
`aws_securityhub_configuration_policy_association` at a specific OU with your own
`aws_securityhub_configuration_policy` (which supersedes the Root association for
accounts within that OU).

## Disabling Security Hub

There are two paths for shutting Security Hub down, depending on whether you're
temporarily pausing enablement or fully tearing down the whole stack.

### Terraform-driven disable

The **`SECURITYHUB_POLICY` and `INSPECTOR_POLICY` org policies are one-shot** — see
[One-shot policies and the tri-state flags](#one-shot-policies-and-the-tri-state-flags)
above. To actively disable a service org-wide, flip the corresponding flag from
`true` to `false` (do **not** just remove the block — that leaves the service enabled):

```hcl
security_hub_configuration = {
  enable_security_hub_2                = true
  enable_security_hub_for_all_accounts = false   # attach DisableSecurityHubV2 at Root
  enable_inspector_for_all_accounts    = false   # attach DisableInspector at Root
  enable_threat_detection              = false   # stop managing GuardDuty
  enable_security_hub_cspm             = false   # stop managing CSPM central config
  # ...
}
```

The disable policies propagate through AWS Organizations the same way the enable ones
did. This is the safe, gradual approach — it doesn't touch the underlying Terraform
resources yet, so you can flip back to `true` later without any state gymnastics.

### The wipe scripts (`scripts/wipe_*.py`)

If you want a **complete teardown** — for example, before removing
`security_hub_configuration` from tfvars entirely, or to reset a test org — use the
purpose-built helper scripts in `scripts/`. Each runs from the payer account with
default credentials and assumes `OrganizationAccountAccessRole` into every member.

| Script | What it tears down |
|--------|--------------------|
| [`scripts/wipe_sechub_v2.py`](https://github.com/primeharbor/org-kickstart/blob/latest/scripts/wipe_sechub_v2.py) | Security Hub V2 (unified). Discovers the v2 delegated admin per region, deletes every `aggregator_v2` on the admin, calls `DisableOrganizationAdminAccount(Feature=SecurityHubV2)` in every region, then per account × region deletes remaining aggregators and calls `DisableSecurityHubV2`. |
| [`scripts/wipe_sechub_cspm.py`](https://github.com/primeharbor/org-kickstart/blob/latest/scripts/wipe_sechub_cspm.py) | Security Hub CSPM (v1). Full admin teardown flow (auto-enable off, disassociate + delete members, delete finding aggregator, remove delegated admin registration), then scrubs every account × region and calls `DisableSecurityHub`. |
| [`scripts/wipe_guardduty.py`](https://github.com/primeharbor/org-kickstart/blob/latest/scripts/wipe_guardduty.py) | GuardDuty. Discovers the delegated admin, turns off `AutoEnableOrganizationMembers`, disassociates + deletes members, removes the delegated admin registration, then per account × region disables and deletes every detector. |

Each script is:

- **Idempotent** — safe to re-run. Already-clean regions log as no-ops.
- **Payer-scoped** — the delegated admin is discovered dynamically via
  `list_organization_admin_accounts`; no separate profile needed.
- **Exit-coded** — exits `0` on full success, `1` if any operation failed. The log
  identifies the failing account × region combinations.

Typical full-teardown order:

```bash
$ python3 scripts/wipe_sechub_v2.py
$ python3 scripts/wipe_sechub_cspm.py
$ python3 scripts/wipe_guardduty.py
```

After the scripts finish, remove `security_hub_configuration` from tfvars and run
`terraform apply` to clean up Terraform state. `scripts/status_security_services.py` is a
read-only check that reports anything still enabled afterwards.

**These scripts are destructive.** They make live AWS API calls to disable services
across every account in every region. Run them only on orgs where you actually want
Security Hub / GuardDuty gone.

## Migrating off the legacy security services module

`security_services.tf` and `modules/security_services/` have been removed. That module ran
once per region and managed GuardDuty and Macie in each account, so plan cost grew with
*API calls × regions × accounts*. See [Concepts → Security Services](../concepts/#why-org-wide-policies-instead-of-per-region-per-account-resources)
for the reasoning.

What upgrading does:

- A `removed { from = module.security-services }` block with `destroy = false` (in
  `removed.tf`) drops anything the module created from Terraform state **without
  destroying it**. GuardDuty and Macie keep running as they were.
- Terraform `>= 1.7` is now required (the first release with `removed` blocks).
- `security_services.disable_guardduty`, `disable_macie`, and `disable_inspector` are no
  longer used. Leaving them in tfvars is harmless; Terraform discards the extra attributes.
  `disable_securityhub` and `disable_stacksets` still apply.
- `enable_threat_detection = true` no longer requires `security_services.disable_guardduty = true`.

After upgrading:

- **GuardDuty:** set `enable_threat_detection = true` to have org-kickstart manage it.
  Because the detectors and delegated admin already exist, either import them into the
  `security_hub_2.tf` addresses or run `scripts/wipe_guardduty.py` first and let
  org-kickstart recreate them.
- **Macie:** manage it outside org-kickstart, or disable it in the console.
- Run `scripts/status_security_services.py` to see what is still enabled.
