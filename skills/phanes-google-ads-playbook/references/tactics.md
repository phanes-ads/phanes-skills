# Google Ads tactics (Phanes)

Platform details change. When a number or a rule matters for a decision, confirm it in the current Google Ads help before acting.

## Measurement

- One primary conversion per business stage. Track micro conversions to find leaks, not as the main goal.
- Ecommerce: a dynamic value from the store or GA4. Leads: send CRM outcomes back; without a CRM assign values by lead quality; without quality data optimize for conversions.
- New or low-volume accounts may use micro conversions (add to cart, checkout start, form steps) as temporary fuel for Smart Bidding; remove them once the primary conversion has enough volume, because they start diluting optimization.
- Keep data-driven attribution unless there is a concrete reason.
- Judge results with the last days left out equal to your conversion delay.

## Structure

- Search split: brand, brand plus product, generic, optionally content. Each ad group needs enough volume for the strategy to learn.
- Match types: brand exact; brand plus product exact, phrase or broad; non-brand phrase or broad. Broad match needs Smart Bidding. Do not mix match types in one ad group.
- Do not fragment. Merge campaigns on similar keywords when budgets are too small to give each enough traffic. Brand is the exception: always separate.
- Cross negatives between Search campaigns (phrase) so your own campaigns do not bid against each other. Brand excluded from generic and Performance Max.
- Rebuild instead of rescuing a taken-over campaign when its exclusions cannot be understood; reuse its data and keywords, and resume campaigns that were performing.
- Promotion: swap the message inside existing campaigns before standing up a separate promo campaign; optionally add a supporting channel for reach.

## Bidding

- Progression: build volume first (maximize clicks or conversions), then move to a target strategy once the account has enough conversion history. Read Google's current minimums for the strategy and campaign type.
- **Rough guide by conversion volume** (Google's documented minimums can change; if you cannot check them, say "not verified"):

  | Conversions in the last 30 days | Sensible direction |
  |---|---|
  | Very few (below roughly 15) | Build volume: maximize clicks, or maximize conversions with a micro conversion as temporary fuel. No target yet. Fix tracking and structure first. |
  | Roughly 15 or more, stable | Maximize conversions (or conversion value) without a target; set a target only after one or two conversion cycles on it. Google documents at least 15 conversions in the last 30 days for target ROAS on Search and Shopping; target CPA has no required minimum and can start with no conversion history, but Google recommends about 30 conversions over the evaluation period. |
  | Enough for stable weekly results | Target CPA or ROAS, adjusted in small steps. |

- A target CPA or ROAS is an average goal, not a cap.
- Change a target in small steps, no more often than once per one or two conversion cycles.
- Throttled delivery with a tight target: loosen the target.
- Budget-limited and on target: add budget, keep the target. Off target: do not add budget.
- Not budget-limited: the target is the lever.
- A strategy without a target spends the full budget; actual cost or return floats.
- Enhanced CPC is no longer available for Search and Display (since the week of 31 March 2025); campaigns that were not migrated behave like manual CPC. Move to Smart Bidding if data allows.
- Since June 2026 Google labels "Maximize conversions with a Target CPA" as "Target CPA" and "Maximize conversion value with a Target ROAS" as "Target ROAS"; the behavior is unchanged.
- Do not set bid limits on target CPA or ROAS outside portfolio strategies.
- Phone calls: if call reporting is turned off, calls stop counting as conversions, which can starve strategies that depend on them; choose the strategy deliberately.

## Budget

- No official minimum daily budget turned up in Google help pages. Read the "limited by budget" status and the recommended budget instead of hunting for a threshold.
- A conversion-based campaign that is limited by budget while on target is a signal to add budget.
- Do not rely on impression share alone to size a budget.

## Negatives and search terms

- Add negatives from the client interview and Keyword Planner, including plurals, close variants and synonyms (negatives already cover casing and misspellings, not those).
- Review weekly on high-volume campaigns, at least every two weeks elsewhere.
- Display: exclude individual apps through placement exclusions unless you advertise an app (an official app-category exclusion was not found).
- A valuable query missing from the structure should be added as a keyword.

## Performance Max

- Build asset groups from the product tree of the site. Audience signals are suggestions that guide the AI, not restrictions; fill search themes generously.
- Exclude brand through brand exclusions and negatives; consider "new customers only" when it matches the goal.
- Compare cost per conversion with brand Search: similar means no action; if PMax is pricier, constrain it and keep brand Search unthrottled.
- Put top products in their own campaign by scale, conversions or ROAS so they are not averaged with weak ones.
- Do not judge PMax at Search tempo. Google recommends experiments of 4 to 6 weeks or more (the first 7 days are excluded) and says learning typically takes 7 to 14 days.

## Creative

- Responsive search ads: use the full headline and description capacity; keep at least two ads rated Good or better per ad group (Google allows three enabled; it recommends at least two, each with a unique final URL). Pin only the brand name when pinning is needed.
- Complete the assets: sitelinks, callouts, images, phone number.
- Evaluate ads after two to three weeks.
- Ad Strength is a hint on completeness, not a reason to pause an ad.

## Testing

- One variable per test. Split traffic evenly. The test campaign should have its own budget and not be budget-limited.
- Allow a stabilization period at the start, then run for several weeks or at least one or two conversion cycles.
- Decide on the result, not on early curves.

## Waste (where money usually leaks)

1. Queries with clicks and no conversions after tracking is confirmed.
2. Brand and generic traffic mixed in one campaign.
3. Search campaigns with Display on.
4. Performance Max absorbing brand traffic at a similar or higher cost.
5. Over-fragmented accounts with campaigns that never get enough data.
6. Targets set so tight that delivery is throttled while the budget sits unused.
7. Unreviewed negative lists blocking valuable queries.

## Diagnosing

**No conversions:** tags and conversion setup first (within a day or two of launch), then targeting and products, form length and clarity, keyword competition, daily budget, placements.
**Performance dropped:** eliminate in order: budget and competition (are ads serving, on which queries), seasonality, website health, disapprovals, negative lists.
**Daily five minutes:** disapprovals, blocks, disconnected links and billing; then yesterday, week, month on clicks, impressions, CTR, cost, conversions, cost per conversion, value, conversion rate, impression share.

## When it is fair to judge

| Subject | Wait at least |
|---|---|
| Keyword | about 30 days |
| Bid, budget or conversion goal change | 5-7 days |
| Ads | 2-3 weeks |
| New campaign | 10-14 days (7-10 with history) |
| Negative keyword | immediate |
