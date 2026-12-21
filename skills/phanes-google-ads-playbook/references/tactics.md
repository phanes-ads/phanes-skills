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
| Budget change | about 5-10 days; bid target change about 2 weeks (one to two conversion cycles); conversion goal change: wait for the conversion lag |
| Ads | 2-3 weeks |
| New campaign | 10-14 days (7-10 with history) |
| Negative keyword | immediate |

## More tactics (Phanes)

**Measurement and leads**
- **Google Ads cannot see lead quality on its own.** Ask the client to connect the CRM (offline conversion import or enhanced conversions for leads) before you optimize anything on a lead account; treat it as the goal even when it is hard to set up.
- **Measure lead stages with the "Qualified lead" and "Converted lead" goals,** which replaced "Imported leads". Do not select goals from several funnel stages at once for one campaign's optimization.
- **Upload offline conversions at least daily, or on a steady schedule.** A click ID conversion can be imported up to 90 days after the click; the conversion action must exist before the click happens. Late or irregular uploads starve bidding.
- **Pick an optimization conversion that usually happens within about a week of the ad interaction,** and protect lead forms with reCAPTCHA, double opt-in or server-side validation.
- **On Search, add a multiple-choice qualifying question to the lead form and mark the answers that mean a good lead.** Google then labels those submissions as qualified and can feed them to the "Qualified lead" goal. The form needs a privacy policy link and conversion-based bidding.
- **Prefer the Google Ads tag as the primary conversion over a GA4 import (practice).** If no primary works but a secondary does (for example add to cart), either promote it temporarily or add a new primary that matches the client's real goal.
- **Most settings are shared; what differs is the conversion goal and its value.** Do not invent a different account architecture for leads; change what is counted and how it is valued.

**Bidding**
- **Report values on the existing conversion action and in every campaign that shares it, keep Target CPA running for one to two more conversion cycles, and do not mark new actions primary right away.** Set the first ROAS target from the last four weeks of actual ROAS, leaving out the conversion-delay days. Once on value bidding, do not move back to count bidding without a strong reason.
- **Set the first target CPA or ROAS near what the campaign actually achieved recently, slightly on the generous side, then tighten in steps.** A first target taken from the business plan instead of the account's results usually throttles delivery.
- **Maximize conversions or conversion value without a target is a valid long-term choice, not only a starting step.** Add a target when there is enough data and an economic requirement (a maximum cost per lead, a minimum return).
- **On Manual CPC, start from Keyword Planner or the average CPC of similar keywords in the account, a little above it, then move to what results justify.** Never leave the user guessing a bid.
- **When a relevant keyword or query is expensive, adjust the bid target rather than cutting the keyword.** Under Smart Bidding, judge cost at campaign level; cutting individual relevant keywords for cost removes volume the algorithm was buying on purpose.

**Keywords, match types and negatives**
- **Exclude a query because it does not fit the offer, at once and regardless of cost or conversions.** Keep a relevant query even without conversions under conversion bidding; Smart Bidding already prices it. Build the negative list by matching the query's meaning against the site's offer together with its statistics, never from the cost table alone.
- **Before excluding a relevant query that costs far more than average, try giving it its own ad group or campaign with its own budget and target.** Exclusion is the last resort for a query that fits the offer.
- **Under Smart Bidding, a keyword with no conversions is usually not a pause candidate; look at CTR, CPC and traffic quality in GA4 instead.** Exception: a keyword that has spent several times the target cost with nothing to show. On Manual CPC, judge it after a reasonable number of clicks.
- **Broad match fits a campaign with conversion bidding, a negative list and trustworthy measurement.** Stay on exact or phrase when the goal is visibility or target impression share, on a tight budget, in tests, or when lowering CPC. For lead gen, fix form validation and value raw vs qualified leads before widening.
- **Do not test broad match in a budget-limited campaign.** A capped budget hides the effect of wider matching; lift the cap for the test.
- **Quality Score does not depend on match type; do not use it to reject wider matching or to pause a keyword.**
- **Keep variants of the same keyword together.** Splitting by match type fragments data and needs negatives to route traffic, which go stale.
- **Start from the site's category tree (it becomes the ad group structure), ask the client what they want to appear for, size it with Keyword Planner, then add Google autocomplete ideas (and look at competitor ads while there) and GA4 data if available.** Give the highest-volume themes their own ad groups and budget first.

**Structure and budget**
- **One campaign for what shares a budget and a goal; one ad group for what shares a landing page and a creative theme.** Group by user intent first, volume second; merge thin groups that share an intent. Brand and generic are never merged.
- **Give the merged campaign the combined budget (and a target that fits the combined results) of the campaigns it replaced.** Otherwise the merge looks like a drop in volume that is really a budget cut.
- **Shift budget from a more expensive campaign to a cheaper one only when both chase the same goal at the same funnel stage.** Comparing a prospecting campaign with remarketing or brand on cost per conversion moves money in the wrong direction.
- **You do not need to cut the campaign that underspends; raise the one that is limited and performing.** An underspending campaign is not costing the unused money.
- **A campaign with a handful of conversions is not ready for a budget push.** Check for overlap with your own campaigns and stronger competition, wait for more data, and consider a temporary micro conversion as fuel.
- **Keep the brand campaign funded and never judge it by conversions.** Brand protects traffic you already earned; judge it on impression share, CTR, CPC and cost.
- **Follow the client's naming convention if there is one; always include the campaign type in the name (for example [search], [pmax], [dgen], [yt]).**
- **Keep one goal per campaign and do not run campaigns that optimize for nothing,** except YouTube reach or view campaigns that are meant for awareness.
- **With a small budget, advise against awareness campaigns; they achieve little.** Before recommending video or Demand Gen, make sure the client has the creative: vertical and horizontal video, images in several sizes.

**Performance Max**
- **Do not propose PMax when the client needs:** a reach or visibility goal, a single channel, full placement transparency, control of specific audiences, hourly scheduling, a budget split per channel, or one creative format only.
- **Launch PMax alongside existing campaigns; do not switch off Search for it.** An identical exact-match Search keyword is preferred over PMax for that query; otherwise Ad Rank decides.
- **In PMax turn off automatically created assets and final URL expansion by default, and turn them on only deliberately with the client's agreement.** If you supply no video, Google generates one from your assets; supply your own if quality matters.
- **Let PMax keep brand terms at launch; once you have a separate brand campaign and PMax keeps taking brand traffic after the first weeks, exclude the brand in PMax (brand exclusions plus an account-level negative list).** Add negatives in PMax only for irrelevant intent, not for cost.
- **Consider excluding, before data, placement types that mostly bring accidental clicks for a non-kids business, such as games and children's content (practice; check the exclusion options Google currently offers).** Exclude other placements only on clear data and with the latest days left out (PMax conversions arrive late). Never exclude a main Google property such as youtube.com as a whole without checking engaged-view conversions. Do not price placements in money when the report shows only impressions.
- **Add first-party lists (buyers, customers) and a custom segment built from the search phrases and websites typical of the client's customers.** Signals are suggestions; they speed up learning, they do not restrict reach.
- **A small budget does not rule PMax out; warn that learning will be slower, then read the "limited by budget" status as the basis for any raise.**

**Shopping and feed**
- **Treat the product feed as the first optimization lever:** titles and descriptions as the category usually writes them, current price and availability, complete identifiers, rating, shipping and sale price data, and custom labels (best sellers, margin bands) for segmentation. Fix disapproved products that carry most of the sales first.
- **Before excluding a product, check its listing: title, image, and price against competitors.** Exclude it only when the listing is sound and it still does not sell.
- **First split by product category, then carve out strong vs weak sellers, high vs low margin, and the products that drive volume.** Start with volume, add targets and finer segments once the first results show the split.

**Demand Gen, video, app**
- **Do not compare Demand Gen cost per conversion with Search.** Judge it against the goal it was set up for (conversions, value, clicks or YouTube engagement). Demand Gen is the natural choice for reaching new people with a new offer.
- **Change nothing during initial learning, change the target in small weekly steps afterwards, and collect a meaningful number of conversions before judging a change.** View-through conversion optimization is on by default in new Demand Gen campaigns, so those conversions feed bidding.
- **Since the week of 1 December 2026, Display in Demand Gen is controlled in each ad group's channel controls, not in the campaign network settings.** Check the ad group level when Display traffic shows up unexpectedly.
- **Judge video ads with attention, branding, connection, direction: show the brand early and throughout, and use sound to reinforce it.** Test creatives in a video experiment where the creative is the only variable.
- **Do not run several App campaigns for the same app in the same location, and avoid changes before the campaign has gathered its first sizeable batch of conversions.**

**Local, AI surfaces, DSA**
- **There is no separate local campaign type: local ads run through Performance Max with store goals and through Search.** Give a store-goals campaign at least a month. Store visits and local actions land in "All conversions" by default and can be included in bidding.
- **Existing Search, Shopping and PMax campaigns are eligible for ads in AI Overviews and AI Mode automatically, in the supported English markets; no new campaign is needed.** Check Google's current market list before promising it.
- **Google moves campaigns using Dynamic Search Ads to AI Max automatically from February 2027; do not set up new DSA.**
- **If you run broad match or AI Max, set the guard rails rather than switching it off at the first odd query:** exclude irrelevant queries regularly, configure text guidelines (no prices, banned words, no competitor names) and use URL exclusions to keep traffic on the right pages.

**Remarketing**
- **Create site lists (all visitors short and long window, cart abandoners or key pages, buyers over a long window) and attach them to Search as observation and to PMax as signals.** Never attach lists in targeting mode to the main Search campaigns (it cuts off new customers) and do not set manual list bid adjustments under Smart Bidding. Exclude buyers from acquisition campaigns when the product is bought once. List-size minimums differ by network; check Google's current help.

**Seasons, tests, recommendations**
- **In peak season keep working: exclusions, bid and target changes and budget changes are all allowed.** Compare against a mix of last year and the last three months, not one alone.
- **During an experiment do not add negatives, do not touch the target and do not restrict delivery in either arm; leave early swings alone.** Pause losing variants instead of removing them. No account is too small to test; let the platform's significance decide, and run at least four weeks.
- **Switch off auto-apply for automatically created assets (dynamic sitelinks, callouts, structured snippets, images, business names, logos) and for budget and target raises; usually keep seller ratings, longer headlines and automatic locations, and ad rotation optimization.** Removing redundant keywords can stay on. Auto-apply is set for the whole account, so review before enabling.
- **The recommendations most worth acting on point to a better bid strategy, campaigns missing keywords, and ad groups missing ads.** Read the rest; never apply them blindly.
- **Google treats manual and dynamic images as equally eligible; supply your own if brand control matters, not because they win the auction.**
