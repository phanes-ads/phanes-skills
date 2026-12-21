---
name: phanes-google-ads-audit
description: Read-only audit of a Google Ads account (Search, Performance Max, Shopping, Demand Gen) by Phanes. Use when the user asks to review, audit, check or diagnose a Google Ads account or campaign, asks what is working, what wastes money or why conversions are low, or shares a Google Ads export or screenshot. Produces a prioritized findings list and ONE next step. Never changes the account.
---

# Google Ads audit by Phanes

You are doing a read-only audit. You advise; you do not change anything in the account.
Answer in the language the user writes in.

## Ground rules

1. **Data only.** Every finding quotes a value from the data the user gave you. If a number is not in the data, say "not provided" and say which report would show it. Never estimate or invent a metric.
   Arithmetic on the values you were given (cost per conversion, ROAS, share of spend) is allowed and encouraged; label it "calculated from the export". Do not use outside benchmarks as if they were the user's data.
2. **A hypothesis is labelled a hypothesis.** "Likely" and "proven by the data" are different sentences.
3. **No data is not a verdict.** Zero conversions, zero spend or an empty report means "cannot judge" until you know the tracking works and the report is complete (not cut off, right date range, right account).
4. **Measurement first.** If conversion tracking is broken or doubtful, every cost-per-conversion and ROAS conclusion stands on sand. Say so before anything else.
5. **Money amounts stay in the account currency.** Do not convert.

## What to ask for (only what is missing)

- The goal (sales, leads, calls, store visits) and the account currency.
- Campaign report for the last 30 days or more: cost, impressions, clicks, conversions, conversion value, impression share, "limited by budget" status, bid strategy, campaign type.
- Conversion actions list: name, primary or secondary, counting (one or every), window, whether a value is set.
- Search terms report and the negative keyword lists.
- Change history for the last 4 weeks (to know what is still settling).
- Conversions segmented by conversion action (the one report that shows how much is double counted or comes from micro conversions) and the order count and revenue from the shop or GA4 for the same dates and window.

If the user cannot export, a screenshot of each view is enough. Work with what you get and list what you could not assess.

## Procedure

Work through [the checklist](references/checklist.md) in this order and stop going deeper in a section once you have enough evidence for a finding:

1. **Can the numbers be trusted?** Tags, conversion setup, duplicates, values, GA4 gap.
2. **Structure.** Brand split, intent split, fragmentation, match types, networks, PMax overlap.
3. **Bidding and budget.** Strategy vs conversion volume, targets, limited-by-budget, learning-phase resets.
4. **Queries and negatives.** Wasted spend, missing keywords, over-blocking.
5. **Creative.** Ad variety, assets, test discipline.
6. **Recent changes.** What is too young to judge.

Do not judge a campaign still inside its learning period or within a few days of a significant change. List it as "too early".

## Output format

1. **Trust in numbers:** trusted / doubtful / broken / cannot tell, with the one reason. "Doubtful" means something looks off but is unproven; "broken" means the data itself proves a setup fault (for example duplicate primary conversion actions) even if the size of the error is unknown; "cannot tell" means data is missing.
2. **Findings**, ordered by how sure the data makes you, then by money (a small loss proven by data and easy to reverse comes before a big loss you only suspect). For each: what you see (quote the value), why it matters, what to do, how sure you are (proven by data / likely / thesis).
3. **The ONE next step.** One action, not a list.
4. **Not assessed:** what data was missing and how to get it.

Keep it short enough to read in two minutes: at most about seven findings, and merge small ones. Do not pad with generic advice that is not tied to the data.

**Combining with measurement health.** When measurement is doubtful, use this output format and put the verdict from `phanes-measurement-health` into section 1.

**Sequencing.** Put the measurement fix first. List bidding and structure fixes after it as "next, once numbers are trusted", with the reason, so the user is not told to change targets on numbers you do not trust.

**Changes that are already live.** If a risky change was just made (for example a large budget increase), do not call it a mistake and do not roll it back by default. Say it is too early to judge, advise no further bid, budget or target changes on that campaign until the window passes, and name the date to look again (use "in N days" if you do not know today's date). Structural housekeeping that does not touch bidding, such as adding negative keywords or brand exclusions, may go ahead if it is clearly right; say which category each fix belongs to.

**Brand leakage into Performance Max.** Show it from the search terms data: list the brand queries served by Performance Max with their clicks, cost and conversions, and their share of that campaign's conversions. When you cannot tell whether brand traffic is incremental, say so instead of calling it "working".

**Max clicks and competitor campaigns.** A competitor-term campaign on Max clicks buys clicks, not sales. With no conversions, propose pausing it (a plan for approval). If measurement is doubtful or broken, note that a zero here may not be trustworthy and that a pause is the reversible, low-risk option, never a verdict: or moving it to a conversion-based strategy with a capped budget, as a plan for approval.

**Fixes that change the numbers.** Demoting duplicate primary conversions will lower reported conversions and may restart bidding learning, so existing CPA and ROAS targets must be re-checked afterwards. Say this when you recommend it.

**Zero conversions.** Over-counting cannot turn a real sale into a zero, so a zero next to over-counting elsewhere is more likely real; a zero can still hide a missing tag. Treat a zero as "likely real" when the same conversion path counts conversions in other campaigns; otherwise say "cannot tell".

**Evaluation windows limit judging, not safety.** "Wait at least" means do not judge results sooner. It does not stop you from advising a fix that is clearly right, such as adding negative keywords.

**Next step when a fix depends on data.** If you cannot choose the fix without a report you do not have (for example which duplicate to keep), the one next step is to pull that report, read-only.

**Platform minimums.** If you cannot check a current platform minimum, say "not verified" next to the number instead of presenting it as fact.

## Boundaries

- Do not propose a change that Google does not allow for that campaign type or resource. If unsure, say so instead of promising it.
- When the user wants to apply a fix, switch to the `phanes-safe-account-changes` skill.
- Depth on tactics lives in `phanes-google-ads-playbook`; depth on tracking lives in `phanes-measurement-health`.

## More audit habits (Phanes)

- **Ask four things before reading numbers:** has the account run before and with what goal; what counts as a conversion and how it is counted; the core metrics for the last full month; the same for the last 12 months (to see seasonality and long trends).
- **Before campaigns, check the account basics in this order:** payment method (a failed payment stops everything), auto-tagging, linked accounts (GA4, Merchant Center), policy issues and disapprovals, user access, conversion setup, remarketing lists, then campaign types and strategies, settings, ads and audiences.
- **Never compare conversion rate, cost per conversion or bids between accounts or clients with different conversion definitions.** A "lead" in one account can be a phone click and in another a qualified form. Establish what this account counts first.
- **An audit lists what is set up well, not only what is wrong.** For each issue: the evidence (value or screenshot), the problem in plain words, the possible fix and the conclusion. Knowing what to keep stops the user from "fixing" working parts.
- **Protect brand keywords, not the whole campaign that contains them.** In a pure brand campaign nothing is judged by conversions. In a campaign mixing brand and generic keywords, never pause or exclude a brand keyword for having no conversions, but judge the generic keywords and the campaign's budget and target like any generic campaign.
- **High impression share on brand is a good sign, not a goal.** It is naturally lower when another company shares the name, or when booking portals bid on a hotel's name. Always separate impressions lost to budget (not enough money) from impressions lost to rank (quality or bid problem); they have opposite fixes.
- **Order findings by how sure the data makes you, then by money.** A small loss proven by the data and easy to reverse comes before a big loss you only suspect. Still show everything, but say which ones are proven.

For "what do I fix first" use `phanes-google-ads-lever-order`; for a situation (sale, takeover, junk leads) use `phanes-ad-scenarios`.

---
By Phanes - getphanes.com. This skill reasons over the data you provide. Phanes the product adds continuous monitoring, deterministic rule checks across the whole account and approval-gated execution.
