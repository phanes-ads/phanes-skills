---
name: phanes-ad-scenarios
description: Ordered action plans for common Google Ads and Meta Ads situations, by Phanes. Use when the user describes a situation instead of a metric - a Black Friday or seasonal sale, the week after a peak, a new shop with no data, a small budget, scaling a winning campaign, taking over an account from an agency, tracking broken after a website change, junk leads, high-ticket B2B with a long sales cycle, a local service business, a drop on both platforms at once, or Google and Meta claiming more sales than the shop recorded. Gives what to do first, next and what to avoid. Advice only.
---

# Ad scenarios by Phanes

Pick the scenario closest to the user's situation, ask the opening questions it lists, and give the ordered plan. Answer in the user's language, quote the user's data, mark what you could not check, and give ONE next step. Anything applied to an account goes through `phanes-safe-account-changes`.

**Order beats volume.** In every scenario fix measurement first, then hygiene that does not disturb learning (negatives, exclusions, placements), then relevance (ads, landing pages), and only then bids, targets and budgets. A step taken out of order is usually undone by the next one.

Two platform facts to keep apart: on Google, budget and target changes do not trigger the Learning status; on Meta, a significant edit restarts learning and Meta states no fixed size for budget changes. Conflicting advice is resolved in `references/decision-rules.md`.

## S1. Time-limited sale or promotion (Black Friday, seasonal sale, launch)
First ask three things: does the PRICE change (discount, markdown), or only the MESSAGE (free shipping, gift, code), or is it just MORE DELIVERY with no offer? How long is the period (a day or two, or weeks)? Is there a product feed?
1. **Feed first (price change only).** Make the feed price and availability match the product page before the start, and check product diagnostics. A price mismatch gets products disapproved exactly when they should serve.
2. **Message inside existing campaigns.** Google Search: add one new responsive ad with the promotion next to the current ones (Google allows at most 3 enabled per ad group). Performance Max: add promotion assets to the existing asset group. Do not build a separate promo campaign.
3. **Meta: promotion ads into the existing sales ad set for that product category, in one batch.** Adding ads is an edit, so do it once, not drip by drip. Keep a small number of ads per ad set on a small budget. Do not edit the creatives that already run and do not change the optimization event before the peak.
4. **Seasonality adjustment only for the peak days.** Google's seasonality adjustment is for short events of about 1 to 7 days. For a period of several weeks do not use it; Smart Bidding adapts to longer shifts on its own. Skip this step entirely if there is no offer (more delivery alone does not change the conversion rate).
5. **Budget only where results are on target,** in moderate steps and with the owner's approval. Google: a campaign "limited by budget" while on target can get more budget straight away. Meta: raise the budget of the ad set that already delivers while cost per result stays inside the goal.
6. **Timing.** If the sale is only days away, add the promotion ads once, now, and then make no further significant edits until the peak: a fresh ad set cannot finish learning in time, so protect what already runs. Make structural changes early enough for Meta learning to finish before the peak (about 50 optimization events in the week after the last significant edit). After the period, switch back to the regular message and bring budgets down with demand, not after it.
**Avoid:** new micro ad sets or a separate campaign for the promotion (split budget, nothing finishes learning); changing the Meta optimization event before the peak; using the "learning limited" fixes on an ad set that is limited but on target; one big unapproved budget jump.

## S2. After the peak (the week after a big sale, December after Black Week)
1. **Expect sales to fall faster than spend.** After a peak, demand drops quickly while budgets tend to come down slowly, so ROAS looks worst in the post-peak weeks. Lower budgets together with demand.
2. **Compare the whole promotion period as one block.** Black Friday moves every year, so part of the promo week can fall into the next month; compare the full event, not calendar months.
3. **Judge the year with year-over-year and daily averages,** not month over month. Month over month mostly shows the season.
**Avoid:** reading the post-peak ROAS dip as broken campaigns; comparing a 28-day February with a 31-day month without daily averages.

## S3. New shop or new account with no data
1. **Verify tracking in the first one or two days,** before there is anything to judge: purchase or lead tag on the confirmation step, firing once; Meta Pixel plus Conversions API deduplicated.
2. **Tell the owner the account is raw.** The algorithms have nothing to learn from yet; expect a longer ramp and plan list building from day one.
3. **Google: start with a volume-building strategy** (maximize conversions or clicks) without a target; a micro conversion close to the purchase (add to cart, begin checkout) may serve as temporary fuel and is removed once purchases have volume. Keep the structure lean: brand separate, few campaigns.
4. **Shopping or PMax with a feed: feed health before bids.** Disapproved or mismatched products cannot be fixed by bidding.
5. **Meta: one or two broad ad sets for sales,** campaign-level budget, Advantage+ placements, no remarketing split until there is an audience to retarget.
6. **Do not judge or pause in the first days.** Protect new campaigns until they leave learning.
**Avoid:** copying a target CPA or ROAS from another account or industry; building a full funnel of many small ad sets on a small budget; switching the optimization event every few days.

## S4. Tight budget
1. **Consolidate before anything else.** Fewer campaigns and ad sets, each with enough budget to learn. Many starved entities stay in learning forever.
2. **Google: put the money on the highest intent first** (brand if competitors bid on it, then the core generic terms that already convert). Do not open Display or broad discovery campaigns yet.
3. **Meta: one or two broad sales ad sets;** a separate remarketing ad set only when the account has enough site traffic to fill it.
4. **Remove targets that throttle delivery** on low-data campaigns; a strategy without a target spends the budget and learns.
5. **Spend a budget increase where it is limited and on target,** never spread across new entities.
**Avoid:** splitting a small budget across both platforms and many funnel stages at once; a percentage step chosen "from the head".

## S5. Scaling a winner
Preconditions: tracking is trusted, cost per result is inside the goal over a fair window, the campaign or ad set is out of learning.
1. **Check the shop, not only the panel.** Before scaling, compare the platform's claimed sales with the shop's orders for the same dates. Scaling on inflated counts scales a loss.
2. **Google, limited by budget and on target: add budget, keep the target.** Not limited by budget: the target is the lever (loosen it for more volume).
3. **Meta: raise the budget of the delivering ad set in moderate steps,** wait several days between steps, and watch frequency, CTR and cost per result after each one.
4. **Add new creatives before frequency wears the winner out.** Never raise the budget while frequency is high and cost per result is rising; that is fatigue, not room to grow.
5. **Expect diminishing returns.** Each extra unit of budget usually brings less profit than the last; check profit after every step, not only revenue.
**Avoid:** doubling a budget in one move; raising a budget and changing the target on the same campaign at the same time; reading a revenue rise as profit when the extra sales came from low-margin products.

## S6. Taking over an account from another agency or freelancer
1. **Read before you change.** Pull 4 weeks of change history to know what is still settling, the conversion action list, negative keyword lists, automatically applied recommendations and automated assets.
2. **Measurement audit first.** Duplicate primary conversions, soft actions marked primary, GA4 import and native tag both counting, Meta purchases without deduplication: inherited accounts often report more than the shop sold.
3. **Review every negative list in full.** Inherited lists often block valuable queries.
4. **Switch off automation you do not control** (auto-applied recommendations, unreviewed automated assets) after reviewing what each would change.
5. **Rebuild rather than rescue** a campaign whose structure or exclusions cannot be understood; reuse its keywords and data, and keep running whatever is clearly performing.
6. **Agree one source of truth with the owner** (shop or CRM revenue) before reporting anything.
**Avoid:** a big restructuring in week one on numbers you have not verified; deleting history (pause or archive instead).

## S7. Tracking broke after a website change (new shop platform, redesign, new checkout or payment provider, new cookie banner)
1. **Freeze decisions and note the change date.** Until the numbers are trusted again, do not cut budgets, pause for zero conversions or move bid targets.
2. **Test the purchase path once per payment method.** Very often one payment method or gateway skips the thank-you page and the purchase event never fires. "Checkouts but zero purchases" is a tag failure, not customer behaviour.
3. **Check what the redirect chain drops.** Redirects can strip the Google click ID (gclid, and gbraid or wbraid on iOS) and UTM parameters; check that auto-tagging still arrives on the landing page.
4. **A new payment gateway or checkout domain:** add the gateway to GA4's unwanted referrals list, and set up cross-domain measurement if checkout now runs on another domain.
5. **A new cookie banner:** confirm consent mode signals (default denied, update to granted after consent). A drop right after a banner launch usually means under-counting, not lost demand.
6. **Meta:** check in Events Manager that browser and server events both arrive and are deduplicated. If the Pixel sends nothing at all, conversion-optimized campaigns are learning from nothing; pausing them until events flow again is the reversible protective step. Do not switch them to a traffic objective.
7. **After the fix, wait two to three days** before trusting numbers, and treat any year-over-year rise in "recorded" conversions around the fix as better visibility, not more sales.

## S8. Lead generation with junk leads
1. **Prove it is junk with the sales team's data,** not with the panel. The panel counts form submits; only the CRM knows which leads became customers.
2. **Block bots and spam at the form:** reCAPTCHA, server-side validation or double opt-in.
3. **Meta instant forms: use the higher-intent form type** (adds a review step before submit) and add qualifying custom questions.
4. **Send lead outcomes back.** Google: store the click ID with the lead and import outcomes ("Qualified lead" and "Converted lead" goals replaced "Imported leads"); enhanced conversions for leads is Google's recommended upgrade of offline import. Meta: the Conversion leads goal learns from CRM stages, not from the form submit (it needs a working CRM integration and enough monthly leads; check Meta's current requirements).
5. **Without a CRM link:** have the client rate leads and assign values by quality; optimize for conversions, not value, if there is no quality data at all.
6. **Exclude low-quality inventory for website lead campaigns,** for example Audience Network on Meta, when placements bring submits that never qualify.
7. **Only then widen match types or audiences.** Widening on a goal that rewards junk buys more junk.
**Avoid:** optimizing for a page view or scroll as a permanent goal; picking optimization goals from several funnel stages at once.

## S9. High-ticket B2B or long sales cycle
1. **Optimize on the deepest stage that still happens soon after the click and often enough.** Google advises using a conversion that happens within about 7 days of the ad interaction for optimization; a closed deal months later is too slow to steer bidding on its own.
2. **Import the later stages anyway** (qualified lead, opportunity, deal) with values, and move optimization deeper as volume allows. Keep the import running at least daily or on a fixed rhythm; Google accepts click-ID based imports up to 90 days after the click.
3. **Match the conversion window to the cycle,** and judge results only after the delay has passed.
4. **Do not switch off nights or weekends just because they convert less in the panel;** decision makers research at odd hours and convert later through another channel. Check assisted paths first.
5. **Exclude kids and gaming app placements** from Performance Max and Display for B2B accounts.
**Avoid:** judging a B2B campaign on last week's closed deals; mixing goals from different funnel stages in one optimization.

## S10. Local service business (plumber, clinic, salon, restaurant)
1. **Location setting by business model.** "Presence" (people physically in the area) fits a business that serves only people on site; "presence or interest" is Google's default and fits most others.
2. **Calls are often the main conversion.** Make sure call reporting is on and calls count as conversions, otherwise call-driven bidding starves.
3. **Local ads run through Performance Max with store goals and through Search;** there is no separate Local campaign type any more. Give a store-goals campaign at least 30 days.
4. **Store visits and local actions land in "All conversions" by default;** decide deliberately whether they feed bidding.
5. **Schedule: opening hours are a starting point, not a rule.** Emergency services (plumber, locksmith, roadside help, vet) should not switch off nights.
6. **Meta: restrict by the geography you serve, keep the audience broad inside it.**

## S11. Results fell on Google and Meta at the same time
1. **A shared drop points to a shared cause.** Check the site and measurement first (checkout, payment, tag, consent banner, site speed), because they sit under both platforms.
2. **Then the calendar:** compare with the same period last year and with daily averages; check whether a holiday or promotion moved.
3. **Then the market:** if many shops dropped at once, the cause can be demand or macro, not the campaigns. Compare the account with its own history.
4. **Only then look inside each platform** with its own diagnosis order.
**Avoid:** changing campaigns on both platforms at once before the shared causes are ruled out.

## S12. Google and Meta together claim more sales than the shop recorded
1. **Expected, up to a point.** When a buyer touched both platforms, each credits itself with the whole sale. Never add platform revenues together as company revenue.
2. **Use the shop or CRM as the referee:** total ad cost against paid revenue (or its inverse, cost share of revenue), without deciding which platform "really" earned it.
3. **Then check each platform alone.** If one platform claims more purchases than the shop has orders in total, attribution cannot explain it; look for double counting in that platform first.

---
By Phanes - getphanes.com. These skills carry a selected part of the knowledge behind Phanes. The product adds continuous monitoring, a deterministic rule engine over the whole account and approval-gated execution.
