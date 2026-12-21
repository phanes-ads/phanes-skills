# Meta Ads audit checklist (Phanes)

## 1. Can the numbers be trusted?

- Compare Pixel events to site analytics: views, add to cart, checkout, purchase. The hierarchy must be logical (never more checkouts than product views, never more purchases than add-to-carts).
- Pixel plus Conversions API: both on, deduplicated. Otherwise purchases are double counted.
- Event match quality Good or Great; standard events present.
- Default attribution is 7-day click plus 1-day view (the ad set setting also offers 1-day click, 1-day click or view, and 7-day click or 1-day view; 28-day click and 7-day view are no longer offered there). A gap versus GA4 is expected (view-through, modeled conversions, click-day vs conversion-day crediting). Explain before blaming.
- After fixing tracking, wait 2-3 days before trusting numbers.

## 2. Is something blocking delivery?

Work through in this order: **statuses** (ad rejected or in review, paused at some level, account or campaign spend limit, payment problem), **auction** (audience too narrow, cost goal or bid too low and throttling delivery, several of your ads from the same page entering the same auction), **learning** (learning limited), **history** (frequent pauses, budget or schedule changes).
Budget type also matters: an ad set without its own budget under a campaign budget cannot be steered by moving an ad set budget.

## 3. Learning

- Significant edits that restart learning (documented by Meta): pausing the ad set and changing the optimization event, audience or creative; changes to bid strategy or budget may also count depending on size, and Meta publishes no fixed threshold. In practice, adding a new ad or a long pause is also treated as a restart; this is practice, not a documented rule.
- Depends on size: budget changes and bid strategy or cost goal changes. Meta publishes no percentage threshold; small moves usually do not reset, big ones can. "Plus 20 percent every 3 days" is an industry habit, not a platform rule.
- **When learning ends:** an ad set typically exits learning after about 50 optimization events since its last significant edit; Meta flags "learning limited" when it is unlikely to reach about 50 in the week after that edit. Judge an ad set only after that, or after 5-7 days following an edit when it has enough results. An ad set that has been "learning limited" for well over a week is not "too early": run the repair ladder.
- **Wrong optimization event** (for example Lead events counted as results in a purchase campaign): read the optimization event in the ad set settings first. If it is wrong, do not tweak around it; changing it restarts learning, so plan a clean replacement ad set and let the old one wind down only after the new one has results. Catalog (dynamic) ads follow the same rule; check that the event matches the objective.
- **Reactivating a paused ad set:** Meta lists pausing an ad set as a significant edit without stating a duration; in practice a short pause often does not restart learning (unconfirmed), so a short pause is not a reason to keep it off. Judge it after the normal window rather than on the first day's numbers.
- **Shared campaign budget:** you cannot steer by moving ad set budgets. Steer by creatives, by pausing clearly weak ad sets after a fair window, or by splitting into separate campaigns when the objective truly differs.
- **How high is too high for frequency?** There is no universal ceiling. Frequency matters only together with CTR, cost per result and reach growth.
- Do not edit budget, creatives or audience during learning.
- **Protect new campaigns:** do not pause or cut a new ad set in its first days, whatever the early numbers say.
- **Learning limited** is information about event volume, not proof that the ad set is bad. Meta names these causes: small audience, low budget, low bid or cost control, high auction overlap, an infrequent optimization event, too many ads at once. Its documented fixes: combine ad sets, widen the audience, raise the budget, raise the bid or cost control, choose a more frequent event. Repair ladder: (1) raise the budget moderately; (2) if there is still no improvement after about a week, optimize for an earlier, more frequent event (for example add to cart instead of purchase); judge each step after 2-3 days. Never switch a limited ad set off by hand without trying the ladder.

## 4. Structure and funnel

- Never run only the bottom of the funnel. Awareness and mid-funnel traffic lift the quality of sales campaigns.
- Sales and leads: campaign-level budget with Advantage+ placements and audience gives the algorithm room to learn. Awareness: ad set budgets let you see results per audience and test reactions to posts and creatives.
- Over-fragmentation: many ad sets each with too little budget to exit learning. Fewer, better-funded ad sets beat many starved ones.
- Several ad sets on the same audience are acceptable practice; overlap alone is not a verdict. Judge by cost per result. If several compete and none exits learning, consolidate.
- Keep the number of ads per ad set small so budget is not diluted.
- Naming: a consistent scheme (platform tool tag, client, funnel level, objective) makes every later audit faster.

## 5. Creative and frequency

- **Delivery statuses are a preview, not a verdict.** Meta documents "Creative limited" (cost per result higher than your earlier ads but under twice as high) and "Creative fatigue" (twice as high or more) as Delivery statuses, shown when the audience has seen the same creative too many times; the feature applies only to ad sets with a single creative. Meta's own advice is to add a materially different ad, widen the audience or try Advantage+ creative, and keeping the original ad active may maximize results. Decide on CTR, frequency and results together. Decide on CTR, frequency and results together.
- **Creative age alone is not a signal.** Only metrics count.
- Worn creative (CTR falling, cost per result rising, frequency high): add a **new or significantly changed** ad rather than editing the old one. Do not duplicate the same creative across ad sets.
- **First move is to pause the weakest ads.** The weakest are not only the ones with falling CTR: check conversion value, ROAS and cost per result. If an ad still meets the goal, keep it.
- **Is high frequency a cause or a symptom?**
  - Cause (creative burnout): CTR falls and cost per result rises as frequency rises. Fix: new creatives.
  - Symptom (audience too small for the budget): daily reach stops growing when you add budget. Fix: broaden or change the audience. More budget will not help.
  - Frequency with results inside target can be consciously tolerated.
- Frequency caps only in reach or ThruPlay ad sets; do not use them to fix a worn creative.
- Test by a fixed layout: a few audiences times a few different creatives per audience, one variable at a time, first review after a week.
- Prefer authentic, user-style content and test it against produced creative.
- Keep Advantage+ automatic creative enhancements off (they can alter composition, text and logo).

## 6. Targeting and exclusions

- Sales and leads: broad, with Advantage+ audience, restricted only by the geography where the product is available. Awareness and traffic: interests, to find the best audiences and creatives, then move budget to the winners.
- Exclusions that stop you paying twice: exclude recent engagers and followers from prospecting; exclude recent purchasers (a short window so you can return to them for the next purchase) and add-to-carts from retargeting.
- Demographics: do not apply thresholds by segment. Set a minimum age where needed and leave the rest to the algorithm. Mobile is the vast majority of traffic and conversions; that is normal, not a leak.
- Retargeting needs a minimum audience size before it is worth running.

## 7. Spend but no results: diagnose by funnel step

1. Weak CTR relative to the account's own norm: change creative and copy.
2. Many clicks but few landing page views: site speed or measurement problem. Pause and verify before spending more.
3. Landing page views but no add to cart: offer or page problem.
4. Add to cart but few checkouts or purchases: checkout friction or payment problem.

Each step has one most likely cause, so you fix one thing instead of "making it better".

**CPM high versus the account's own history** has two usual causes: narrow audience (CPM rises with frequency) or creative fatigue (CTR falls with frequency). A low CPM is not a signal; leads and purchases decide.

## 8. When it is fair to judge

- A change: look after about 3 days without deciding; decide after 5-7 days.
- Creative swap: judge on CTR over a few days. Audience or targeting change: longer. Budget change: judge on cost per result over a couple of weeks.
- Judge a ROAS campaign on ROAS over about 30 days, not on a few days.

## 9. Daily routine

1. Are the campaigns that should be delivering generating data at all (even reach)? A stalled account is the first thing to catch.
2. Any errors in campaigns?
3. Budgets as set?
4. Results versus the objective. Switch off creatives or audiences delivering far more expensively than the rest and move budget to the efficient ones.
