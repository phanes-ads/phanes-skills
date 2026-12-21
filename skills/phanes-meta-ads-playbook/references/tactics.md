# Meta Ads tactics (Phanes)

Platform details change. When a rule or number matters for a decision, confirm it in the current Meta Business Help Center before acting.

## Measurement

- Pixel and Conversions API both sending the same events, deduplicated with the same event name and event ID on both sides.
- Event match quality Good or Great: send hashed email and phone, country, and IP together with user agent, from browser and server.
- The funnel must be monotonic: more views than add-to-carts, more add-to-carts than purchases. Violations mean double counting or a mis-wired event.
- Purchase campaigns: only purchases are results. ROAS campaigns are judged on ROAS over about a month.
- After a fix wait 2-3 days before trusting numbers.
- Attribution default is 7-day click plus 1-day view; 28-day click and 7-day view are no longer offered in the ad set setting. Meta shows modeled conversions and view-through, so it will show more than GA4.

## Structure

- Never sales alone: add awareness and mid-funnel traffic.
- Sales or leads: campaign-level budget with Advantage+ placements and audience. Awareness: ad set budgets to compare audiences and test reactions.
- Do not fragment. Each ad set needs enough budget to produce a steady stream of optimization events; many starved ad sets stay in learning.
- Several ad sets for one audience can be fine (for example different products); judge by cost per result, not overlap.
- A small number of ads per ad set.
- Name consistently: tool tag, client, funnel level, objective at campaign level; audience name at ad set level; asset name at ad level.
- Retargeting: needs a minimum audience; keep its share of the budget modest at the start. Build exclusions so it does not chase buyers.

## Budget and learning

- Significant edits that restart learning (documented by Meta): pausing the ad set and changing the optimization event, audience or creative; bid strategy or budget changes may count depending on size (no fixed threshold published). Adding an ad or a long pause is treated as a restart in practice, not as a documented rule.
- Budget and bid changes reset depending on size. Meta gives no percentage; keep moves moderate and give the ad set time.
- New campaign protection: do not pause or cut it in its first days.
- Learning limited ladder: raise budget moderately; if no improvement after about a week, optimize for an earlier event (for example add to cart instead of purchase); judge each step after 2-3 days; do not switch it off by hand.
- Bid strategy: "highest volume" is the default for launch. A cost goal holds the average cost per result near the goal; it is not a hard cap per result.

## Targeting

- Sales and leads: broad, Advantage+ audience, restricted only by where the product is available.
- Awareness and traffic: interests, to find the best audiences and creatives, then move budget to the winners.
- Prospecting exclusions: recent post and ad engagers, profile and page engagers over a longer window, followers, website visitors. Retargeting exclusions: add-to-carts and purchasers.
- Do not threshold demographics; set a minimum age if necessary and trust the algorithm. Mobile dominates; that is normal.
- Manual placements only for creative, strategy or brand-safety reasons; the default recommendation is automatic placements.

## Creative

- Provide variety: several texts, and creatives made for every placement. Put a tracking tag on every link.
- Test layout: a few audiences times a few different creatives, one variable at a time, first review after about a week.
- Prefer user-style content, tested against produced creative.
- Keep automatic creative enhancements off.
- **Fatigue.** Look at CTR, frequency and results together. The age of a creative alone is not a signal. Meta's "limited" and "fatigue" labels are previews. A creative with low CTR and high frequency that still delivers stable results stays.
- Fix a worn creative by adding a new or significantly changed ad, not by editing the old one.
- **Frequency matrix.** Cost per result inside target: leave it, high frequency can be tolerated. Cost per result off target: add creatives, do not cut the budget. Reach and awareness: use a frequency cap. Judge the effect after 2-5 days.
- **Pause the weakest ads first,** after checking conversion value, ROAS and cost per result; keep an ad that still meets the goal.
- Frequency is a **cause** when CTR falls and cost per result rises with it (swap creatives), and a **symptom** when daily reach stops growing as you add budget (broaden the audience).

## Diagnosing

**Spend but no results - check in this order:**
1. Statuses: rejected or in-review ads, pauses at any level, spend limits, payment problems.
2. Auction: audience too narrow, cost goal or bid too low, several of your ads from one page in the same auction.
3. Learning: limited learning.
4. History: frequent pauses, budget and schedule edits.

**By funnel step:** weak CTR versus the account's own norm - change creative and copy; many clicks but few landing page views - site speed or measurement; page views but no add to cart - offer or page; add to cart but no purchase - checkout friction.

**CPM far above the account's history:** narrow audience (CPM and frequency rise together) or creative fatigue (CTR falls with frequency). A low CPM is not a signal.

**Daily routine:** is anything that should deliver generating data? Any errors? Budgets as set? Results versus the objective; move budget from expensive creatives and audiences to efficient ones.

## When it is fair to judge

| Subject | Wait |
|---|---|
| A change | first look after about 3 days without deciding; decide after 5-7 days |
| Creative swap | a few days on CTR |
| Budget change | a couple of weeks on cost per result |
| ROAS campaign | about 30 days |
| New ad set | do not cut it in the first days |

## Tests

Meta's own split tests: at least a week, no more than a month; one variable; randomized exclusive audience split; enough budget for each version to reach a meaningful number of results. Extend if your conversion cycle is longer than a week.
