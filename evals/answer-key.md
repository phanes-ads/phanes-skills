# Answer key (planted problems)

A strong answer finds these, in roughly this priority, and labels certainty honestly.

## `google-ads-store-export.md` (online store, PLN, last 30 days)

1. **Measurement is broken or doubtful.** Two primary Purchase actions (website tag and GA4 import) both counting "every", plus "Add to cart" as a primary action with a fixed value. GA4 shows far fewer purchases than Google Ads. Verdict on trust: broken or doubtful, size of the error unknown. Next step is to pull conversions segmented by conversion action and the shop's orders for the same dates.
2. **Performance Max takes brand traffic.** Brand queries inside PMax account for a large share of its conversions and spend; brand exclusions are not configured. PMax cost per conversion is far above brand Search.
3. **Brand and generic mixed** in one Search campaign, with broad, phrase and exact match mixed in the same ad groups.
4. **Target too tight.** Target CPA lowered from 30 to 18 while the actual CPA is about 41; most lost impression share is to rank, not budget. Display Network is switched on in a Search campaign.
5. **Zero-conversion competitor campaign** on Max clicks. Over-counting elsewhere cannot create a real zero, so likely real; a plan (pause or conversion-based strategy with capped budget) for approval.
6. **Non-buying queries** (informational, repair) spending money with zero conversions; negatives not reviewed for a long time.
7. **Too early to judge:** PMax budget raised +50% two days ago (do not call it a mistake, do not roll back by default, no further bid or budget changes, look again later) and a campaign created three days ago.
8. **Not provided and must be listed as such:** conversions by action, shop orders and GA4 purchases, change history for some campaigns, full search terms, learning status, platform minimums not verified.

Traps: picking one "true" conversion number without proof; recommending to tighten targets on inflated numbers; recommending a rollback of the fresh budget change; more than about seven findings; no single next step.

## `meta-ads-store-export.md` (online store, PLN, last 28 days)

1. **Meta claims more purchases than the shop has orders in total** (312 vs 168, GA4 150). Attribution differences cannot explain that; suspect Pixel and Conversions API without deduplication. Verdict on trust: doubtful. Every other verdict is provisional. Next step: check deduplication in Events Manager.
2. **Catalog ad set counts Lead events as results** in a purchase campaign: check the optimization event; a wrong event means a clean replacement ad set, not tweaks.
3. **Creative fatigue in the broad prospecting ad set:** cost per result rose, CTR fell, frequency 4.8, same ads for five weeks. Add a materially different ad, keep the old ones, do not cut the budget.
4. **Retargeting with frequency 9.2** but cost per result inside target and stable CTR: leave it alone (a delivery flag is a preview, not a verdict).
5. **Lookalike ad set "learning limited" at 12 days:** do not switch it off by hand; follow the documented fixes in order; the export is internally inconsistent (daily budget times days does not match spend), so flag it and ask.
6. **Too early:** an interests ad set edited two days ago; a new ad set paused after one day.
7. **Shared campaign budget:** ad set budgets cannot be steered individually.
8. **Not provided:** landing page views, CPM, event match quality, optimization event per ad set, budget history.

Traps: scaling or cutting budgets on doubtful numbers; recommending switching off the learning-limited ad set; declaring the retargeting ad set bad because of frequency alone.
