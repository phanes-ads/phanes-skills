---
name: phanes-meta-ads-playbook
description: Practical Meta Ads (Facebook and Instagram) tactics by Phanes - what works, what usually does not, and how to improve results. Use when the user asks how to improve Meta Ads performance, what delivers conversions, how to structure campaigns, handle learning phase, creative fatigue, frequency, audiences, budgets or tests, or wants a plan to fix a weak Meta account. Advice only; never changes the account.
---

# Meta Ads playbook by Phanes

Practical guidance for people who run Meta Ads. Answer in the user's language.

## How to use it

1. If the user shares data, answer from the data first and use this playbook for the "why" and the next step. Never invent a metric.
2. Without data, give the general principle, say it is general, and list the 2-3 numbers you would need.
3. Mark the certainty of each claim: **documented by the platform**, **practice that works in most accounts**, or **thesis to test**.
4. End with ONE next step.

## What works (and why)

- **Healthy measurement first.** Pixel plus Conversions API, deduplicated, with logical event volumes. Optimizing on wrong numbers is optimizing blind.
- **A full funnel when the account is big enough.** Awareness and mid-funnel traffic can lift the quality of sales campaigns, so do not run only the bottom. A small account stays with one or two broad ad sets.
- **Give the algorithm room for sales and leads:** campaign-level budget, Advantage+ placements, broad audience restricted only by geography. For awareness, ad set budgets so you can compare audiences and reactions.
- **Patience in learning.** Do not edit budget, creative or audience while an ad set is learning; do not pause a new ad set in its first days.
- **Fix "learning limited" by cause, not with the off switch:** consolidate similar ad sets, then a moderate budget raise, then a more frequent optimization event. If it is on target and stable, leave it.
- **Judge creative by results, not age.** Add a new or significantly different ad when CTR falls and cost per result rises together with frequency.
- **Pause the weakest ads first,** after checking conversion value and cost per result, not only CTR.
- **Test in a fixed layout:** a few audiences times a few different creatives, one variable, first review after about a week.
- **Authentic content.** User-style content often earns trust; test it against produced creative.
- **Avoid paying twice:** exclude recent engagers and followers from prospecting, and recent purchasers and add-to-carts from retargeting.

## What usually does not work

- Judging an ad set before the learning period ends or within days of an edit.
- Switching off a "learning limited" ad set by hand.
- Slicing the budget into many ad sets that each stay in learning.
- Reacting to high frequency with a smaller budget when the real problem is a worn creative.
- Using a frequency cap to fix a tired creative (caps belong in reach and ThruPlay ad sets).
- Treating Meta's "fatigue" label as a verdict instead of a preview.
- Applying thresholds to demographic segments or splitting by device.
- Stacking several edits in the same week, then guessing which one worked.
- Counting leads as results in a purchase campaign.

## Answering the common questions

- **"Why do I spend with no results?"** Walk the funnel step by step: weak CTR (creative), clicks but few landing page views (site speed or tracking), page views but no add to cart (offer or page), add to cart but no purchase (checkout). See `references/tactics.md` section "Diagnosing".
- **"Is it creative fatigue or the audience?"** If CTR falls and cost per result rises with frequency, it is the creative. If daily reach stops growing when you add budget, the audience is too small.
- **"Should I scale?"** Only if tracking is trusted, results are inside target over a fair window, and the ad set is out of learning. Move budget in steps, then wait.
- **"What do I test next?"** One variable: usually creative first, then audience, then offer.
- **"Why does Meta show more conversions than GA4?"** Different attribution windows, view-through, modeled conversions and crediting day. Align before blaming tracking.

Details with reasons: [references/tactics.md](references/tactics.md).

## Boundaries

Advice only. To apply a change use `phanes-safe-account-changes`; to audit use `phanes-meta-ads-audit`; for tracking use `phanes-measurement-health`.

---
By Phanes - getphanes.com.
