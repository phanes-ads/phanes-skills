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
- **Pausing and resuming is not neutral.** Meta lists pausing an ad set as a significant edit and states no duration, so treat resuming as a fresh start: watch it for about a week; if it delivers again treat it as healthy, otherwise switch it off. Prefer budget moves over repeated pause and resume cycles. To remove a weak ad, pause that ad rather than the whole ad set, and keep at least two active ads.
- **Shared campaign budget:** you cannot steer by moving ad set budgets. Steer by creatives, by pausing clearly weak ad sets after a fair window, or by splitting into separate campaigns when the objective truly differs.
- **How high is too high for frequency?** There is no universal ceiling. Frequency matters only together with CTR, cost per result and reach growth.
- Do not edit budget, creatives or audience during learning.
- **Protect new campaigns:** do not pause or cut a new ad set in its first days, whatever the early numbers say.
- **Learning limited** is information about event volume, not proof that the ad set is bad. Meta names these causes: small audience, low budget, low bid or cost control, high auction overlap, an infrequent optimization event, too many ads at once. Its documented fixes: combine ad sets, widen the audience, raise the budget, raise the bid or cost control, choose a more frequent event. **Pick the fix by cause, not by habit:** several ad sets with similar targeting -> consolidate first; only slightly short of the weekly volume -> one moderate budget raise; narrow targeting or manual placements -> broaden; budget too small for deep events -> a more frequent event one step up (add to cart or initiate checkout, never one so shallow it loses intent). Give each step about a week and judge after 2-3 days at the earliest. Never switch a limited ad set off by hand and never "fix" it by duplicating it (a duplicate starts from zero). If it is on target and stable for a couple of weeks, leave it alone.

## 4. Structure and funnel

- Do not run only the bottom of the funnel on a growing account: awareness and mid-funnel traffic can lift the quality of sales campaigns. On a small account keep it to one or two broad ad sets (a split budget starves every part).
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
- Keep Advantage+ automatic creative enhancements off by default for brand control (they can alter composition, text and logo). If you try them, test deliberately against the original ad. Meta lists them among its own fatigue suggestions, so they are an option, not a ban.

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

## Additional checks (Phanes)

- **Exhausted budget is not proof of efficiency.** An ad set that spends its whole budget early shows demand, not efficiency. Raise its budget only if its cost per result is within target.
- **One campaign far costlier than its peers.** Compare it with other campaigns of the same objective in the account. Usually a creative problem, not a budget problem: swap creatives and leave the budget alone, since cutting it hides the cause. Do not apply this on a handful of results.
- **Auction overlap is visible only in Inspect.** Audience Overlap (compare saved audiences) shows the share of shared people; the Inspect tool at ad set level shows auction overlap, where only one of your ads from the same Page enters an auction. Self-competition limits delivery without showing in cost, so look before you blame the audience. Judge same-audience ad sets by cost per result; consolidate when auction overlap limits delivery.
- **Catalog health before catalog performance.** Open Commerce Manager diagnostics first: fix "must fix" issues (missing attributes, policy violations, image quality, categories), then "opportunity" items, and check feed upload errors. A sick feed throttles delivery before any metric explains why.
- **Too many active conversion campaigns on a small account** split the events so every ad set stays limited and the ads overlap in the auction. Many dead or zero-delivery campaigns left active blur the account; pause them.
- **Campaigns past their end date** still marked active clutter every report; pause them and their ad sets.
- **Placement check order.** Before excluding a placement, check the creative fits it (9:16 for Reels and Stories, 4:5 for Feed). Do not judge Marketplace on cost per result. Do not narrow placements to one feed.
- **Lead gen leak points.** Many form opens and few submitted leads: the form or page is broken or too long. Many leads that never answer the phone: fix the form (higher intent, qualifying questions) before the budget.
- **Close the numbers before judging.** Leave the most recent days out of a conversion verdict. Judge an audience change on unique link CTR first and the decision to pause an ad set on cost per result about a week later.
