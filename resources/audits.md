# Audits

Pinto Exchange is a fork of [Basin](https://basin.exchange). The Basin audits covered the original versions of its components:

{% embed url="https://docs.basin.exchange/resources/audits" %}

### What the Basin audits covered

An audit covers only the code, commit and dates in its report.

| Component | Latest public audit |
| --- | --- |
| Aquifer and original Well Implementation | [Code4rena](https://bean.money/10-05-23-basin-code4rena-report), October 5, 2023 |
| Multi Flow Pump v1.1 and Constant Product 2 Well Function | [Codehawks](https://bean.money/05-08-24-multi-flow-codehawks-report), May 8, 2024 |
| Original Stable 2 Well Function and original Upgradable Well | [Code4rena](https://bean.money/09-03-24-basin-code4rena-report), September 3, 2024, and its [fix review](https://bean.money/09-11-24-basin-code4rena-fix-review-report), September 11, 2024 |

The Pump and the Well Functions also changed after these audits and before Pinto launched. The [BIP-50 changelog](https://github.com/BeanstalkFarms/Beanstalk-Governance-Proposals/blob/master/bip/bip-50-reseed-beanstalk.md#post-audit-changelog) lists those changes.

### Components without a public audit report

As of December 26, 2026, there is no public audit report to list here for the contracts that replaced the originals in the whitelisted Wells:

* The fee-enabled Upgradable Well, its fee settings and the current Stable 2 Well Function for PINTO:USDC. They came with the Well fee in [PI-17](https://docs.pinto.money/pinto-improvements/pi-17).
* The Multi Flow Pump that PINTO:USDC uses since [PI-18](https://docs.pinto.money/pinto-improvements/pi-18).

See [Contracts](contracts.md) for the addresses and the [Pinto audits page](https://docs.pinto.money/resources/audits) for audits of the Pinto protocol. Report vulnerabilities through [Pinto on Sherlock](https://app.sherlock.xyz/bug-bounties/d4266938-3218-4e50-bde6-767df7681510).
