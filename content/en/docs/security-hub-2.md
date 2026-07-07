---
title: Security Hub 2.0
description: Enable Security Hub 2.0 and Amazon Inspector org-wide with the security_hub_configuration block.
weight: 6
---

AWS Security Hub 2.0 is the redesigned version of Security Hub with improved org-wide
management, centralized policy controls, and a built-in cost estimator. Org Kickstart
configures the delegated admin, aggregator, cross-account cost estimator role, and the
`SECURITYHUB_POLICY` / `INSPECTOR_POLICY` AWS Organizations policies that push service
enablement to every account in your org — including new accounts as they join.

## What Org Kickstart configures

Everything below is driven by the `security_hub_configuration` block in your tfvars. Omit
the block entirely to skip all Security Hub 2.0 setup.

| Sub-flag | What gets created | Default |
|----------|-------------------|---------|
| `enable_security_hub_2` | Delegated admin (`aws_securityhub_organization_admin_account`), `aws_securityhub_account_v2` in the security + payer accounts, and `aws_securityhub_aggregator_v2` in the security account | `false` |
| `enable_security_hub_for_all_accounts` | See [One-shot policies](#one-shot-policies-and-the-tri-state-flags) below | `null` (absent) |
| `enable_inspector_for_all_accounts` | See [One-shot policies](#one-shot-policies-and-the-tri-state-flags) below | `null` (absent) |
| `create_cost_estimation_role` | `AwsSecurityHubCostEstimatorCrossAccountRole` IAM role in the management account | `true` |
| `create_org_delegation_policy` | AWS Organizations resource policy granting the security account org-level delegation | `true` |
| `enable_threat_detection` | Foundational GuardDuty: detector + delegated-admin registration + org auto-enroll config, per region on the security account | `false` |
| `threat_detection_features` | Sub-object of per-feature toggles for extended GuardDuty (S3 Protection, EKS audit logs, EBS malware scanning, RDS login events, Lambda protection, Runtime Monitoring). Each `enable_*` flag creates one `aws_guardduty_organization_configuration_feature` per enabled region with `auto_enable = "ALL"`. All fields default to `false` | `{}` |
| `aggregation_region` | Home region for the aggregator | `"us-east-1"` |

`enable_security_hub_2` and `enable_threat_detection` default to `false` — you must
explicitly opt in. The `create_*` flags default to `true` when the block is present.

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

## Configuration

Add the `security_hub_configuration` block inside your `organization` object:

```hcl
security_hub_configuration = {
  enable_security_hub_2                = true
  enable_security_hub_for_all_accounts = true
  enable_inspector_for_all_accounts    = true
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
}
```

`threat_detection_features` fields default to `false`, so absent = not managed. Each
`enable_*` flag set to `true` creates one `aws_guardduty_organization_configuration_feature`
resource per enabled region with `auto_enable = "ALL"`.

**Constraint:** `enable_threat_detection = true` requires
`security_services.disable_guardduty = true` (or the whole `security_services` block to
be absent). Otherwise the deprecated `modules/security_services/guardduty.tf` and the
new resources in `security_hub_2.tf` would both try to manage GuardDuty at the same time
and fight each other on every apply. A validation on the variable enforces this at plan
time.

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

Set `security_hubv2_optout = true` or `inspector_optout = true` on any account in your
`accounts` map to attach the disable policy directly to that account:

```hcl
accounts = {
  dev = {
    account_name          = "my-dev-account"
    account_email         = "aws+dev@example.com"
    parent_ou_name        = "Workloads"
    security_hubv2_optout = true   # attach DisableSecurityHubV2 directly to this account
    inspector_optout      = true   # attach DisableInspector directly to this account
  }
}
```

Both flags default to `false`. When `false` or omitted, Org Kickstart does nothing for
that account — inheritance from the Root attachment (if any) takes its course.

When set to `true`, the pre-created disable policy is attached directly to the account:

- If Root has the *enable* policy → the direct disable attachment overrides it via
  `@@assign: ["ALL_SUPPORTED"]` in `disable_in_regions`, so this one account is disabled
  while the rest of the org stays enabled.
- If Root has the *disable* policy → the direct attachment is redundant but harmless.
- If Root has nothing attached (flag absent) → the direct attachment explicitly disables
  this one account without touching the rest of the org.

There is currently no symmetric per-account opt-in — an account cannot be selectively
enabled while Root has the disable policy attached.

Both per-account flags default to `true`, so accounts opt in unless explicitly excluded.

## The Cost Estimator Role

`AwsSecurityHubCostEstimatorCrossAccountRole` allows the Security Hub 2.0 cost estimator in
your security (delegated admin) account to read AWS Cost Explorer data from the management
account. This gives you accurate org-wide cost projections in the Security Hub 2.0 console
without switching accounts.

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

If you're 100% managing org policies from Terraform (or from another tool like
[org-formation](https://github.com/org-formation/org-formation-cli) running in the
management account), the delegation policy should not be needed. **This has not yet been
empirically verified** — the AWS setup workflow always creates the resource policy, so
skipping it is an untested path. If you try `create_org_delegation_policy = false` and hit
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

## Enabling AFSBP standard (out of scope for Org Kickstart)

Org Kickstart turns Security Hub *on* org-wide, but enabling the **AWS Foundational Security
Best Practices** (AFSBP) standard is a Security Hub CSPM concern managed from the delegated
admin account via *central configuration policies* — a separate mechanism from the
`SECURITYHUB_POLICY` org policy.

The recommended path (once Org Kickstart has enabled the prerequisites):

1. Sign into the security account, home region.
2. Open the CSPM console → **Configuration** → **Policies** → **Create policy**.
3. Choose **"Use the AWS recommended Security Hub CSPM configuration across my entire
   organization"** — this enables CSPM, AFSBP, and every FSBP control.
4. Associate with the Root; every existing and future account inherits it.

See [Creating and associating configuration policies](https://docs.aws.amazon.com/securityhub/latest/userguide/create-associate-policy.html)
for the console / API / CLI walkthroughs.
