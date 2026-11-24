---
title: The Legacy security_services Module Is Gone
date: 2026-11-24
description: >
  Org Kickstart no longer manages GuardDuty and Macie region by region. Here's why,
  and what happens when you upgrade.
author: '[Chris Farris](https://www.chrisfarris.com)'
draft: true
---

**Breaking change:** `security_services.tf` and `modules/security_services/` have been removed from Org Kickstart. GuardDuty, Security Hub, and Inspector are now managed org-wide through [`security_hub_configuration`](/docs/security-hub-2/). Macie is no longer managed by Org Kickstart at all.

If you upgrade without reading anything else, nothing gets turned off. But read the rest anyway.

## Why it had to go

The `security_services` module was a product of its time. Terraform has never been good at multi-region, so the module was stamped out once per region, first with a generated provider block for every region (remember `generate_regions.sh`?) and later with the AWS provider 6.x `region` argument. Each instance then read and managed GuardDuty and Macie in the payer account, the security account, and every member account.

Do the math on what that means for `terraform plan`. Every refresh is roughly **N API calls × regions × accounts**. A modest org with 50 accounts and 17 enabled regions turns a handful of resources into thousands of API calls, every single plan. Plans got slow, and the bigger the org, the more time you spent watching Terraform get throttled by the GuardDuty and Macie APIs.

That design made sense when the only way to turn a service on everywhere was to turn it on everywhere yourself. That's no longer the case. Security Hub 2.0 and Inspector are enabled with `SECURITYHUB_POLICY` and `INSPECTOR_POLICY` organization policies, and GuardDuty has organization auto-enable from the delegated admin. AWS does the fan-out, and Terraform only tracks a few org-level resources. Org Kickstart is opinionated about using those methods, so the per-region module is gone.

## What happens when you upgrade

- A new `removed.tf` contains a `removed { from = module.security-services }` block with `destroy = false`. Anything the old module created (GuardDuty detectors, delegated admins, org configuration, Macie accounts and members) is **dropped from Terraform state, not destroyed**. Your detectors keep detecting.
- Terraform **1.7 or later** is now required. That's the first release with `removed` blocks.
- `security_services.disable_guardduty`, `disable_macie`, and `disable_inspector` no longer do anything. You don't have to remove them from your tfvars, since Terraform discards extra object attributes. `disable_securityhub` and `disable_stacksets` still work.
- `enable_threat_detection = true` no longer requires `disable_guardduty = true`. There's nothing left for it to fight with.
- The `generate_regions.sh` and `import_guardduty.sh` helpers are gone from the examples.

## What you should do afterwards

1. **GuardDuty:** set `security_hub_configuration.enable_threat_detection = true` to have Org Kickstart manage it again. The detectors and delegated admin already exist, so either import them into the `security_hub_2.tf` addresses, or run `scripts/wipe_guardduty.py` and let Org Kickstart recreate them.
2. **Macie:** it stays exactly as it was. Manage it outside Org Kickstart, or turn it off in the console. Proper Macie support is still on the roadmap.
3. **Check your work:** run the new read-only `scripts/status_security_services.py` from the payer account. It reports anything GuardDuty, Security Hub V2, Inspector, or Security Hub CSPM still has enabled anywhere in the org, plus any leftover delegated-admin registrations. It doesn't change anything.

The full migration details are on the [Security Hub 2.0 page](/docs/security-hub-2/#migrating-off-the-legacy-security-services-module), and the reasoning is in [Concepts](/docs/concepts/#why-org-wide-policies-instead-of-per-region-per-account-resources).
