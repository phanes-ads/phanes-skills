# Meta Ads export (SYNTHETIC test data) - account currency: PLN
Goal: online store selling running shoes. Period: last 28 days.

## Ad set report (the six ad sets with the highest spend; a few tiny ad sets are omitted, so sums need not match the funnel table)
| Campaign / Ad set | Objective | Budget type | Spend | Results (as shown) | Cost per result | Target CPA | Freq. | CTR (link) wk1 -> wk4 | Delivery / learning | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| Sales - Prospecting broad / Broad PL | Sales (purchase) | Campaign budget | 14,000 | 135 purchases | 104 | 80 | 4.8 | 1.9% -> 1.1% | Active | CPA was 62 in week 1; same 3 ads for 5 weeks |
| Sales - Retargeting / Visitors 30d | Sales (purchase) | Campaign budget | 3,000 | 70 purchases | 43 | 55 | 9.2 | 2.4% -> 2.3% | Active | ads labelled "Creative fatigue" by Meta |
| Sales - Lookalike test / LAL 3% | Sales (purchase) | Ad set budget | 2,100 | 18 purchases | 117 | 80 | 2.6 | 1.5% -> 1.4% | Learning limited | created 12 days ago, 40 PLN/day |
| Sales - Catalog / Catalog all | Sales (purchase) | Campaign budget | 4,200 | 45 results (Pixel "Lead" events counted as results) + 31 purchases | - | 80 | 2.1 | 1.2% -> 1.2% | Active | optimization event misconfigured? unknown |
| Sales - Winter promo / Broad PL 2 | Sales (purchase) | Ad set budget | 280 | 2 purchases | 140 | 80 | 1.4 | - | Paused by user after 1 day | ad set created 2 days ago; "it was too expensive so I paused it" |
| Sales - Prospecting broad / Interests runners | Sales (purchase) | Campaign budget | 3,800 | 29 purchases | 131 | 80 | 3.9 | 1.4% -> 1.3% | Active | audience edited (interests changed) 2 days ago |

## Funnel events (Pixel, 28 days, whole account)
| Event | Count |
|---|---|
| View content | 41,200 |
| Add to cart | 1,130 |
| Initiate checkout | 740 |
| Purchase | 312 |
Shop backend shows 168 orders for the same period.

## Other facts the user gave
- Pixel installed; Conversions API "turned on last month"; nobody checked deduplication.
- Landing page views, reach, CPM and event match quality: NOT provided.
- Meta shows 312 purchases and the shop shows 168 orders. GA4 shows 150 purchases from Meta traffic.
