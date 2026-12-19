# Partner cohorts · Square

**Reward the partner who gets sellers trading.** Compare referral sources by sellers still active after 30 days. A partner manager can choose where to repeat guided setup.

[Open the interactive concept](https://shalaka003.github.io/square-partner-cohorts/) · [One-page proposal](brief.pdf) · [Product reference](https://squareup.com/us/en/partnerships/solutions-partner-program)

![Interactive preview of Partner cohorts](preview.png)

## Try both paths

Start in **Seller acquisition · Day 30**. These examples use simulated records.

| Choose | Expected behavior |
| --- | --- |
| Inspect drop-off | 12% stayed active. Check where setup stalled before increasing referral spend. |
| Repeat guided setup | 32% stayed active. That is 16 more active sellers on half the referrals. Repeat within the same seller mix. |

Open **Explore the model** to inspect the underlying scenarios. You can change inputs and replay the decision without affecting a real account.

## Design rationale

At 48 retained sellers from 400 referrals, I’d inspect the 120 who finished setup but never transacted before buying new traffic. A partner workshop would compare setup instructions against the actual first-sale journey. Count each attributed seller once.

## Pilot and rollback

**Primary measure** · Active sellers per referred business

Randomize onboarding help within partner and vertical for four weeks, then wait 30 days. Define active as a sale in days 22–30. Compare retained sellers per referral and spend per retained seller. Pause on disputed attribution or a rising complaint rate.

## Run locally

Download the repository and open `index.html` in a browser. The preview and `sandbox.html` work without dependencies, accounts, API keys or a build step. Open the proposal from the preview to inspect the experiment design. Reload to reset local state.

## Scope

Independent product exploration by [Shalaka Deshpande](https://github.com/Shalaka003). The examples illustrate a hypothesis. They do not report company performance or imply an affiliation with Square. No production connections, transactions or live writes.
