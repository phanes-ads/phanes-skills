# Google Ads audit checklist (Phanes)

Each item: what to look at, what a problem looks like, what to do.

## 1. Can the numbers be trusted?

- **Tags fire where and when they should.** Check with Tag Assistant that the conversion fires on the confirmation step (for example the thank-you page), once. Do this within 1-2 days of a launch, without waiting for data.
  Problem: conversions missing, or firing on page load of a non-final page. Do: fix tags first; postpone every other conclusion.
- **Enhanced conversions and consent mode in place.** Problem: undercounted conversions, especially on Safari and in regions with consent banners.
- **One primary action per stage.** Problem: several primary actions that count the same sale or lead inflate conversions and make cost per conversion look better than it is. Do: keep one primary per business stage, make the others secondary.
- **Macro vs micro.** The macro conversion is the sale or the captured lead. Micro conversions (signup, add to cart, checkout start) are for finding where the funnel leaks. Using them as the main bidding goal on a mature account steers money toward cheap, low-value actions. Exception: a new or low-volume account may borrow micro conversions as temporary fuel for Smart Bidding and should drop them once the primary conversion has enough volume.
- **Conversion value.** Ecommerce needs a dynamic value from the store or GA4. Without a real value, ROAS targets mean nothing.
- **Lead quality.** Best: send CRM outcomes back (offline import or enhanced conversions for leads). Without a CRM: assign values by lead quality as the client judges it. Without any quality data: optimize for conversions, not ROAS.
- **Attribution.** Keep the default data-driven model unless there is a specific reason. Changing it breaks comparison with history.
- **Conversion window.** At least as long as the period in which most conversions arrive. A window change affects only future conversions.
- **Recent days are incomplete.** When judging results, leave out the last days equal to the typical conversion delay.
- **GA4 vs Ads gap** is usually explained, not a bug: Ads reports on the click date and GA4 on the event date; counting method differs (one vs every); windows differ; attribution models differ; tagging or consent coverage differs. Align what you can before suspecting tracking.

## 2. Structure

- **Brand separate from non-brand**, brand campaign not budget-limited. Mixed traffic distorts both evaluation and budget.
- **Search split by intent:** brand, brand plus product, generic. Group keywords so each ad group has enough data for Smart Bidding to learn.
- **Match types.** Brand: exact. Brand plus product: exact, phrase, broad. Non-brand: phrase or broad. Broad match needs Smart Bidding. Do not mix match types inside one ad group.
- **Fragmentation.** Many campaigns on near-identical keywords with tiny budgets scatter data and create "zombie" campaigns (traffic without sales). Merge them; brand stays separate.
- **Cross negatives** between Search campaigns (phrase). Brand excluded from generic and Performance Max campaigns, but keep your own brand campaign running if competitors bid on your brand.
- **Networks.** Search campaigns: Display off (run Display as its own campaign).
- **Location.** "Presence or interest" is the default and recommended option; use "Presence" only when the business serves people physically there. Location exclusions are always presence-based.

## 3. Bidding and budget

- **Strategy vs data.** New campaign without history: a volume-building strategy first. Target CPA and target ROAS need enough conversion history; read Google's current minimum for the campaign type before proposing.
- **The target is an average, not a cap.** Individual conversions will cost more or less than the target.
- **Changing a target:** small steps, and not again before one or two conversion cycles. A target that is too tight (CPA too low, ROAS too high) throttles traffic; the fix is to loosen it, not tighten it.
- **Budget limited:** if CPA or ROAS is on target, more budget is reasonable and the target stays. If CPA is above target or ROAS below, do not add budget.
- **Budget not limiting:** the target is the lever (loosen for volume, tighten for efficiency).
- **No target at all:** maximize conversions or value spends the whole budget; actual CPA or ROAS floats with it.
- **Enhanced CPC** is no longer available for Search and Display (since the week of 31 March 2025); campaigns that were not migrated behave like manual CPC. Consider Smart Bidding if there is enough data.
- **Bid limits** are not available with target CPA or ROAS outside portfolio strategies.
- **Learning resets** (judge nothing right after): Google lists these triggers for the Learning status: a new or reactivated bid strategy, campaigns, ad groups or keywords added to or removed from the strategy, and a significant change to the conversion goals. Google states that changes to budgets, targets, creatives or targeting settings never trigger Learning status and take effect in the next auction; performance then adjusts over the conversion cycle. Google advises against several target changes within one conversion cycle, so judge nothing right after a target change either.

## 4. Queries and negatives

- **Search terms report works both ways.** A valuable query missing from the structure should be added. A query with many clicks and no conversions is a candidate to exclude. Judge by CPC, click volume, conversions and cost per conversion. Query length is not a criterion.
- **Negatives hygiene.** Review weekly for high-volume campaigns, at least every two weeks otherwise. Negatives already cover casing and misspellings, but not plurals, close variants or synonyms; add those yourself. In Display, exclude individual apps through placement exclusions unless you advertise an app.
- **Sudden drop?** Check the negative lists first: a valuable query may have been excluded. Review them fully after taking over an account.

## 5. Performance Max

- Brand excluded through brand exclusions and negatives; consider "new customers only" when that matches the goal.
- Compare cost per conversion of PMax and brand Search. Similar cost: no action. PMax pricier: constrain PMax toward Search, keep brand Search unthrottled.
- Top products separated from weak ones; asset groups follow the product structure; audience signals are suggestions that guide the AI, not restrictions; add many search themes.
- Do not judge PMax on a Search timeline. Google has no official statement that it learns slower, but it recommends experiments of 4 to 6 weeks or more (the first 7 days are excluded from results) and learning typically takes 7 to 14 days.

## 6. Creative

- Responsive search ads: more headlines and descriptions give more combinations; keep at least two ads rated Good or better with unique final URLs per ad group (Google allows three enabled). Pin sparingly (pinning can lower performance).
- Ad Strength is feedback on completeness; Google says it is not used for Ad Rank, Quality Score or eligibility to serve. Do not pause an ad only because of it; results decide.
- Assets: sitelinks (at least two on desktop and two on mobile are needed to show; Google recommends at least six with descriptions for high-volume campaigns), callouts, images, phone.
- Test ads for two to three weeks before disabling variants; earlier is deciding on noise.

## 7. Evaluation windows (when it is fair to judge)

| Subject | Wait at least |
|---|---|
| Keyword | about 30 days; no impressions is not a reason to pause (you pay per click) |
| Budget change | about 5-10 days; bid target change about 2 weeks (one to two conversion cycles); conversion goal change: wait for the conversion lag |
| Ad variants | 2-3 weeks |
| New campaign, full evaluation | 10-14 days (with conversion history: 7-10) |
| Negative keyword | immediate |

## 8. Diagnosing "no conversions" and "performance dropped"

No conversions - go in this order: tags and conversion setup, then targeting and products, form length and clarity, keyword competition, daily budget, placements.

Performance dropped - eliminate in this order: budget and competition (are ads serving, and for which queries), seasonality, website health, ad or keyword disapprovals (visible in account notifications), then the negative keyword lists.

## 9. Daily five-minute routine

Disapprovals, blocks, disconnected links, billing. Then yesterday, week and month on clicks, impressions, CTR, cost, conversions, cost per conversion, conversion value, conversion rate, impression share.

## Additional checks (Phanes)

- **Report it as urgent.** An ad group needs at least one active keyword and one approved responsive search ad. One that serves without an approved ad is a setup fault, not an optimization topic. There is no fixed "too few keywords" rule: a single broad keyword can work.
- **When one ad group's CTR or conversion rate is far below its campaign, look inside it before pausing.** Check its search terms, ad copy, competition, impression share and placements. Ignore the gap in a niche, at low volume, or when the group is a deliberate test.
- **Go layer by layer:** (1) conversion tracking and whether the site works; (2) ads, keywords and targeting; (3) competition, impression share and serving hours; (4) the landing page. Pausing the whole group is a human decision after this walk, never the first move.
- **Do not answer "clicks, no conversions" with a budget cut.** Walk it: (1) is a primary conversion counting at all; (2) is the sample big enough for zero to mean anything (compare with the conversion rate you would expect); (3) traffic: how much cost went to queries the keywords do not cover; (4) message: traffic is on target but the ad underdelivers (ad relevance); (5) page: the problem starts after the click (landing page experience). Limit spend only when none of these explains it.
- **Check in this order:** (1) does the drop hit all campaigns or one; (2) did conversion rate fall while CTR and traffic held; (3) did the tag or conversion stop recording (compare GA4 and Ads); (4) did the same weeks last year dip too; (5) did competitors enter or leave (auction insights); (6) is industry search interest down (Trends, Keyword Planner). No conversions together with no impressions and no clicks is always a fault, never a season.
- **Add to the drop checklist:** recent changes in the account (bids, daily budgets, exclusions: read the change history) right after the tag check, and product availability (a best seller out of stock looks like a campaign failure).
- **Signs that a negative blocks good traffic:** the interface flags a keyword as blocked by a negative; clicks and impressions drop on terms that fit the offer. Restore a paused keyword when there is a new price, a new landing page or a test to run.
- **Review the negative lists periodically and remove stale entries,** especially those added in the past only to route traffic between campaigns or ad groups. After a restructure they often block traffic nobody intends to block.
- **When segmenting for waste, look at devices first.** In practice device splits find real gains more often; search partner and network splits usually have too little traffic to decide anything.
- **Do not exclude age or gender ranges and never exclude "unknown".** Each exclusion shrinks reach and "unknown" is usually a large share of real people. Exception: a product made strictly for one group.
- **There is no universal threshold for excluding a location or adjusting bids by geography.** Target what the business serves, use finer areas (cities) to learn where it works, and let the client decide exclusions after seeing the location report.
- **Do not set or judge campaign language in Search, AI Max or the Search part of Performance Max.** Since September 2026 Google matches search ads by the language of the ads. Language settings still matter for YouTube, Display, Discover and Gmail.
- **Read first-page and top-of-page bid estimates only on Manual CPC without an ad schedule.** A high first-page estimate is first a keyword quality signal, not just a reason to bid more.
- **Know the usual misrepresentation causes:** products shown that are not available, hidden business identity, missing return or shipping policy, and business name, address or phone that differ between site and Merchant Center. Fix the data consistency first, then appeal.
- **Provide a GTIN wherever the manufacturer assigned one, show clear return information on the site ("no returns" is allowed), and update the local product feed at least daily.** In the countries Google lists, including the EU, Shopping ads need a Comparison Shopping Service.
