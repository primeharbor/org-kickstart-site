---
title: The Roadmap to Org Kickstart 1.0
date: 2026-07-11
description: What's left before Org Kickstart is ready for its first major release.
author: '[Chris Farris](https://www.chrisfarris.com)'
draft: true
---

*(Rough working notes — copy-collected from the various places I've been jotting TODOs.
Language cleanup pending.)*

## Broad initiatives

These are the "big rocks" that need to land before 1.0 feels honest:

- **Merge the EUSC branch back into the main line.** The EUSC (European Sovereign Cloud)
  branch currently lives in a separate repo (`org-kickstart-eusc`) because AWS's EUSC
  partition doesn't support all the features the commercial partition does. Goal: add
  optional/conditional support in the main repo so both partitions can be driven from
  one branch. This blocks 1.0 because forking to a separate branch is not a shipping
  posture.
- **Finish the SecHub & Macie integrations.** Security Hub 2.0 landed on `sec_hub_2_support`
  and is close to done (see the [Security Hub 2.0 post](/blog/news/security-hub-2-support/)),
  but Macie is still stubbed out. Macie needs the same "delegated admin + org
  configuration + per-region resources" treatment the other services got.

## Security Hub 2.0 open items

Collected from the "What's still open" section of the [Security Hub 2.0 post](/blog/news/security-hub-2-support/)
and the roadmap sections in the [Security Hub 2.0 docs page](/docs/security-hub-2/):

- **Fresh-org round-trip test.** The `depends_on` ordering fix (Gotcha #5) has been
  validated by inspecting `terraform plan` output, but nobody has yet run "fresh org,
  deploy end-to-end, then destroy end-to-end" in a single session. Now that fooli-media
  is cleanly shut down we can retest from scratch — we know the old code fails and the
  new code plans correctly; we haven't yet observed the new code actually applying a
  destroy in the correct order in one shot.
- **Testing on `pht-org-kickstart-testing`.** All the currently-shipping code has been
  exercised on fooli-media (a real, small-ish org). We haven't yet run it against the
  dedicated regression-testing org from scratch to confirm the day-zero ordering of the
  delegated-admin / aggregator / policy creation.
- **Is `create_org_delegation_policy = false` actually safe?** The claim that it's
  optional when the management account owns policy creation is a reasonable inference
  from Organizations permissions, but nobody has run the experiment yet. Needs empirical
  verification on a test org.
- **Multi-region `aws_securityhub_organization_admin_account`.** The module registers
  the SH delegated admin in a single region only, leaving the other 16 regions'
  registrations to be created/destroyed by hand or by an out-of-band script. Clean fix:
  loop the resource across the region-provider set the way `modules/security_services`
  does, so `apply` and `destroy` both cover every region.
- **Safe teardown pattern for `SECURITYHUB_POLICY`-driven enablement.** Removing
  `security_hub_configuration` in one shot leaves hundreds of orphaned v2 hubs, because
  the org policy enabled SH v2 in `N accounts × R regions` but Terraform only tracks
  home-region resources. Partial fix landed: `aws_securityhub_account_v2` for the
  security account is now `for_each` over `data.aws_regions.available.names`, so
  Terraform's view of the security account matches AWS in all regions. Still unresolved:
  the payer account is single-region, and member accounts are entirely policy-managed
  (no Terraform resources at all).
- **Does single-region admin registration auto-propagate?** Per AWS docs, "if you opt
  in to central configuration, Security Hub CSPM automatically designates the same
  delegated administrator in your home Region and any linked Regions." We saw the admin
  registered in all 17 regions during teardown, but the fooli-media test wasn't clean
  (console clicks happened after Terraform ran) so we can't distinguish auto-propagation
  from console side effects. Needs a Terraform-only end-to-end run to confirm.

## IAM Access Analyzer — Public Resources

- **First-class support for Access Analyzer's "Public Resources" analyzer type.**
  Access Analyzer is already delegated to `pht-security` at the Organizations level
  (`access-analyzer.amazonaws.com`), but Org Kickstart currently does not create the
  analyzer itself. AWS supports several analyzer types; the "Public Resources" (public
  access) analyzer is the highest-value default — it flags S3 buckets, IAM roles, KMS
  keys, and other resources exposed outside the org. Needs plumbing in the module (org
  analyzer created in the delegated admin, per region, via
  `aws_accessanalyzer_analyzer` with `type = "ORGANIZATION"`) plus a tfvars flag on
  `security_hub_configuration` (or a new top-level block) to control it. Decide whether
  to also surface the "unused access" analyzer type or ship that separately.

## GuardDuty open items

From the Security Hub 2.0 tfvars and the corresponding release notes:

- **`enable_eks_runtime_monitoring`.** Currently commented out in tfvars pending a
  decision — AWS is deprecating `EKS_RUNTIME_MONITORING` in favor of `RUNTIME_MONITORING`.
  Decide whether to keep the flag for legacy compatibility or drop it before 1.0.
- **`enable_ai_analyst`.** GuardDuty's AI Analyst is still in preview — need to decide
  whether Org Kickstart ships it as a first-class flag or waits for GA.

## Cost documentation

- **"Cost implications" section of the Security Hub 2.0 blog post.** Currently has the
  Essentials Plan pricing broken out but needs worked cost examples for a small org, a
  mid-sized org, and a large org, plus a note on the exact crossover point vs. paying
  for GuardDuty / Inspector / Access Analyzer independently.

## Nice-to-haves (probably not 1.0 blockers)

- Account tagging — the `aws_organizations_account` resource in `modules/account/main.tf`
  currently `ignore_changes = [tags]` and has no `tags` argument. Users can tag accounts
  by hand and the module won't clobber them, but there's no declarative tfvars input.
  Adding one is mechanical but forces a decision on whether to keep or drop the
  `ignore_changes` block.
- A "test harness" pattern for `pht-org-kickstart-testing` — reproducible fresh-org runs
  without manual bootstrapping.

---

*This is a working document. Feedback welcome via
[GitHub issue](https://github.com/primeharbor/org-kickstart/issues) or PR against
this post.*
