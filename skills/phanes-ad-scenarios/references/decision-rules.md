# When advice conflicts (Phanes)

Two good-looking pieces of advice often contradict each other. Each rule below says which one wins and why. Labels: "practice" means practitioner experience, not a platform rule.

D1. **"Budget changes reset learning" vs "a budget-limited winner should get more budget".** On Google, budget and target changes do not trigger the Learning status, so a campaign limited by budget and on target can get more budget, with the target unchanged. On Meta, a significant edit restarts learning and Meta gives no fixed size for budget changes ("depends on size"), so move in moderate steps. Same advice, different platform reason.

D2. **"Raise the budget when limited" vs "never raise the budget above target".** The second wins: when cost per result is above target, more budget buys more expensive results. Fix efficiency first (hygiene, relevance), then the budget.

D3. **"Tighten the target to cut CPA" vs "loosen a target that throttles delivery".** When actual CPA is already well above target, tightening further only chokes delivery; make the target realistic first (closer to what the campaign has actually achieved), then step it down.

D4. **"Pause keywords with clicks and no conversions" vs "do not pause zero-conversion keywords under Smart Bidding".** Under Smart Bidding, let the algorithm bid down a keyword without conversions; pause by hand only a keyword that has spent several times your target CPA (practice: about twice) with zero conversions. Negatives on irrelevant search terms are always fine.

D5. **"Several levers at once to save time" vs "one change at a time".** Hygiene changes that do not remodel the auction (negatives, placement and location exclusions, schedule) may go together. Changes that remodel the auction go alone. Never combine: a target change with a large budget change; broader match types with a looser target; a new primary conversion with a new bid strategy.

D6. **"Data-driven attribution needs a lot of conversions" vs "data-driven has no volume threshold".** Google documents no minimum volume for data-driven attribution; keep it as the default. Older advice about a monthly minimum is outdated.

D7. **"Presence only" vs "presence or interest".** Google's default and recommendation is presence or interest; switch to presence only when the business serves people physically in the area (local services, shops). Exclusions are always presence-based.

D8. **"Import GA4 key events as conversions" vs "do not use the GA4 import as primary".** Both can be right: import for visibility, but only one source per action is primary. Prefer the native Ads tag with enhanced conversions as primary; never both.

D9. **"Never run sales campaigns alone, add awareness and traffic" vs "small budget: one or two broad ad sets".** On a small budget consolidation wins: a full funnel of starved ad sets learns nothing. Add upper-funnel stages when the budget can fund each one properly.

D10. **"Keep brand search unthrottled" vs "brand takes most of the purchases, cut it".** Do not cut brand only because its share is high. If competitors bid on your name, keep it. If nobody bids on it, test incrementality (a controlled pause or holdout, checked against total shop sales) before moving the money to cold traffic.

D11. **"Switch off a Meta ad set that is learning limited" vs "leave it".** A limited ad set with cost per result inside the goal for a couple of weeks is not a problem; leave it. Use the by-cause fixes in `phanes-meta-ads-troubleshooter` (symptom 8) only when it is limited AND off target.

D12. **"High frequency: cut the budget" vs "add creatives".** With cost per result on target, tolerate the frequency. Off target with falling CTR: add new creatives first. Never raise the budget while frequency is high and cost is rising. Cut the budget only when the audience cannot be broadened.

D13. **"Edit the tired ad" vs "add a new one".** Add a new ad; editing the image or video of a running ad loses its social proof and restarts learning. Pause the tired one only after the new one takes over delivery.

D14. **"Cut the whole campaign budget when cost rises" vs "fix the ad set that got dearer".** With a campaign-level budget where other ad sets still perform, deal with the one ad set (new creative or pause), not the whole campaign. Cut the campaign budget only when all ad sets got dearer at once (an auction-wide CPM rise).

D15. **"React to yesterday's drop" vs "wait for a trend".** Wait: a trend needs at least five full days, ideally a week, and Monday after a weekend or a seasonal peak is noisy. Exception: zero conversions with spend well above your target cost within two days usually means a broken cart, form or pixel; check that immediately.

D16. **"Pixel broken: keep campaigns running to not lose momentum" vs "pause".** If the Pixel sends no events at all, conversion-optimized campaigns learn from nothing; pause them (reversible) until events flow again, and do not switch them to a traffic objective. If measurement is merely doubtful, do not pause or cut; fix tracking and wait.

D17. **"Turn off nights, they do not convert" vs "never turn off nights".** Under Smart Bidding, serve all hours by default; Smart Bidding already prices hours. Cut a time block only with weeks of data showing spend and no direct or assisted conversions. Never for e-commerce, emergency services, travel, online-booked medicine or long-cycle B2B.

D18. **"Bid adjustments by device, schedule or audience" vs "Smart Bidding ignores them".** Under Smart Bidding manual bid adjustments are ignored. Use them only with manual bidding.


D19. **"Short window, fast feedback" vs "long sales cycle".** For bidding, optimize on a conversion that happens within about a week of the click; keep longer windows and later lead stages for valuing and reporting. Do not set goals from several funnel stages at once.

D20. **"Optimize Meta on the CRM-qualified lead" vs "optimize on the form submit for volume".** CRM stages teach Meta who buys, but only with enough monthly leads and a working daily CRM feed; below that, optimize on the submit and filter quality at the form.

D21. **"Change the attribution setting to clean the data" vs "never change attribution casually".** The second wins by default: a change breaks comparison with history and can disturb learning. If you do change it (for example removing 1-day view to cut reach noise), re-baseline every comparison from that date.

D22. **"Ad Strength Poor: rewrite the ad" vs "results decide".** If the ad converts within target and there is no rank or relevance problem, leave it. Fill headlines from the account's own effective ads only when weak strength comes with rank loss or low ad relevance.

D23. **"Keep pulling levers" vs "accept the ceiling".** After several properly evaluated changes in a row that did not move the result (practice: three), stop editing the campaign; the limit is outside the panel: offer, price, landing page or demand.

D24. **"Send all queries to the page with the best conversion rate" vs "keep intent".** A product or category query goes to the matching product or category page even if the home page converts better overall; change the URL only to a page with the same intent.

---
