---
title: Security Hub 2.0 (Unified) Support Lands in Org Kickstart
date: 2026-07-06
description: Org Kickstart now handles the org-wide plumbing for Security Hub 2.0
author: '[Chris Farris](https://www.chrisfarris.com)'
draft: false
---

AWS announced the unified Security Hub (aka "Security Hub 2.0") at re:Invent 2025 and made it GA in December. It enhances the old Security Hub and centrally configures every account in the organization. Furthermore it simplified the pricing of legacy Security Hub (now dubbed Security Hub CSPM), GuardDuty, Inspector, and IAM Access Analyser's un-used access.

Org Kickstart now handles all the org-wide plumbing for the new Security Hub. Full docs are on the [Security Hub 2.0 page](http:///docs/security-hub-2/) — this post is the "why did we build it this way" summary, plus a few gotchas we've collected while shipping it..

## Cost implications

[Security Hub 2.0's pricing model](https://aws.amazon.com/security-hub/pricing/) shifts the economics of running GuardDuty, Inspector, and other detection services versus buying them independently. In almost every non-trivial org, Security Hub 2.0's unified pricing works out cheaper than paying for the underlying services separately — which is why the Org Kickstart opinionated defaults now route GuardDuty and Inspector enablement through SecurityHubv2 rather than the standalone paths in `modules/security_services/`.

There are three tiers of pricing for the new Security Hub. The Essentials plan is what you get when you turn it on. It's billed based on "resource units" in your organization. List price is $3.75 per Resource Unit (RU) per month.

* 1 EC2 Instance \= 1 Resource Unit
* 12 Lambda Functions \= 1 RU
* 18 ECR Container Images \= 1 RU
* 125 IAM Users or Roles \= 1 RU

I'm not a big fan of billing for resources that used to be free. Now every IAM Role costs $0.03 which is not a lot, but adds up when you have a lot of accounts and are doing least privilege correctly. The billing counts both roles created by the customer, and roles that exist in an account and cannot be deleted. It's a small economic impact, but maybe it will incentivize IAM hygiene and cleaning up unused resources.

With the Essential Plan you get:

* Security Hub CSPM (aka Security Hub 1.0)
* AWS Inspector
* AWS IAM Access Analyzer Unused Access.

With the Extended Threat Detection plan you get GuardDuty and the various GuardDuty extended detections. Here the cost of the CloudTrail Management Analysis remains at $4 per million events, but now all of the other services are billed on a per GB basis rather than vCPUs or per-event basis. The per-GB charges are about half the price as before, so enabling Security Hub 2.0 should save money if you're using these services.

Org Kickstart will create the necessary IAM Role, so you can visit the Security Hub 2 cost estimator page to get an idea of what you will pay once the 30 day free tier runs out.

## What it configures

Org Kickstart takes an opinionated approach to configuring your organization, just like its arch nemesis Control Tower. But we also realize organizations need to be cost conscious, and that enterprises have tools outside the AWS ecosystem that do the same thing. So our implementation offers granular control with opinionated defaults.

If you create the `security_hub_configuration` configuration block, Org Kickstart will create the delegated administration of the service to the Security Account.

From there the settings are all individually controllable.

```hcl
security_hub_configuration = {
  enable_security_hub_2                = true
  enable_security_hub_for_all_accounts = true
  enable_inspector_for_all_accounts    = true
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
  security_hub_cspm_disabled_control_identifiers = [
    "SSM.7", # SSM documents should have the block public sharing setting enabled
    "IAM.6", # Hardware MFA should be enabled for the root user
  ]
}
```

When you set `enable_security_hub_2 = true` we:

- Designate the security account as the SH2 delegated administrator (skipped when Security Hub v1 is already managing that delegation).
- Enable Security Hub 2.0 in the payer and security accounts.
- Stand up an `aws_securityhub_aggregator_v2` in the security account that aggregates findings from every enabled region back to `aggregation_region`.
- Create the `AwsSecurityHubCostEstimatorCrossAccountRole` IAM role in the payer, so the SH2 cost estimator in the security account can read Cost Explorer.
- Attach the Organizations resource policy that AWS's setup docs ask for.

Two more flags — `enable_security_hub_for_all_accounts` and `enable_inspector_for_all_accounts` — control the org policies that actually turn the services on in every member account. Those are the interesting ones.

Inspector has one further sub-flag: `enable_inspector_lambda_code_scanning` (default **false**). AWS bills Inspector Lambda *code* scanning separately from Lambda *standard* (dependency) scanning, and the difference is easy to miss when everything's just "Inspector" in the console. When the flag is false, the `EnableInspector` policy explicitly sets `lambda_code_scanning.disable_in_regions = ["ALL_SUPPORTED"]` so the scan type is affirmatively off org-wide. Lambda standard scanning, EC2, ECR, and code-repository scanning stay on. Flip the flag to `true` to opt in.

For "Posture Management" (aka Security Hub CSPM, aka Security Hub 1.0) the `enable_security_hub_cspm = true` setting enables the legacy Security Hub.  The `security_hub_cspm_enabled_standard_arns` array defines which standards are deployed via Security Hub 1.0's Centralized Configuration process.

Individual controls that are noisy or low-value for your environment can be opted out of *every* enabled standard via `security_hub_cspm_disabled_control_identifiers`. A common example is `SSM.7` (SSM patch compliance) in orgs where SSM is centrally managed and every instance already reports as compliant. The list gets passed straight through to the `org_kickstart_standards` configuration policy's `security_controls_configuration.disabled_control_identifiers`, which then propagates to every account under the Root OU association.

You can find the other standard's ARNs (CIS, NIST SP 800-53, NIST SP 800-171, PCI DSS, AI, Resource Tagging, etc.) with this command, from the delegated admin account:

```shell
aws securityhub describe-standards --region <aggregation-region>
```

Discover control identifiers with:

```shell
aws securityhub list-security-controls --region <aggregation-region>
```

ARNs are region-scoped — the region in each ARN must match `aggregation_region`.

Threat Analytics (aka GuardDuty) is enabled by setting `enable_threat_detection = true` (default is `false`). This turns on GuardDuty across the org in all regions and managed by the Security Account. The extended GuardDuty detections are managed with the array `threat_detection_features`:

- `enable_ebs_malware_scanning` → `EBS_MALWARE_PROTECTION`
- `enable_eks_protection` → `EKS_AUDIT_LOGS`
- `enable_s3_protection` → `S3_DATA_EVENTS`
- `enable_lambda_protection` → `LAMBDA_NETWORK_LOGS`
- `enable_rds_protection` → `RDS_LOGIN_EVENTS`
- `enable_runtime_monitoring` → `RUNTIME_MONITORING`

#### One-shot enrollment for existing accounts

Here's the trap. `auto_enable_organization_members = "ALL"` in `aws_guardduty_organization_configuration` reads like it will enroll every existing org account plus every future one. Empirically, it does **not**. `AutoEnable = ALL` takes effect for future accounts joining the org after the setting lands, but existing accounts that were never members (or were previously disassociated via `DeleteMembers` — which is what our wipe scripts do) stay as "Not a member" in the console, with no detectors, forever. There's no console button that fixes this, and no re-application of the Terraform will trigger it.

The fix is an explicit `CreateMembers` API call from the delegated admin for each existing account in each region. We ship this as a one-shot script rather than as Terraform resources because per-account-per-region `aws_guardduty_member` resources don't scale to orgs with hundreds of accounts. The helper lives at `examples/local-deploy/scripts/enable_existing_guardduty_accounts.sh` in the module repo:

```shell
$ /path/to/org-kickstart/examples/local-deploy/scripts/enable_existing_guardduty_accounts.sh
13:21:14 [INFO]  Running as payer: 540147993428
13:21:14 [INFO]  GD delegated admin: 352894534996
13:21:15 [INFO]  Enabled regions (17): ap-south-1 eu-north-1 ... us-west-2
13:21:15 [INFO]  Accounts to enroll: 12
...
13:21:45 [INFO]  Enrolled     : 204
13:21:45 [INFO]  Unprocessed  : 0
```

What it does: from the payer, discover the GD delegated admin, enumerate every ACTIVE non-admin org account, assume `OrganizationAccountAccessRole` into the admin, and call `CreateMembers` in every enabled region. Batches of 50 to fit the API limit. Safe to re-run: already-enrolled accounts come back in `UnprocessedAccounts` with "already a member" and are logged as warnings, not failures.

Once every account has been enrolled once, `AutoEnable = ALL` handles the ongoing maintenance — new accounts joining the org get their detectors created automatically, and any features you turn on in `threat_detection_features` propagate to them without another manual step.

This is why the script lives under `examples/local-deploy/scripts/` (an operator tool you run once per fresh setup or per wipe-and-restore) rather than as a Terraform resource inside the module. Making it Terraform-managed would look tidier but would also mean an `aws_guardduty_member` resource per account per region per feature, which starts to matter around 100 accounts and becomes untenable in the thousands.

##

# Gotchas

The rest of this post documents issues we had in setting up Org Kickstart to work with Security Hub. It was written by Claude and only lightly edited by me.

## Gotcha \#1: `SECURITYHUB_POLICY` / `INSPECTOR_POLICY` are one-shot

This is the single biggest surprise. The org policies work like this:

- Attach the *enable* policy at Root → every account gets Security Hub (or Inspector) turned on, including new accounts that join later. ✅
- Detach the *enable* policy → **nothing changes.** Every account stays enabled forever.
- To actually turn a service back off, you have to explicitly *attach a disable policy.*

This makes the natural Terraform pattern (create resource when flag is true, destroy when flag is false) fundamentally wrong. If you flip `enable_security_hub_for_all_accounts` from `true` to `false` and expect the service to go off, you'll be disappointed.

**Design decision:** we made the two `enable_*_for_all_accounts` flags **tri-state** (`true` / `false` / absent), and Org Kickstart always creates both the enable and disable policies whenever `security_hub_configuration` is present. The flag only decides which one is attached to Root:

| Flag value | Root attachment |
| :---- | :---- |
| `true` | Enable policy attached |
| `false` | Disable policy attached (actively turns the service off) |
| absent | Neither policy attached — Org Kickstart isn't managing Root |

So flipping `true` → `false` swaps the attachments, which is what actually reverses the service. Removing the key entirely just makes Org Kickstart stop managing Root — no disruption to whatever is currently in place.

## Gotcha \#2: `ALL_REGIONS` aggregation mode is documented but rejected

The `aws_securityhub_aggregator_v2` resource takes a `region_linking_mode`. The documentation lists `ALL_REGIONS` as a valid value. The AWS API rejects it with a `ValidationException: RegionLinkingMode must be set to 'SPECIFIED_REGIONS'`. Org Kickstart now uses `SPECIFIED_REGIONS` and passes the full list of enabled regions minus the home region, which is what actually works.

## Gotcha \#3: `aws_organizations_resource_policy` is a singleton and drifts on repeated applies

There is exactly one Organizations resource policy per org. If you already have one (from a previous deployment, or another tool), Terraform will replace it — check what's there before enabling `create_org_delegation_policy`.

We also saw persistent tag drift on the resource: repeated applies kept flagging tag changes even when nothing in the config had changed, and the second apply would fail on the drift. We haven't nailed down the exact AWS-side cause, but a `lifecycle { ignore_changes = [tags_all] }` block on the resource makes it go away, and that's what the module ships with by default.

## Gotcha \#4: The org delegation policy isn't strictly required if you're managing policies from the payer

AWS's Security Hub 2.0 walkthrough tells you to attach an Organizations resource policy granting the security account permission to read and manage Security Hub / Inspector policies. Read carefully: that permission is for the *delegated admin* to manage those policies — via the console, or the CLI, or Terraform running from the security account provider.

If (like us) you're creating the `SECURITYHUB_POLICY` / `INSPECTOR_POLICY` resources directly from Terraform running as the management account (or via a separate tool like org-formation running there), the delegation policy *should* not be needed — the management account already has full Organizations permissions to create and manage those policies. **This is an inference from how Organizations permissions work, not something we've empirically verified.** We have not tried setting `create_org_delegation_policy = false` on a live org yet; every AWS setup path we've followed creates the resource policy by default.

We create it anyway when `create_org_delegation_policy = true` (the default) because AWS's docs expect it and some Security Hub console workflows still hit the delegated admin permissions path. If you're comfortable being the guinea pig on this, set it to `false` and let us know how it goes.

## Gotcha \#6: `aws_securityhub_organization_admin_account` is per-region, not org-wide

Discovered as a follow-on to Gotcha \#5 while tearing down Security Hub CSPM (v1) in fooli-media the same afternoon. The Terraform resource `aws_securityhub_organization_admin_account` has a single `admin_account_id` argument and no `region` argument, which naturally reads as "this is an org-level fact about who the delegated admin is." **It's not.** Under the hood, Security Hub's admin registration is per-region — `list_organization_admin_accounts` returns different results in different regions, and `disable_organization_admin_account` only affects the region it's called in.

Because Terraform's AWS provider creates the resource using the caller's currently-selected region, and because Terraform doesn't multiplex a single resource over multiple region providers, **exactly one region gets the registration.** Which region? Whichever one your default provider (or the alias used for that resource) points to. If you `terraform apply` from `us-east-1`, only `us-east-1` has fooli-security registered as the SH admin — the other 16 regions have nothing.

That's usually fine at create time (Security Hub is happy with the admin registered in just the home region for most purposes). But it becomes a mess at destroy time:

- Terraform destroys the resource → `DisableOrganizationAdminAccount` runs in the home region → registration is removed there.
- Nothing touches the other 16 regions. Those still show fooli-security as the SH admin per `list_organization_admin_accounts`.
- Members in those 16 regions still see themselves as "org-administrator managed" and refuse to disable themselves (`"member cannot disassociate from Organization administrator"`).

The teardown script (`scripts/wipe_sechub_cspm.py` in pht-org-terraform) worked around this by scanning every enabled region for `list_organization_admin_accounts` results and running `DisableOrganizationAdminAccount` in every region where an admin was found, before attempting to scrub each account.

If you want the org-kickstart module to fully manage the admin registration across all regions, you'd need to declare the resource once per region — probably by generating a `for_each` over region providers, similar to how the security-services module already handles regional resources. We haven't done that yet because the fooli-media path only needed the home-region registration; the multi-region gap only bites you on teardown.

## Gotcha \#7: `SECURITYHUB_POLICY` enables SH v2 org-wide, but Terraform state only tracks one region

Discovered while verifying the fooli-media teardown was actually clean. The module creates `aws_securityhub_account_v2` for the payer and security accounts *in the caller's region only* (same one-region-per-Terraform-resource issue as Gotcha \#6). But once you attach the `SECURITYHUB_POLICY` at Root, **AWS enables SH v2 in every region of every account** — the org policy propagates enablement well beyond what Terraform state can see.

Combine that with Gotcha \#1 (org policies are one-shot on detach) and the result is:

- You attach the enable policy → SH v2 turns on in `14 accounts × 17 regions = 238` places.
- Terraform state has 2 rows: one v2 hub in the payer's home region, one in the security account's home region. It never saw the other 236\.
- You detach the enable policy or destroy it → **nothing turns off.** Every one of those 238 hubs stays enabled.
- You destroy the tracked v2 hub resources → Terraform disables 2 hubs (in home regions only). The other 236 keep running.

The correct teardown sequence is: set `enable_security_hub_for_all_accounts = false` (which attaches the *disable* policy at Root), apply that, wait for AWS to propagate the disable across all accounts and regions, then remove the `security_hub_configuration` block. Do not comment out the block before the disable policy has done its work.

If you skip that step (like we did on fooli-media — the block was commented out in one shot without staging through `false` first), you're left with hundreds of orphaned v2 hubs. The manual cleanup lives in `scripts/wipe_sechub_v2.py` in pht-org-terraform. It's structurally identical to `wipe_sechub_cspm.py`: scan every region for a v2 admin, tear down aggregators \+ admin registration, then assume `OrganizationAccountAccessRole` into every account and call `disable_security_hub_v2` in every region.

The right long-term fix in the module is still an open question — see the "What's still open" section below.

### The create-time race that goes with this

Discovered on the fooli-media re-enable attempt on 2026-07-07, immediately after landing the per-region `aws_securityhub_account_v2.security_account` change. The moment the `SECURITYHUB_POLICY` attachment lands at Root, AWS starts propagating the policy across regions. Any concurrent `EnableSecurityHubV2` call in the security account that loses the race gets blocked:

`AccessDeniedException: Account 352894534996 is part of an AWS Organization and is being managed by a Security Hub policy.`

We saw exactly this: 9 out of 17 per-region `aws_securityhub_account_v2.security_account` creates succeeded (they got in before the org policy propagated to their region), and 8 failed. The regions that "won" and "lost" the race weren't deterministic — depends on provider parallelism and AWS's internal propagation timing.

Fix (shipped in the module): the `securityhub_enable_root` attachment now has an explicit `depends_on` referencing every `aws_securityhub_account_v2` resource. Terraform therefore waits until all per-region v2 hubs are up before attaching the policy at Root, so no concurrent `EnableSecurityHubV2` calls are outstanding when the policy starts propagating.

-

## What's still open

- **Testing depends\_on flip on a fresh deployment.** The Gotcha \#5 fix was validated by seeing the correct dependency graph in `terraform plan` output for future runs, but the actual "fresh org, deploy then immediately destroy" round-trip hasn't been run yet. Now that fooli-media is cleanly shut down we can retest from scratch — we know the *old* code fails and the *new* code plans correctly; we haven't yet observed the new code applying a destroy in the correct order in one shot.
- **Testing on `pht-org-kickstart-testing`.** The current shipping code has been exercised on fooli-media (a real, small-ish org). We haven't yet run it against a fresh org from scratch to confirm the ordering of the delegated-admin / aggregator / policy creation is correct on day zero.
- **Is the org delegation policy actually optional?** The claim above that setting `create_org_delegation_policy = false` is safe when the management account owns policy creation is a reasonable inference from Organizations permissions, but nobody has run the experiment yet. Needs empirical verification on a test org.
- **Multi-region `aws_securityhub_organization_admin_account` (Gotcha \#6).** The current module registers the SH delegated admin in a single region only, leaving the other 16 regions' registrations to be created/destroyed by hand or by an out-of-band script. A clean fix is to loop the resource across the region-provider set the way `modules/security_services` does, so `apply` and `destroy` both cover every region.
- **Safe teardown pattern for `SECURITYHUB_POLICY` enablement (Gotcha \#7).** Removing `security_hub_configuration` in one shot leaves hundreds of orphaned v2 hubs, because the org policy enabled SH v2 in `N accounts × R regions` but Terraform only tracks home-region resources. Partial fix landed on branch: `aws_securityhub_account_v2` for the security account is now `for_each` over `data.aws_regions.available.names`, so Terraform's view of the security account matches AWS in all regions. Still unresolved: the payer account is single-region, and member accounts are entirely policy-managed (no Terraform resources at all). Pending an empirical re-enable / teardown cycle on fooli-media to observe how the per-region security-account resources behave.
- **Does registering `aws_securityhub_organization_admin_account` in one region auto-propagate?** Per AWS docs, "if you opt in to central configuration, Security Hub CSPM automatically designates the same delegated administrator in your home Region and any linked Regions." We saw the admin registered in all 17 regions during today's teardown, but Chris also clicked in the console to enable SH v2 after Terraform ran — so we can't distinguish auto-propagation from console side effects. The upcoming re-enable test on fooli-media will resolve this by running Terraform end-to-end without any console interaction.
