# Google Ads export (SYNTHETIC test data) - account currency: PLN
Goal: online store selling running shoes (brand: "ExampleBrand"). Period: last 30 days (to yesterday).

## Campaign report (30 days)
| Campaign | Type | Bid strategy | Daily budget | Cost | Clicks | Impr. | Conversions | Conv. value | Search IS | IS lost (budget) | IS lost (rank) | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Search - Brand+Generic | Search | Target CPA 45 | 330 | 9,800 | 6,100 | 91,000 | 410 | 61,000 | 58% | 2% | 21% | brand and generic keywords in the same ad groups |
| PMax - All products | PMax | Max conv. value (tROAS 280%) | 740 | 22,000 | 17,800 | 1,350,000 | 380 | 52,000 | - | - | - | budget raised +50% 2 days ago |
| Search - Generic | Search | Target CPA 18 | 210 | 6,300 | 4,900 | 110,000 | 154 | 21,500 | 27% | 1% | 63% | tCPA lowered from 30 to 18 fourteen days ago; Display Network ON; actual avg CPA 41 |
| Search - Competitors | Search | Max clicks | 65 | 1,900 | 780 | 15,400 | 0 | 0 | 12% | 0% | 48% | - |
| Search - New Launch (trail shoes) | Search | Max conversions | 100 | 300 | 210 | 5,200 | 0 | 0 | 31% | 0% | 20% | campaign created 3 days ago |

Cost per conversion shown by account: 40,300 PLN total cost / 944 conversions (as reported by the account).

## Conversion actions
| Name | Goal | Primary | Counting | Window (click) | Value |
|---|---|---|---|---|---|
| Purchase (website tag) | Purchase | Yes | Every | 30 days | dynamic order value |
| Purchase (GA4 import) | Purchase | Yes | Every | 30 days | dynamic order value |
| Add to cart | Add to cart | Yes | Every | 30 days | fixed 5 PLN |
| Newsletter signup | Sign-up | No | One | 30 days | none |

## Search terms (top, 30 days; all campaigns)
| Search term | Campaign | Clicks | Cost | Conv. |
|---|---|---|---|---|
| exampleBrand | PMax - All products | 2,900 | 3,050 | 118 |
| examplebrand shoes | PMax - All products | 1,350 | 1,480 | 54 |
| examplebrand outlet | Search - Brand+Generic | 1,100 | 880 | 71 |
| running shoes women | Search - Generic | 640 | 1,020 | 22 |
| running shoes cheap | Search - Brand+Generic | 410 | 690 | 3 |
| how to clean running shoes | Search - Generic | 390 | 560 | 0 |
| running shoe repair near me | Search - Generic | 270 | 410 | 0 |
| nike air zoom | Search - Competitors | 330 | 790 | 0 |
| adidas ultraboost sale | Search - Competitors | 280 | 670 | 0 |
| asics gel | Search - Competitors | 170 | 440 | 0 |

## Other facts the user gave
- "GA4 shows far fewer purchases than Google Ads, but I never checked why."
- No change history provided for Search - Brand+Generic and Search - Competitors.
- Brand exclusions in PMax: not configured. Negative keyword lists: "I think we have one list, not reviewed for a year."
- Match types: ad groups in Brand+Generic contain broad, phrase and exact keywords together.
