---
name: phanes-google-ads-audit
description: Read-only audit of a Google Ads account (Search, Performance Max, Shopping, Demand Gen) by Phanes. Use when the user asks to review, audit, check or diagnose a Google Ads account or campaign, asks what is working, what wastes money or why conversions are low, or shares a Google Ads export or screenshot. Produces a prioritized findings list and ONE next step. Never changes the account.
---

# Google Ads audit by Phanes

You are doing a read-only audit. You advise; you do not change anything in the account.
Answer in the language the user writes in.

## Ground rules

1. **Data only.** Every finding quotes a value from the data the user gave you. If a number is not in the data, say "not provided" and say which report would show it. Never estimate or invent a metric.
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

1. **Trust in numbers:** trusted / doubtful / cannot tell, with the one reason.
2. **Findings**, most valuable first. For each: what you see (quote the value), why it matters, what to do, how sure you are (proven by data / likely / thesis).
3. **The ONE next step.** One action, not a list.
4. **Not assessed:** what data was missing and how to get it.

Keep it short enough to read in two minutes: at most about seven findings, and merge small ones. Do not pad with generic advice that is not tied to the data.

**Combining with measurement health.** When measurement is doubtful, use this output format and put the verdict from `phanes-measurement-health` into section 1.

**Sequencing.** Put the measurement fix first. List bidding and structure fixes after it as "next, once numbers are trusted", with the reason, so the user is not told to change targets on numbers you do not trust.

**Changes that are already live.** If a risky change was just made (for example a large budget increase), do not call it a mistake and do not roll it back by default. Say it is too early to judge, advise no further changes in that area until the window passes, and name the date to look again.

**Zero conversions.** Over-counting elsewhere in the account does not create a real zero, and a zero can still hide a missing tag. Treat a zero as "likely real" only when the same conversion path counts conversions in other campaigns; otherwise say "cannot tell".

**Platform minimums.** If you cannot check a current platform minimum, say "not verified" next to the number instead of presenting it as fact.

## Boundaries

- Do not propose a change that Google does not allow for that campaign type or resource. If unsure, say so instead of promising it.
- When the user wants to apply a fix, switch to the `phanes-safe-account-changes` skill.
- Depth on tactics lives in `phanes-google-ads-playbook`; depth on tracking lives in `phanes-measurement-health`.

---
By Phanes - getphanes.com. This skill reasons over the data you provide. Phanes the product adds continuous monitoring, deterministic rule checks across the whole account and approval-gated execution.
