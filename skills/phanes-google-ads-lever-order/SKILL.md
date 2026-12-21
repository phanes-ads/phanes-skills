---
name: phanes-google-ads-lever-order
description: What to change first, second and third on a Google Ads account, by Phanes. Use when the user asks "what should I fix first", "cost per conversion is too high", "impressions lost to rank or budget", "campaign not spending", "should I raise the budget or loosen the target", or any Google Ads performance problem where the order of actions matters. Gives the fix ladder, symptom-by-symptom orders, pairs never to change together and when to stop changing things. Advice only; applying changes goes through phanes-safe-account-changes.
---

# Google Ads lever order by Phanes

A good change in the wrong order is a bad change. Use this when the question is "what do I do first". Check measurement before anything else (`phanes-measurement-health`): every rung below stands on numbers you can trust. Answer in the user's language, quote the data you rely on, and give ONE next step.

Order beats volume: do not skip a rung, and do not use a higher rung to cover a hole in a lower one.

### L1. The master ladder
**Fix in this order, and do not skip a rung.** (1) Measurement: one primary conversion per stage, tags firing once, real values. (2) Settings that leak money before any keyword work matters: Display Network off in Search, location option matching how the business serves, no traffic to a device where the site is broken. (3) Traffic hygiene: negatives from the search terms report. (4) Relevance: ad text, landing page, match types. (5) The bid target. (6) The budget. (7) Structure (merge, split, new campaigns). Each rung only pays off once the one below it is sound; a higher bid or budget on top of broken measurement or junk traffic just buys more of the problem.

### L2. Hygiene changes vs auction-shaping changes
**Split every plan into two kinds of change.** Hygiene changes (negative keywords, placement exclusions, location exclusions, schedule fixes) do not make the bidding model relearn and can be bundled in one step. Auction-shaping changes (bid target, large budget move, match type widening, conversion goal, bid strategy) go one at a time, because otherwise you cannot tell which one moved the result.

### L3. Pairs you never change together
**Never ship these pairs in the same step:** a target CPA or ROAS change together with a large budget change; broadening match types together with loosening the target; changing the primary conversion action together with changing the bid strategy. Each pair hides the cause of whatever happens next and doubles the risk.

### L4. Cost per conversion above target
**Work from the cheapest, safest lever upward.** First: negatives for queries without buying intent and for queries that keep spending without converting, and check the location option (use "Presence" only if the business serves only people who are there). Second: tighten the match type of the most expensive keywords and pause single keywords that have spent several times the target with no conversion. Third: make the target realistic (move it toward what the campaign actually achieves) or send traffic to a page that converts better. Never tighten the target when actual cost is already well above it: the auction starves and only the cheapest, weakest traffic is left. Do not slash the budget as the first answer.

### L5. The user's goal is stricter than anything the account ever achieved
**Do not force an unrealistic target into the bid strategy.** It blocks delivery. Start from the best result the campaign has actually reached, step toward the goal gradually with time between steps, narrow traffic toward proven exact keywords in parallel, and tell the user plainly that the goal is beyond the account's track record so far.

### L6. Impressions lost to rank
**Ask first whether the result is good or bad.** If cost per conversion is on or better than target and the main keywords have good Quality Score, the target itself is choking delivery: loosen it slightly. In every other case quality comes first, in this order: negatives, ad and landing page, tighter match types, and only then the target. If cost per conversion sits right at the target, do nothing: Smart Bidding is deliberately skipping the most expensive auctions. Never raise a Search budget when no impressions are lost to budget and all the loss is rank; the extra money would not be spent.

### L7. Impressions lost to budget
**Raise the budget only when the campaign is comfortably on target and the budget is not the client's hard ceiling.** If the budget is fixed, a slightly stricter target makes the same money buy cheaper conversions instead. Next option: move money from a weaker non-brand campaign with the same goal. Last: narrow schedule or locations. Never add budget while cost per conversion is above target; it scales the loss.

### L8. Exact keywords with no impressions
**Check the keyword status before touching anything.** "Rarely served" (low search volume) means no demand: pause it. If the keyword is eligible but silent, widen exact to phrase, but only if the campaign already has a basic negative list. Pause an eligible keyword only after it has had a fair chance. Loosening the target is the last resort. Never jump from exact straight to broad without negatives and conversion history, never raise budget for keywords that have no volume, and do not add close variants as separate keywords.

### L9. Weak landing page relevance or conversion rate
**Change the destination before you pause the keyword.** First point the ads to another existing page that converts better and fits the query (a category query goes to a category page). Second, move the keyword to its own ad group if it needs a different page from the rest. Pause it only if its cost per conversion is unacceptable. Never pause an on-target keyword just because of its landing page rating: the rating is a diagnosis, not a result. **Never send product or category queries to the home page just because its overall conversion rate is higher;** that rate comes from brand and direct visitors, not cold ad traffic.

### L10. Weak ad relevance or low Quality Score
**Rewrite before you restructure, and only when it costs money.** Edit headlines so they contain the ad group's keyword roots, using material already in the account, and add selling points that other ads of the account use. Split the ad group only when it mixes intents so much that one coherent ad cannot be written. If low-scoring keywords are a small share of spend and cost per conversion is healthy, this is cosmetics: leave it. Never build one-keyword ad groups under Smart Bidding and never pin every position.

### L11. Smart Bidding with too little conversion data
**Remove the target before anything else.** Move target CPA to Maximize conversions without a target (target ROAS to Maximize conversion value without a target), keep the daily budget. Then consolidate campaigns that share geography and language so volume pools in one place. Only if it is still starved, use an event close to the purchase (begin checkout, add to cart) as a temporary goal and switch back once purchases recover. Never make shallow events like page views or scrolls the permanent primary goal.

### L12. Phone traffic converts far worse than desktop
**Treat it as a site fault until proven otherwise.** A big conversion-rate gap with similar click-through rates points to a broken form, cart or payment on phones, not to bad traffic. Check cross-device paths, test checkout by hand on iOS and Android, check mobile load times, and tell the user. Exclude phones only when a defect is confirmed and cannot be fixed quickly, and accept the lost volume.

### L13. Night hours that seem to waste money
**Check before you cut.** Look in GA4 at assisted paths and conversion lag: night clicks often convert the next morning through another channel. Switch off only one continuous block of hours, only after many weeks of clear data. Do not use percentage schedule bid adjustments with Smart Bidding (Google says Smart Bidding does not use them, while the schedule itself is followed strictly). Do not cut nights for e-commerce, emergency services (plumber, locksmith, roadside help, vet), travel and accommodation, online medical booking, or long-cycle B2B.

### L14. Know when to stop
**After several properly judged levers in a row fail, stop changing settings.** If each change had its full observation window and none moved cost or return toward the goal, the bottleneck is outside the account: offer and price competitiveness, the landing page, or demand in the niche. More changes only reset the learning curve; say so to the user.

### L15. Wait per lever type, not one fixed period
**Use a different wait for each kind of change (practice):** negatives about a week (they act at once, you only wait out the conversion lag); a moderate budget move about a week to ten days; a bid target change about two weeks (Google advises giving it one to two conversion cycles); a new ad about two weeks with enough impressions; a match type change about two weeks. A single fixed waiting time for everything is either too slow or too fast.

### L16. Things to ask before advising on levers
**Ask before you pick a lever:** Is the daily budget a hard ceiling or can it grow? Is the goal a cost per result, a return, volume, or visibility? Does the business serve only people physically in the area? Which hours does the business answer calls? Is the product bought once or repeatedly (decides whether buyers are excluded or retargeted)? Is there a CRM that knows which leads became customers?

## When two pieces of advice conflict

- **Loosen the target only when cost per conversion is on target and Quality Score is good; if CTR is clearly below the account average, check match types, CTR and competition first.** One side says the target barely affects rank, the other says a tight target chokes delivery; both are true in different cases.
- **Decide from the segment data, not by default.** Sources disagree (keep on vs switch off); switch partners off when their cost per conversion is clearly worse and their volume is meaningful, keep them when they convert near the main network.
- **Default: do not trim hours based on results under Smart Bidding; restrict only for a real business reason (nobody answers the phone).** A data-based switch-off of one block needs long, clear evidence and never applies to the exception industries in L13.
- **One source treats phrase variants as redundant next to broad under Smart Bidding; label this a thesis to test, not practice.** If you test it, move in small batches and watch impression share and budgets.

---
Use `phanes-google-ads-audit` for a full review and `phanes-google-ads-playbook` for tactics. Before applying anything, `phanes-safe-account-changes`.

---
By Phanes - getphanes.com. These skills carry a selected part of the knowledge behind Phanes. The product adds continuous monitoring, a deterministic rule engine over the whole account and approval-gated execution.
