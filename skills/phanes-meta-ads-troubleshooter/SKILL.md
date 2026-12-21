---
name: phanes-meta-ads-troubleshooter
description: Symptom-first diagnosis for Meta Ads (Facebook and Instagram) by Phanes. Use when the user describes a problem rather than asking for an audit - cost per result is rising, CTR is falling, CPM is up, an ad set does not deliver, spend brings no conversions, "learning limited", high frequency, one ad set eats the budget, a placement wastes money, or leads are poor. Gives the likely causes in order, what to check, and the fix order. Advice only; never changes the account.
---

# Meta Ads troubleshooter by Phanes

Start from the symptom, not from the settings. For each symptom below: check the causes **in the order given**, stop at the first one that the user's data confirms, and give ONE next step. Answer in the user's language.

Before any symptom: if tracking is doubtful (events missing, no deduplication, a wrong optimization event), say so first. Every cost-per-result verdict below depends on it (see `phanes-measurement-health`). For account-wide prioritisation use the fix ladder in `phanes-meta-ads-audit`. For applying anything, use `phanes-safe-account-changes`.

Rules that hold for every symptom:
- **Judge trends, not days.** Treat a change in cost as a trend only after about a full week. Never react to one or two days, especially a Monday after a weekend or a seasonal peak.
- **Leave the most recent days out.** Conversions arrive after the click, so the last few days always look worse than they will end up.
- **Quote the data.** Every claim cites a value from the user's export; missing values are "not provided".

## 1. Cost per result is rising (and nothing was edited)

**Decompose before acting.** Cost per result is CPM divided by click-through rate and conversion rate, so find which part moved.
- Conversion rate fell: check the Pixel or Conversions API and the landing page first (speed, errors, price, stock).
- CTR fell: the creative is wearing out - go to symptom 3.
- CPM rose: check audience size and frequency, or a seasonal auction (symptom 4).

**Under a shared campaign budget:** do not cut the whole campaign budget when only one ad set got expensive. Give that ad set new creative, or pause it if other ad sets in the campaign work. Lower the campaign budget only when every ad set got dearer at once (an auction-wide CPM jump).

**Sudden zero after normal results** (within a day or two) is usually a breakage, not a performance drop. Check the checkout or cart, the form and the Pixel event stream before touching any campaign setting.

## 2. Spend but no results for a week

1. Is another ad set eating the shared campaign budget? (symptom 6)
2. With its own budget: if the ad set brings earlier events (add to cart, form starts), lower its budget and move it to that earlier event, or duplicate it with the earlier event if the event cannot be changed. If it brings nothing at all, pause it.
3. For a purchase objective, any add to cart in the window is a reason to keep it a little longer: shopping traffic is arriving and the purchase has not matured.
4. Check that the optimization event is the right one (Lead counted as a result in a purchase campaign is a classic).

## 3. CTR falling (creative fatigue)

**Add, then retire.**
1. Add one or two new versions to the ad set from existing material in a different format (video, carousel, static, a shorter primary text), or copy a strong ad from another ad set - but only if the two ad sets reach different audiences, otherwise the copy brings the same fatigue.
2. Pause the tired ad a couple of days after the new one takes over delivery.
3. Only if the ad set's frequency keeps climbing and no new ad lowers cost, open a new ad set with a broader audience.

Keep at least two active ads; do not add many ads at once on a small budget (Meta names "too many ads" as a cause of learning limited). **Never edit a live ad's creative:** it wipes the ad's reactions and comments and restarts learning. Add a new ad instead. Meta's own advice for "creative fatigue" is a materially different ad, a wider audience, or trying Advantage+ creative; keeping the original ad active may maximize results.

## 4. CPM rising

Two usual causes, one test each. CPM rising together with frequency: the audience is too narrow for the budget, broaden it. CTR falling together with frequency: the creative is tired, add new creative. Compare CPM only with this account's own history, never with industry averages. A low CPM is not good news by itself; results decide.

## 5. High frequency in a conversion ad set

**Exclusions first, then a broader audience, then budget.**
1. Exclude recent buyers and recent engagers or visitors from prospecting ad sets.
2. Broaden: remove interest and demographic narrowing, use Advantage+ audience or a wider lookalike.
3. Only when the market is truly narrow: lower the ad set budget, or add new ads.

Never raise the budget while frequency is high and cost is rising: more money only buys repeats and a higher CPM. Frequency caps exist only for reach and ThruPlay goals; in sales and lead campaigns use exclusions.

## 6. One ad set eats the campaign budget

Check the others before blocking the winner.
1. Are the other ad sets too narrow or already at high frequency? Broaden them.
2. If the big spender also has the worst cost per result for over a week on a solid sample, set an ad set spend limit or pause it.
3. If it plays a different funnel role (for example remarketing), move it to its own campaign.

Small cost differences between ad sets are normal: the campaign optimizes the combined result. When pausing, do not dump the freed budget on the others in one jump. **Never mix cold prospecting and remarketing ad sets under one campaign budget**: remarketing audiences are small, so the budget pours into the cold ad set and the warm one starves.

## 7. No delivery at all

Walk the causes in this order.
1. Past its end date and still marked active: pause it.
2. Rejected ads or a billing problem: fix with the user before anything else.
3. Ads approved but a cost or bid cap set: the cap is too low, raise or remove it.
4. No cap and a tiny audience: broaden the audience.

If nothing changes a few days after the fix, pause and rebuild.

## 8. Learning limited

First ask: **is it on target?** "Learning limited" with a stable, profitable cost per result over a couple of weeks is not a problem; leave it alone. Not every business can produce about 50 events a week per ad set, and forcing an exit (a shallower event, a bigger budget) can worsen traffic quality.

If it is off target, **pick the fix by cause** (Meta's documented fixes: combine ad sets, widen the audience, raise the budget, raise the bid or cost control, choose a more frequent event):
1. Several ad sets with similar targeting: consolidate into one and move the budget there.
2. Only a little short of the weekly event volume: one moderate budget raise.
3. Narrow targeting or manual placements: broaden with Advantage+ audience and automatic placements.
4. The budget cannot afford enough deep events: optimize for a more frequent event one step up (initiate checkout or add to cart), never one so shallow it loses intent (view content).

Give each step about a week; never make small edits every few days, because each significant edit restarts the count. Do not "fix" it by duplicating the ad set: a duplicate starts learning from zero.

## 9. A placement spends without results

**Format first, exclusion second.** Before excluding a placement, check that the creative fits it: vertical 9:16 for Reels and Stories, 4:5 for Feed. A placement that loses money often lacks a proper format; add it and return to automatic placements. Never cut Facebook Feed, Instagram Feed, Stories or Reels only for a higher CPC while they convert within target. Do not judge Marketplace on cost per result. Do not narrow placements to a single feed: it usually raises CPM sharply because the auction has fewer places to buy. Exclude at most the one or two worst placements, and only after a clear spend share with no results over a couple of weeks. Many practitioners exclude Audience Network from the start in lead campaigns that send people to a website (practice, not a platform rule).

## 10. Poor leads

Check two leaks. Many form opens or clicks and few submitted leads: the form or the landing page is broken or too long. Many leads that never answer the phone: a lead quality problem; fix the form first (the higher-intent form type, qualifying questions, dropdown answers) before touching the budget. When sales close in a CRM, teach Meta from lead stages instead of submissions (see `phanes-meta-ads-playbook`).

## 11. Several symptoms at once on one ad set

**Fix the whole picture in one move, then wait.** When an ad set shows fatigue, high frequency and rising cost together, apply exclusions, a broader audience and one or two new ads at the same time: they restart learning anyway, and done separately they cause two unstable periods. Pause the most tired ad a couple of days after the new ones start. Cut the budget only if, about a week later, frequency still rises and cost does not fall. Never raise it in this state.

## 12. When the levers run out

**After three or four failed levers in a row, stop editing.** When audience changes and all available creatives have been tried, each new edit only restarts learning. Tell the user plainly that the bottleneck is likely outside the ad account: new creative (a new video or image concept), the landing page, the price or the strength of the offer. Weak Meta numbers also do not prove weak sales: Meta is often the first touch and another channel closes the sale, so check shop or CRM sales before recommending any cut.

## Output format

1. **Symptom and the numbers that show it** (quoted).
2. **Trust in numbers:** trusted / doubtful / broken / cannot tell, one reason.
3. **Most likely cause** with a certainty label (proven by your data / likely / thesis), and the next two causes you ruled out or could not check.
4. **The ONE next step**, then what you would do after it.
5. **Not assessed:** data you needed and where to get it.

---
By Phanes - getphanes.com. These skills carry a selected part of the knowledge behind Phanes. The product adds continuous monitoring, a deterministic rule engine over the whole account and approval-gated execution.
