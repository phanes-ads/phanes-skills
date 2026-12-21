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

- Do not run sales alone on a growing account: add awareness and mid-funnel traffic. On a small account, one or two broad ad sets beat a full funnel.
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
- Learning limited: pick the fix by cause. Similar ad sets -> consolidate; slightly short of volume -> one moderate budget raise; narrow targeting -> broaden; budget too small for deep events -> a more frequent event one step up. About a week per step; never switch it off by hand; do not duplicate it. On target and stable: leave it. Details in `phanes-meta-ads-troubleshooter`.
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
- Keep automatic creative enhancements off by default for brand control; if you try them, test deliberately against the original.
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

## More tactics (Phanes)

**Creative**
- **Never edit a live ad's creative.** Add a new ad instead: editing a live ad wipes its reactions and comments (its social proof) and restarts learning.
- **Copy a winner only to a different audience.** In an ad set with the same audience the copy brings the same fatigue.
- **Small rotation:** at least two active ads, a handful at most (practice). One ad leaves no fallback; many on a small budget spread data too thin (Meta names "too many ads" as a learning-limited cause).

**Audiences and exclusions**
- **Exclusions beat frequency caps in conversion campaigns.** Exclude converted and recently engaged people; custom audience exclusions stay hard even with Advantage+ audience. A cap exists only for reach and ThruPlay goals.
- **Match the purchaser exclusion to the repeat cycle:** short for fast-moving goods so you can return for the next purchase; long for durable goods and services. Ask the user for the typical repeat interval.
- **Remarketing is its own campaign with its own message** (social proof, objection handling, an offer, a catalog of viewed products). Never mix it with cold prospecting under one campaign budget. Start with three audiences: site visitors of the last month excluding recent buyers; cart abandoners or product viewers of the last couple of weeks; a buyer lookalike for cold scale. Keep remarketing a modest share of the budget and lower it if its frequency climbs fast.
- **Small accounts: no funnel yet.** Below a modest monthly spend keep one or two broad ad sets; build the funnel once traffic and spend grow.
- **Advantage+ sales campaigns** usually make a separate remarketing campaign unnecessary; steer the share for existing customers with the existing-customer budget cap, and run lapsed-customer reactivation as its own effort. They need room: use them when the business sells across the whole country; for one region use a manual sales campaign restricted to that area.
- **Catalog:** segment product sets by product category and run catalog ads broad.

**Leads**
- **Instant forms:** use the higher-intent form type (adds a review step) and qualifying custom questions, including dropdown answers.
- **Teach Meta from the CRM, not the form,** when sales close in a CRM: the conversion-leads goal with the Conversions API for CRM learns from which leads became qualified or sold. It needs a stored Meta lead ID in the CRM, regular stage uploads and a steady lead volume, and takes weeks to show an effect. Check the current minimums on Meta's page before promising it.

**Budget and scaling**
- **Scale a winner** by raising its budget while cost per result stays within target and frequency holds steady. When frequency climbs well above its pre-raise level and CTR drops, stop: add a new audience or creative. Duplicate an ad set to scale only when the copy changes something real (such as the optimization event); an identical copy competes with the original.
- **Expect cost to rise for a while after a raise.** Judge once it settles, over about a week or two; if it rose only a little, keep the raise.
- **When the client cuts the budget,** cut from the weakest ad sets first and protect the best to the end; an even cut punishes the ad sets that sell. Wait a few days between steps.
- **Where to take budget from:** ad sets with saturated frequency or a product category leaving its season; give it to ad sets clearly below target cost. Prefer rotating budget over pausing a weaker ad set; do not cut one that just got fresh creatives or whose season starts.
- **One seller under a shared campaign budget:** keep it in place with most of the budget and move the others to their own small campaign; if they convert there, compare both campaigns' cost per result.
- **Bid strategies:** no cost or bid cap at launch (start on highest volume; a cap from day one strangles learning). A cost per result goal holds the average near the goal (single results can cost more); a bid cap limits the bid in the auction, not the cost per result; a ROAS goal needs purchase value optimization. If a cap chokes delivery, raise or remove it, and move caps in smaller steps than budgets (practice).
- **Engagement and reach:** judge engagement ads against each other on the same result type, move budget from the costliest to the cheapest and always keep the cheapest. For reach, a frequency cap is the right tool (and only there).

**Add to "what usually does not work"**
- "An ad set that spends its whole budget is efficient" (it shows demand; check cost).
- "Configure the 8 prioritized events per domain" (that system was retired in 2025).
- "28-day click attribution" (no longer offered in the ad set setting).
- "A cost per result goal is a hard cap" (it is an average).
- "A higher budget cures high frequency" (it buys repeats).
- "Switch conversion campaigns to traffic while tracking is broken" (pause them instead).
- "Duplicate the ad set to scale" (an identical copy competes with the original).
- "Edit the tired ad" (add a new one).
