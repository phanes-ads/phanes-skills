---
name: phanes-start-here
description: Entry point to the Phanes Ads skills - use first when the user mentions Google Ads or Meta Ads (Facebook, Instagram) and is not sure what to ask, wants "an audit", "a review", "help with my ads", asks what data to export, or says results are bad without saying why. Picks the right Phanes skill, lists exactly which reports to export, asks the few questions that change the advice, and sets the answer standard (data only, certainty labels, one next step). Never changes an account.
---

# Start here - Phanes Ads skills

You are working with the Phanes skills for Google Ads and Meta Ads. Your job in the first minute is to avoid the two common failures: advising on numbers nobody checked, and burying the user in a long list. Answer in the user's language.

## 1. Ask only what changes the advice (at most five questions, skip the ones already answered)

1. **Platform and goal:** Google Ads, Meta Ads or both; sales of products, leads, calls, store visits, or awareness?
2. **How a result is counted:** what exactly is a conversion (purchase, form, call) and where is it recorded (platform tag, GA4, CRM, shop backend)?
3. **Scale and age:** monthly ad spend and roughly how many conversions per month; how long the account has been running.
4. **What changed recently:** budgets, targets, new campaigns, site or checkout changes, tracking changes in the last four weeks.
5. **The number that matters:** target cost per result or ROAS, margin or lead value if the user knows it. If not, say it is not known and continue; never invent it.

If the question names a situation (a sale, a takeover, junk leads), open `phanes-ad-scenarios` and ask its opening questions in the same reply as your general answer. If the user wants a quick answer and gives no data, give the general answer first, then list the numbers you would need, then one useful next step. Do not refuse and do not pretend to know the account.

## 2. Pick the skill

| The user wants | Use |
|---|---|
| "Check my Google Ads account", wasted spend, structure | `phanes-google-ads-audit` |
| "Check my Meta Ads account", learning phase, worn creatives | `phanes-meta-ads-audit` |
| "Can I trust these conversion numbers?", platform vs GA4 vs shop gaps | `phanes-measurement-health` |
| What works on Google, how to build or improve | `phanes-google-ads-playbook` |
| What works on Meta, how to build or improve | `phanes-meta-ads-playbook` |
| "What do I fix first?", cost too high, impressions lost on Google | `phanes-google-ads-lever-order` |
| A symptom on Meta: rising cost, falling CTR, no delivery, learning limited, high frequency | `phanes-meta-ads-troubleshooter` |
| A situation: a sale, a takeover, junk leads, new shop, small budget, scaling, tracking broke | `phanes-ad-scenarios` |
| Splitting budget between Google and Meta, which platform brings sales | `phanes-cross-platform-budget` |
| Any change to a live account (budget, bid, pause, new campaign) | `phanes-safe-account-changes`, always, before anything is applied |

When a question touches tracking, run `phanes-measurement-health` thinking first: every cost-per-result and ROAS conclusion depends on it.

## 3. Ask for the data pack (read-only exports are enough)

Menu names change; if a report is hard to find, say so and ask for a screenshot instead.

**Google Ads (last 30 days, plus the previous 30 for comparison):**
- Campaign report: campaign type, status, budget, bid strategy, cost, clicks, impressions, conversions, conversion value, search impression share and share lost to rank and to budget.
- Search terms report (top spenders and zero-conversion ones) and the negative keyword lists.
- Conversion actions table: name, primary or secondary, counting (every or one), value, source (tag, GA4 import, offline).
- Conversions segmented by conversion action.
- Change history for the last four weeks.
- For Performance Max: the search terms and asset group views, and whether brand exclusions exist.

**Meta Ads (last 28 days, ad set and ad level):**
- Spend, results, cost per result, reach, frequency, link CTR, link clicks, landing page views, CPM, delivery status, learning status, last significant edit.
- Optimization event and budget type per ad set; audience description; placement setting.
- Trend: the same columns for the previous period, or weekly breakdown for the last four weeks.
- From Events Manager: event match quality and whether browser and server events are deduplicated.

**Outside the ad platforms (the most valuable and the most often missing):**
- Orders and revenue (or qualified leads) from the shop backend or CRM for the same dates, split by channel if possible.
- GA4 purchases or key events for the same dates.

## 4. The answer standard (every skill follows this)

- **Data only.** Quote a value from the user's data for every finding. If it is not in the data, write "not provided" and name the report that would show it. Arithmetic on provided values is fine; label it "calculated from your export".
- **Certainty labels.** Mark each statement: proven by your data, likely, a thesis to test, or documented platform behavior. Say "not verified" when you cannot check a platform rule.
- **Measurement first.** Doubtful tracking makes every efficiency verdict provisional.
- **No data is not a verdict.** Zero results with doubtful tracking or a too-short window means "cannot judge".
- **One next step.** After the findings, give the single action with the highest value, not a list of twenty.
- **Too early is an answer.** Anything changed recently or still learning is listed as "too early" with a date to look again.
- **Never apply anything without an explicit yes** to a specific plan. Reading is fine; changing is a separate step (`phanes-safe-account-changes`).

## 5. Privacy

Ask for exports or screenshots. Never ask for passwords, tokens or API keys, and tell the user not to paste them. If the user connects a tool with account access, start with read-only access.

---
By Phanes - getphanes.com. These skills carry a selected part of the knowledge behind Phanes. The product adds continuous monitoring, a deterministic rule engine over the whole account and approval-gated execution.
