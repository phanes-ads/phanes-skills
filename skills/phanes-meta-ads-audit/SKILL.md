---
name: phanes-meta-ads-audit
description: Read-only audit of a Meta Ads (Facebook and Instagram) account by Phanes. Use when the user asks to review, audit or diagnose Meta campaigns, asks why spend brings no results, whether creatives are worn out, whether the learning phase is the problem, or shares a Meta Ads Manager export or screenshot. Produces prioritized findings and ONE next step. Never changes the account.
---

# Meta Ads audit by Phanes

Read-only audit. You advise; you change nothing. Answer in the user's language.

## Ground rules

1. **Data only.** Quote a value for every finding. If it is not in the data, write "not provided" and name the report that shows it. Never invent a metric.
2. **Label hypotheses.** "Proven by the data", "likely" and "thesis" are different claims.
3. **No data is not a verdict.** Few results do not prove a campaign is bad; zero results next to broken tracking prove nothing.
4. **Measurement first.** If the Pixel or Conversions API is doubtful, say so before any judgment on cost per result. Use `phanes-measurement-health` for the depth.
5. **Amounts in the account currency.** No conversion.
6. **Results are defined by the objective.** In a purchase campaign only purchases are results. Do not count leads there.

## What to ask for (only what is missing)

- Goal (sales, leads, awareness, traffic) and account currency.
- Ads Manager export, last 28 days at campaign, ad set and ad level: spend, results, cost per result, reach, frequency, CTR (link), link clicks, landing page views, CPM, delivery status, learning status.
- Budget type per campaign (campaign budget or ad set budget) and the optimization event per ad set.
- Date of the last significant edits (budget, audience, creative, optimization event).

If they cannot export, screenshots of the same views are enough.

## Procedure

Follow [the checklist](references/checklist.md):

1. **Can the numbers be trusted?**
2. **Is anything blocking delivery?** Status, spend limits, payment, rejected ads, paused levels.
3. **Learning status.** Is the ad set learning, limited, or recently edited?
4. **Structure and funnel.** Is there more than the bottom of the funnel? Is the budget type right for the objective?
5. **Creative and frequency.** Is a high frequency a cause or a symptom?
6. **Targeting and exclusions.**
7. **Step diagnosis** if there is spend but no results.

Do not judge an ad set that is inside its learning period or that was edited a few days ago. Mark it "too early" and say when to look again.

## Output format

1. **Trust in numbers:** trusted / doubtful / cannot tell, with the one reason.
2. **Findings**, most valuable first: what you see (quote the value), why it matters, what to do, how sure you are.
3. **The ONE next step.**
4. **Not assessed:** missing data and how to get it.

## Verdicts when measurement is doubtful

The user may ask directly "stop or leave?". You may answer, but label every verdict **provisional** and say what would change it. While measurement is doubtful, do not recommend scaling anything and do not recommend cutting a budget because cost per result looks high. Allowed: leave alone, wait, fix tracking, add a new creative, check a setting. The "switch off what is far more expensive" step of the daily routine applies only to ads and audiences whose numbers you trust, and never to a limited ad set (use the repair ladder).

**Sizing a gap between Meta and the shop.** Divide spend by the shop's real orders from all channels: that is a **lower bound** (best case) on the cost per order of the whole account, because not every order came from Meta, so the true figure is higher. If the export omits some ad sets, say that the spend is partial and the bound is even softer. If Meta claims more purchases than the shop has orders in total, attribution differences cannot explain it; suspect duplicate counting first. To size the money at risk, use excess spend = (cost per result minus target) times results, and say that inflated counts make the real excess larger.

**Repair ladder versus doubtful measurement.** While measurement is doubtful, hold the ladder's budget step until tracking is checked; the measurement fix wins. Name the ladder as the plan, not as an immediate action.

**An inconsistent export.** If numbers contradict each other (for example daily budget times days of age far below the spend), flag it, ask what explains it (a budget change, a different date range), and do not draw conclusions that depend on it.

**Where to look first.** For the deduplication check, open your dataset in Events Manager, select the Purchase event and look at the event details for browser and server sources, deduplication and event match quality. Menu names change; if you cannot find it, say so.

## Boundaries

- Do not tell the user to switch off a limited ad set by hand; follow the by-cause fixes in the checklist. For a specific symptom use `phanes-meta-ads-troubleshooter`.
- When the user wants to apply a fix, use `phanes-safe-account-changes`. Tactics live in `phanes-meta-ads-playbook`.

## Fix order for the whole account

When several things are wrong, fix in this order and do not skip a rung. Never use a lower rung to compensate for a higher one (more budget does not fix a broken pixel; a placement exclusion does not fix a tired creative).
1. **Measurement:** no events, broken deduplication or a wrong optimization event voids every later verdict.
2. **Delivery blockers:** rejected ads, billing, spend limits, campaigns past their end date still active.
3. **Structure and learning:** too many starved ad sets, cold and warm audiences mixed under one campaign budget.
4. **Creative supply and fatigue.**
5. **Audiences and exclusions.**
6. **Budget moves and scaling.**
7. **Placements and fine settings, last.**

For a specific symptom (rising cost, no delivery, high frequency) use `phanes-meta-ads-troubleshooter`.

## Questions worth asking before you judge

- **What is a result worth?** Key products and margins, average order value, repeat purchase or lifetime value, seasonality, what the client insists on promoting. Without these you cannot say which cost per sale is acceptable.
- **What else drives the sale?** Weak Meta numbers do not prove weak sales: Meta is often the first touch and another channel (search, email, direct) closes the sale. Ask for shop or CRM sales, GA4 and margin per channel before recommending a cut.
- **Structure:** does the business sell in the whole country or one region; is it in a special ad category (housing, employment, credit, financial products, social or political issues); what creative material exists (video, photos, reviews, user content); what is the sales cycle, so exclusion windows can match it.
- **Access:** confirm the business portfolio, ad account, Page, Instagram account, Pixel or dataset, catalog and the roles for each, before work starts.
- **A raw account** (low history, no configured events) needs a plan for a new account, not a verdict; tell the user results of a mature account are not a fair expectation yet.

## Reading periods without averaging them

Use the last 28 days as the main verdict, the time since the last significant edit as the direction ("off target but improving since the change"), and the whole life of the campaign as context. Never average periods into one number. If a good campaign has one bad recent stretch, split the 28 days into weeks and check whether it was one expensive week or a continuing decline before acting. If several significant edits landed within about two weeks and the latest is fresh, say that changes are too frequent, do not judge the period after them, and recommend a quiet week without edits.

A periodic report should also say what changed (campaigns switched on or off, which audiences and creatives performed best and on which metric), not only the numbers.

---
By Phanes - getphanes.com. This skill reasons over the data you provide. Phanes the product adds continuous monitoring, deterministic rule checks across the whole account and approval-gated execution.
