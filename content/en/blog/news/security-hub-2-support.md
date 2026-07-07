---
title: Security Hub 2.0 (Unified) Support Lands in Org Kickstart
date: 2026-07-06
description: >
  Org Kickstart now handles the org-wide plumbing for Security Hub 2.0 — delegated admin,
  cross-region aggregator, cost estimator role, plus the SECURITYHUB_POLICY and
  INSPECTOR_POLICY org policies that push service enablement to every account.
author: '[Chris Farris](https://www.chrisfarris.com)'
draft: false
---

AWS announced the unified Security Hub (aka "Security Hub 2.0") at re:Invent 2025 and
made it GA in December. It reorganizes the old Security Hub around the concept of a single
hub administrator that centrally configures every account in the organization, and it uses
new AWS Organizations policy types (`SECURITYHUB_POLICY`, `INSPECTOR_POLICY`) to push
service enablement instead of the previous per-account API dance.

Org Kickstart now handles the org-wide plumbing, driven by a new `security_hub_configuration`
block. Full docs are on the [Security Hub 2.0 page](/docs/security-hub-2/) — this post is
the "why did we build it this way" summary, plus the gotchas we've collected while shipping
it against a real org (fooli-media).

## Cost implications (TODO: draw the rest of the owl)

Security Hub 2.0's pricing model shifts the economics of running GuardDuty, Inspector,
and other detection services versus buying them independently. In almost every
non-trivial org, SH v2's unified pricing works out cheaper than paying for the
underlying services separately — which is why the Org Kickstart opinionated defaults
now route GuardDuty and Inspector enablement through SH v2 rather than the standalone
paths in `modules/security_services/`.

*This section still needs the actual numbers with worked examples for a small org, a
mid-sized org, and a large org, plus a note on where the crossover point sits and what
line items on the AWS bill move around. Will be fleshed out before merge.*

## What it configures

When you set `enable_security_hub_2 = true` we:

- Designate the security account as the SH2 delegated administrator (skipped when Security
  Hub v1 is already managing that delegation).
- Enable Security Hub 2.0 in the payer and security accounts.
- Stand up an `aws_securityhub_aggregator_v2` in the security account that aggregates
  findings from every enabled region back to `aggregation_region`.
- Create the `AwsSecurityHubCostEstimatorCrossAccountRole` IAM role in the payer, so the
  SH2 cost estimator in the security account can read Cost Explorer.
- Attach the Organizations resource policy that AWS's setup docs ask for.

Two more flags — `enable_security_hub_for_all_accounts` and
`enable_inspector_for_all_accounts` — control the org policies that actually turn the
services on in every member account. Those are the interesting ones.

### `enable_security_hub_cspm` — CSPM standards via v2 central config

Turning Security Hub *on* org-wide isn't the same as turning on *standards*. AWS
recommends enabling at least the **AWS Foundational Security Best Practices** (FSBP)
standard when CSPM is active. That's now driven from `security_hub_configuration` too,
with two new fields:

```hcl
security_hub_configuration = {
  enable_security_hub_2 = true

  enable_security_hub_cspm = true
  security_hub_cspm_enabled_standard_arns = [
    "arn:aws:securityhub:us-east-1::standards/aws-foundational-security-best-practices/v/1.0.0",
  ]
}
```

When `enable_security_hub_cspm = true`, four resources land on the v2 delegated admin
(security account, aggregation region):

- `aws_securityhub_finding_aggregator.securityhub_cspm` — the v1-style finding aggregator
  (`linking_mode = "ALL_REGIONS"`). Without this, AWS's Central Configuration API returns
  `ResourceNotFoundException: Finding Aggregator must be created to enable Central
  Configuration` on `UpdateOrganizationConfiguration`. Note this is a *separate resource*
  from `aws_securityhub_aggregator_v2`; both end up in the config when CSPM is on.
- `aws_securityhub_organization_configuration.securityhub_cspm` — flips the org to
  `configuration_type = "CENTRAL"`.
- `aws_securityhub_configuration_policy.org_kickstart_standards` — a configuration policy
  whose `enabled_standard_arns` comes verbatim from
  `security_hub_cspm_enabled_standard_arns`.
- `aws_securityhub_configuration_policy_association.org_kickstart_standards_root` —
  attaches that policy to the Root OU. Every account, existing and future, inherits it.

Two variable validations keep this from getting into a bad state:

- `enable_security_hub_cspm = true` requires `enable_security_hub_2 = true` (CSPM central
  config is driven from the v2 delegated admin, so v2 has to be up first).
- `enable_security_hub_cspm = true` requires `security_services.disable_securityhub = true`
  or the whole `security_services` block absent — otherwise the legacy `security_hub.tf`
  stack and the new resources in `security_hub_2.tf` would both try to own the same
  `aws_securityhub_organization_configuration` singleton in AWS.

Discover other standard ARNs (CIS, NIST SP 800-53, NIST SP 800-171, PCI DSS, AI, Resource
Tagging, etc.) with, from the delegated admin account:

```bash
aws securityhub describe-standards --region <aggregation-region>
```

ARNs are region-scoped — the region in each ARN must match `aggregation_region`.

### `enable_threat_detection` — foundational GuardDuty

Setting `enable_threat_detection = true` (default is `false`) turns on GuardDuty across
the org. Per region on the security account, Org Kickstart creates:

- `aws_guardduty_detector` — the delegated admin's local hub.
- `aws_guardduty_organization_admin_account` — designates the security account as the
  GuardDuty delegated admin from the payer.
- `aws_guardduty_organization_configuration` with `auto_enable_organization_members = "ALL"`,
  which per the AWS docs enables GuardDuty for "all current and future member accounts."
  In practice only the "future" half of that promise actually fires — see below.

Plus, when `threat_detection_features.enable_*` is set to `true`, one
`aws_guardduty_organization_configuration_feature` per (feature × region) with
`auto_enable = "ALL"`. Currently supported features (lowercase snake_case in tfvars,
mapped internally to AWS's UPPER_SNAKE_CASE feature names):

- `enable_ebs_malware_scanning` → `EBS_MALWARE_PROTECTION`
- `enable_eks_protection` → `EKS_AUDIT_LOGS`
- `enable_s3_protection` → `S3_DATA_EVENTS`
- `enable_lambda_protection` → `LAMBDA_NETWORK_LOGS`
- `enable_rds_protection` → `RDS_LOGIN_EVENTS`
- `enable_runtime_monitoring` → `RUNTIME_MONITORING`

The SH v2 console offers a similarly named "deployment" workflow for enabling GuardDuty,
but it explicitly warns:

> This is a one-time enablement and will not turn on the capability for future accounts
> or organizational units added to your organization.

Which is infuriating. Auto-enroll for future accounts is what most operators actually
want, and it's what Org Kickstart configures. Note also: `modules/security_services/guardduty.tf`
still exists and is functionally equivalent, but it's now considered deprecated — it was
a pre-provider-6 workaround for multi-region resources that the AWS provider now handles
natively via the `region` argument. New GuardDuty work goes in `security_hub_2.tf`; the
module stays in place so we don't churn existing users, but references to it in tfvars
should be removed.

#### One-shot enrollment for existing accounts

Here's the trap. `auto_enable_organization_members = "ALL"` in
`aws_guardduty_organization_configuration` reads like it will enroll every existing
org account plus every future one. Empirically, it does **not**. `AutoEnable = ALL`
takes effect for future accounts joining the org after the setting lands, but existing
accounts that were never members (or were previously disassociated via
`DeleteMembers` — which is what our SH v1 / GD wipe scripts do) stay as "Not a member"
in the console, with no detectors, forever. There's no console button that fixes this,
and no re-application of the Terraform will trigger it.

The fix is an explicit `CreateMembers` API call from the delegated admin for each
existing account in each region. Ship this as a one-shot script rather than as
Terraform resources because per-account-per-region `aws_guardduty_member` resources
don't scale to orgs with hundreds of accounts. The helper lives at
`examples/local-deploy/scripts/enable_existing_guardduty_accounts.sh` in the module repo:

```bash
$ /path/to/org-kickstart/examples/local-deploy/scripts/enable_existing_guardduty_accounts.sh
13:21:14 [INFO]  Running as payer: 540147993428
13:21:14 [INFO]  GD delegated admin: 352894534996
13:21:15 [INFO]  Enabled regions (17): ap-south-1 eu-north-1 ... us-west-2
13:21:15 [INFO]  Accounts to enroll: 12
...
13:21:45 [INFO]  Enrolled     : 204
13:21:45 [INFO]  Unprocessed  : 0
```

What it does: from the payer, discover the GD delegated admin, enumerate every ACTIVE
non-admin org account, assume `OrganizationAccountAccessRole` into the admin, and call
`CreateMembers` in every enabled region. Batches of 50 to fit the API limit. Safe to
re-run: already-enrolled accounts come back in `UnprocessedAccounts` with
"already a member" and are logged as warnings, not failures.

Once every account has been enrolled once, `AutoEnable = ALL` handles the ongoing
maintenance — new accounts joining the org get their detectors created automatically,
and any features you turn on in `threat_detection_features` propagate to them without
another manual step.

This is why the script lives under `examples/local-deploy/scripts/` (an operator tool
you run once per fresh setup or per wipe-and-restore) rather than as a Terraform
resource inside the module. Making it Terraform-managed would look tidier but would
also mean an `aws_guardduty_member` resource per account per region per feature, which
starts to matter around 100 accounts and becomes untenable in the thousands.

## Gotcha #1: `SECURITYHUB_POLICY` / `INSPECTOR_POLICY` are one-shot

This is the single biggest surprise. The org policies work like this:

- Attach the *enable* policy at Root → every account gets Security Hub (or Inspector)
  turned on, including new accounts that join later. ✅
- Detach the *enable* policy → **nothing changes.** Every account stays enabled forever.
- To actually turn a service back off, you have to explicitly *attach a disable policy.*

This makes the natural Terraform pattern (create resource when flag is true, destroy when
flag is false) fundamentally wrong. If you flip `enable_security_hub_for_all_accounts` from
`true` to `false` and expect the service to go off, you'll be disappointed.

**Design decision:** we made the two `enable_*_for_all_accounts` flags **tri-state**
(`true` / `false` / absent), and Org Kickstart always creates both the enable and disable
policies whenever `security_hub_configuration` is present. The flag only decides which one
is attached to Root:

| Flag value | Root attachment |
|------------|-----------------|
| `true` | Enable policy attached |
| `false` | Disable policy attached (actively turns the service off) |
| absent | Neither policy attached — Org Kickstart isn't managing Root |

So flipping `true` → `false` swaps the attachments, which is what actually reverses the
service. Removing the key entirely just makes Org Kickstart stop managing Root — no
disruption to whatever is currently in place.

## Gotcha #2: `ALL_REGIONS` aggregation mode is documented but rejected

The `aws_securityhub_aggregator_v2` resource takes a `region_linking_mode`. The
documentation lists `ALL_REGIONS` as a valid value. The AWS API rejects it with a
`ValidationException: RegionLinkingMode must be set to 'SPECIFIED_REGIONS'`. Org Kickstart
now uses `SPECIFIED_REGIONS` and passes the full list of enabled regions minus the home
region, which is what actually works.

## Gotcha #3: `aws_organizations_resource_policy` is a singleton and drifts on repeated applies

There is exactly one Organizations resource policy per org. If you already have one
(from a previous deployment, or another tool), Terraform will replace it — check what's
there before enabling `create_org_delegation_policy`.

We also saw persistent tag drift on the resource: repeated applies kept flagging tag
changes even when nothing in the config had changed, and the second apply would fail on
the drift. We haven't nailed down the exact AWS-side cause, but a
`lifecycle { ignore_changes = [tags_all] }` block on the resource makes it go away, and
that's what the module ships with by default.

## Gotcha #4: The org delegation policy isn't strictly required if you're managing policies from the payer

AWS's Security Hub 2.0 walkthrough tells you to attach an Organizations resource policy
granting the security account permission to read and manage Security Hub / Inspector
policies. Read carefully: that permission is for the *delegated admin* to manage those
policies — via the console, or the CLI, or Terraform running from the security account
provider.

If (like us) you're creating the `SECURITYHUB_POLICY` / `INSPECTOR_POLICY` resources
directly from Terraform running as the management account (or via a separate tool like
org-formation running there), the delegation policy *should* not be needed — the
management account already has full Organizations permissions to create and manage those
policies. **This is an inference from how Organizations permissions work, not something
we've empirically verified.** We have not tried setting `create_org_delegation_policy =
false` on a live org yet; every AWS setup path we've followed creates the resource policy
by default.

We create it anyway when `create_org_delegation_policy = true` (the default) because AWS's
docs expect it and some Security Hub console workflows still hit the delegated admin
permissions path. If you're comfortable being the guinea pig on this, set it to `false`
and let us know how it goes.

## Gotcha #5: Teardown order — the delegated admin has to go first, but Terraform can't tell

Discovered while tearing SH2 back down on fooli-media. The naive dependency graph looks
right: `aws_securityhub_account_v2.security_account` `depends_on`
`aws_securityhub_organization_admin_account.securityhub_v2`, so on create Terraform sets
up the delegated admin first and then enables SH2 in each account. Sensible.

On destroy, Terraform reverses that: it disables SH2 in the accounts first, then removes
the delegated admin. AWS refuses:

> `AccessDeniedException: Account 540147993428 is part of an AWS Organization and is being managed by a Security Hub policy.`

Even after `SECURITYHUB_POLICY` and `INSPECTOR_POLICY` are gone, AWS keeps a flag saying
the account is org-managed as long as the delegated admin registration exists. You have
to `DisableOrganizationAdminAccount` **first**, then `DisableSecurityHubV2`.

Fix (shipped in the module): flip the `depends_on`. Instead of the account_v2 resources
depending on org_admin, org_admin now depends on both account_v2 resources. Same create
order (account_v2 → org_admin is fine — AWS doesn't care which enable happens first);
opposite destroy order (org_admin first, then account_v2), which is what AWS wants.

### The subtlety that bit us on the way out

There's one caveat if you're mid-teardown on an existing deployment when you pull this
fix: **Terraform reads destroy-time dependencies from state, not from current config.**
Existing state still has the old dependency graph baked in, so the first re-plan after
the code change still destroys in the old order. What actually unblocked our stuck
teardown was time — the earlier partial apply had already destroyed the org policies, so
AWS's SH2 service eventually cleared its "managed by policy" flag, and a retry a few
minutes later succeeded even in the wrong order.

If you're doing this for the first time on a fresh state after picking up the fix, the
depends_on flip alone gives you the correct order and no timing race. If you're
mid-teardown against an already-created state, either wait a few minutes for AWS to
catch up, or manually call `aws securityhub disable-organization-admin-account` from the
payer to remove the "managed" flag directly.

## Gotcha #6: `aws_securityhub_organization_admin_account` is per-region, not org-wide

Discovered as a follow-on to Gotcha #5 while tearing down Security Hub CSPM (v1) in
fooli-media the same afternoon. The Terraform resource `aws_securityhub_organization_admin_account`
has a single `admin_account_id` argument and no `region` argument, which naturally reads as
"this is an org-level fact about who the delegated admin is." **It's not.** Under the hood,
Security Hub's admin registration is per-region — `list_organization_admin_accounts`
returns different results in different regions, and `disable_organization_admin_account`
only affects the region it's called in.

Because Terraform's AWS provider creates the resource using the caller's currently-selected
region, and because Terraform doesn't multiplex a single resource over multiple region
providers, **exactly one region gets the registration.** Which region? Whichever one your
default provider (or the alias used for that resource) points to. If you `terraform apply`
from `us-east-1`, only `us-east-1` has fooli-security registered as the SH admin — the
other 16 regions have nothing.

That's usually fine at create time (Security Hub is happy with the admin registered in
just the home region for most purposes). But it becomes a mess at destroy time:

- Terraform destroys the resource → `DisableOrganizationAdminAccount` runs in the home
  region → registration is removed there.
- Nothing touches the other 16 regions. Those still show fooli-security as the SH
  admin per `list_organization_admin_accounts`.
- Members in those 16 regions still see themselves as "org-administrator managed" and
  refuse to disable themselves (`"member cannot disassociate from Organization
  administrator"`).

The teardown script (`scripts/wipe_sechub_cspm.py` in pht-org-terraform) worked around
this by scanning every enabled region for `list_organization_admin_accounts` results
and running `DisableOrganizationAdminAccount` in every region where an admin was found,
before attempting to scrub each account.

If you want the org-kickstart module to fully manage the admin registration across all
regions, you'd need to declare the resource once per region — probably by generating a
`for_each` over region providers, similar to how the security-services module already
handles regional resources. We haven't done that yet because the fooli-media path only
needed the home-region registration; the multi-region gap only bites you on teardown.

## Gotcha #7: `SECURITYHUB_POLICY` enables SH v2 org-wide, but Terraform state only tracks one region

Discovered while verifying the fooli-media teardown was actually clean. The module creates
`aws_securityhub_account_v2` for the payer and security accounts *in the caller's region only*
(same one-region-per-Terraform-resource issue as Gotcha #6). But once you attach the
`SECURITYHUB_POLICY` at Root, **AWS enables SH v2 in every region of every account** — the
org policy propagates enablement well beyond what Terraform state can see.

Combine that with Gotcha #1 (org policies are one-shot on detach) and the result is:

- You attach the enable policy → SH v2 turns on in `14 accounts × 17 regions = 238` places.
- Terraform state has 2 rows: one v2 hub in the payer's home region, one in the security
  account's home region. It never saw the other 236.
- You detach the enable policy or destroy it → **nothing turns off.** Every one of those
  238 hubs stays enabled.
- You destroy the tracked v2 hub resources → Terraform disables 2 hubs (in home regions
  only). The other 236 keep running.

The correct teardown sequence is: set `enable_security_hub_for_all_accounts = false`
(which attaches the *disable* policy at Root), apply that, wait for AWS to propagate the
disable across all accounts and regions, then remove the `security_hub_configuration`
block. Do not comment out the block before the disable policy has done its work.

If you skip that step (like we did on fooli-media — the block was commented out in one
shot without staging through `false` first), you're left with hundreds of orphaned v2
hubs. The manual cleanup lives in `scripts/wipe_sechub_v2.py` in pht-org-terraform. It's
structurally identical to `wipe_sechub_cspm.py`: scan every region for a v2 admin, tear
down aggregators + admin registration, then assume `OrganizationAccountAccessRole` into
every account and call `disable_security_hub_v2` in every region.

The right long-term fix in the module is still an open question — see the "What's still
open" section below.

### The create-time race that goes with this

Discovered on the fooli-media re-enable attempt on 2026-07-07, immediately after landing
the per-region `aws_securityhub_account_v2.security_account` change. The moment the
`SECURITYHUB_POLICY` attachment lands at Root, AWS starts propagating the policy across
regions. Any concurrent `EnableSecurityHubV2` call in the security account that loses
the race gets blocked:

> `AccessDeniedException: Account 352894534996 is part of an AWS Organization and is being managed by a Security Hub policy.`

We saw exactly this: 9 out of 17 per-region `aws_securityhub_account_v2.security_account`
creates succeeded (they got in before the org policy propagated to their region), and
8 failed. The regions that "won" and "lost" the race weren't deterministic — depends on
provider parallelism and AWS's internal propagation timing.

Fix (shipped in the module): the `securityhub_enable_root` attachment now has an explicit
`depends_on` referencing every `aws_securityhub_account_v2` resource. Terraform therefore
waits until all per-region v2 hubs are up before attaching the policy at Root, so no
concurrent `EnableSecurityHubV2` calls are outstanding when the policy starts propagating.

## How the module sequences a fresh apply

For a fresh `security_hub_configuration` apply — everything gets created in one plan —
the module enforces a five-phase ordering via `depends_on` chains. Each phase must
complete before the next one starts. The ordering exists because AWS's Security Hub
APIs have some sharp edges around eventual consistency and org policy propagation
(most of these edges are captured as gotchas below).

**Phase 1 — Leaves.** Standalone resources with no side effects, all in parallel:

- `aws_iam_role.securityhub_cost_estimator` + inline policy — the cross-account role
  the SH v2 cost estimator assumes from the security account.
- `aws_organizations_resource_policy.organization_resource_policy` — the Organizations
  resource policy delegating org-read permissions to the security account.
- `aws_organizations_policy.{securityhub,inspector}_{enable,disable}` — the four
  SECURITYHUB_POLICY / INSPECTOR_POLICY resources. Just the policy objects; no
  attachments yet.

**Phase 2 — Local SH v2 enablement.** Every `aws_securityhub_account_v2` gets created:

- 17 × `aws_securityhub_account_v2.security_account[<region>]` — SH v2 enabled in the
  security account in every region.
- `aws_securityhub_account_v2.payer_account` — SH v2 enabled in the payer.

**Phase 3 — Org-level SH v2 setup + foundational threat detection.** All wait for
Phase 2 to finish:

- `aws_securityhub_organization_admin_account.securityhub_v2` — designates the security
  account as the SH v2 delegated administrator.
- `aws_securityhub_aggregator_v2.security_account` — cross-region finding aggregator in
  the security account.
- When `enable_threat_detection = true`, the GuardDuty per-region chain also lands here:
  `aws_guardduty_detector.security_account[<region>]` → `aws_guardduty_organization_admin_account.security_account[<region>]`
  → `aws_guardduty_organization_configuration.security_account[<region>]`. That last
  resource is the one Phase 5 waits for.

**Phase 4 — Per-account opt-outs.** After all the SH v2 infrastructure is in place, any
`aws_organizations_policy_attachment.securityhub_disable_account["<key>"]` (from
`security_hubv2_optout = true` on an account) is attached. Same for
`inspector_disable_account`. Doing this before Phase 5 means every opt-out account
already has its disable policy attached at the moment the root enable policy propagates,
so no opt-out account is ever briefly enabled and then flipped.

**Phase 5 — Root attachments.** The last thing to land is
`aws_organizations_policy_attachment.securityhub_enable_root` (or
`inspector_enable_root`). The moment either of these attaches at Root, AWS starts
propagating the policy across every account × every region. Everything the policy will
touch has to exist by now — otherwise concurrent `EnableSecurityHubV2` calls lose a
race with the propagation and get blocked with `AccessDeniedException`.

The same phase-5-last pattern applies to `securityhub_disable_root` and
`inspector_disable_root` (attached when the corresponding
`enable_*_for_all_accounts = false`). Attaching a disable policy at Root also triggers
propagation, so it waits for the same foundation to exist.

On destroy, Terraform reverses these dependencies automatically: root attachments come
off first, then the org admin, then the local v2 hubs, then everything else. That's
what makes clean teardowns possible from a fresh state (see Gotcha #5 for the caveat
about mid-teardown state migrations, and Gotcha #7 for the SECURITYHUB_POLICY
propagation asymmetry).

## Terraform mechanics that shaped the design

A few Terraform limitations that pushed the design in specific directions:

- **No dynamic per-instance providers in `for_each` modules.** This is why we couldn't just
  drop `aws_securityhub_account_v2` into `modules/account` and let each account enable
  itself. Every module instance would inherit the same provider (management account) and
  either fight over the same underlying AWS resource or fail. Doing it via a
  `SECURITYHUB_POLICY` sidesteps the problem entirely — one resource in the management
  account, effect on every member account.
- **Provider version bump.** `aws_securityhub_account_v2` needs AWS provider `>= 6.43.0`;
  `aws_securityhub_aggregator_v2` needs `>= 6.45.0`. We bumped the module's provider
  constraint to `>= 6.45.0`. If your other tooling pins the provider lower, this is a
  breaking change for you.
- **`data.aws_region.current.name` is deprecated.** Use `.region` instead. We got bitten
  by this on the aggregator's `linked_regions` filter and switched over.

## What's still open

- **Testing depends_on flip on a fresh deployment.** The Gotcha #5 fix was validated by
  seeing the correct dependency graph in `terraform plan` output for future runs, but the
  actual "fresh org, deploy then immediately destroy" round-trip hasn't been run yet. Now
  that fooli-media is cleanly shut down we can retest from scratch — we know the *old*
  code fails and the *new* code plans correctly; we haven't yet observed the new code
  applying a destroy in the correct order in one shot.
- **Testing on `pht-org-kickstart-testing`.** The current shipping code has been exercised
  on fooli-media (a real, small-ish org). We haven't yet run it against a fresh org from
  scratch to confirm the ordering of the delegated-admin / aggregator / policy creation is
  correct on day zero.
- **Is the org delegation policy actually optional?** The claim above that setting
  `create_org_delegation_policy = false` is safe when the management account owns policy
  creation is a reasonable inference from Organizations permissions, but nobody has run
  the experiment yet. Needs empirical verification on a test org.
- **Multi-region `aws_securityhub_organization_admin_account` (Gotcha #6).** The current
  module registers the SH delegated admin in a single region only, leaving the other 16
  regions' registrations to be created/destroyed by hand or by an out-of-band script. A
  clean fix is to loop the resource across the region-provider set the way `modules/security_services`
  does, so `apply` and `destroy` both cover every region.
- **Safe teardown pattern for `SECURITYHUB_POLICY` enablement (Gotcha #7).** Removing
  `security_hub_configuration` in one shot leaves hundreds of orphaned v2 hubs, because
  the org policy enabled SH v2 in `N accounts × R regions` but Terraform only tracks
  home-region resources. Partial fix landed on branch: `aws_securityhub_account_v2` for
  the security account is now `for_each` over `data.aws_regions.available.names`, so
  Terraform's view of the security account matches AWS in all regions. Still unresolved:
  the payer account is single-region, and member accounts are entirely policy-managed
  (no Terraform resources at all). Pending an empirical re-enable / teardown cycle on
  fooli-media to observe how the per-region security-account resources behave.
- **Does registering `aws_securityhub_organization_admin_account` in one region
  auto-propagate?** Per AWS docs, "if you opt in to central configuration, Security Hub
  CSPM automatically designates the same delegated administrator in your home Region and
  any linked Regions." We saw the admin registered in all 17 regions during today's
  teardown, but Chris also clicked in the console to enable SH v2 after Terraform ran —
  so we can't distinguish auto-propagation from console side effects. The upcoming
  re-enable test on fooli-media will resolve this by running Terraform end-to-end
  without any console interaction.

## Try it

Full parameter reference is on the [Security Hub 2.0 docs page](/docs/security-hub-2/) and
in the [parameter reference](/docs/reference/parameter-reference/#security-hub-20). The
minimum viable block:

```hcl
security_hub_configuration = {
  enable_security_hub_2                = true
  enable_security_hub_for_all_accounts = true
  enable_inspector_for_all_accounts    = true
  aggregation_region                   = "us-east-1"
}
```

This post is a living document — as we discover more gotchas or make more design
adjustments, they'll show up here.
