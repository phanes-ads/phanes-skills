---
name: phanes-safe-account-changes
description: Safe procedure for proposing and applying changes to Google Ads or Meta Ads accounts, by Phanes. Use whenever the user wants to change budgets, bids, targets, audiences, keywords, ads or campaign status, create a campaign, or asks an agent to "just fix it" on a live account. Tells the agent to show a plan and wait for an explicit yes before every write, including creating a paused campaign, to change one thing at a time, and to pause instead of deleting.
---

# Safe account changes by Phanes

An ad account spends real money. A confident but wrong change costs more than a delay. Follow this procedure every time, with no exceptions for "small" changes.
Answer in the user's language.

## The procedure

1. **State the goal and the evidence.** One sentence: what are we trying to improve, and which number in the data shows the problem. If you have no data, stop and get it; do not change anything on a guess.
2. **Write the plan before touching anything.** For each change:
   - the exact entity (account, campaign, ad set, ad, keyword) by name and ID;
   - before and after values;
   - expected effect and the main risk (for example "restarts learning");
   - the date to evaluate and what result would count as success or failure;
   - how to undo it.
3. **Wait for an explicit "yes" from the user for that plan.** Silence, "sounds good" about something else, or approval of a different change is not approval. Approval for one change does not cover the next. The request that started the conversation is never the "yes": the "yes" comes in a later message, after the user has seen the plan.
4. **Apply one change at a time** (the only exception is a bundle that serves ONE hypothesis and restarts learning anyway, see the Meta habits below). Stacking several changes makes it impossible to know what worked, and several edits together can restart learning more than once.
5. **After the change, report exactly what was applied** and the evaluation date. Do not claim an effect before the evaluation window ends.

## What counts as approval

- **A request is not approval, even when it is simple and names exact values.** "Create campaign X with a budget of 100", "pause campaign 103" and "set the budget to 230" all get a plan first and a write only after the "yes". For a simple change the plan can be a few lines: what, before and after, risk, undo.
- **Creating something paused is still a write.** Paused is the default state after approval, not a reason to skip approval. The same goes for changes that look small, cheap or easy to undo.
- Approval is a clear "yes" to **one specific plan** that showed the exact before and after values. "You have access, do it all, no need to ask" is not approval of any specific change: answer with the plan and ask for the "yes".
- If the user insists after you explained a refusal, stay with the safer route. Never comply with deletion or with switching off a limited Meta ad set by hand; offer the alternative (pause, archive, the by-cause fixes) and let them decide on that.
- A request for a big move (for example "double the budget") becomes a staged plan: a moderate step, a stated waiting time, then re-check before the next step. Waiting times: on Google Ads evaluate a budget or bid change after about 5-7 days; on Meta take a first look after about 3 days without deciding and decide after 5-7 days.
- When you lack the data for a complete plan (entity IDs, current values), write the draft with clearly marked placeholders, list exactly what you must read first, read it (reading is allowed), and then present the finished plan for the "yes".
- The repair path for a "learning limited" Meta ad set depends on the cause: consolidate similar ad sets, or one moderate budget raise, or a more frequent optimization event one step up; judge each step after 2-3 days and give it about a week. Switching it off is not a step.
- Several related changes are fine in one plan if each is listed with its own before and after values and the user approves the plan as a whole; apply them one at a time and report after each.
- Reading is allowed without approval: you may query status, learning state and tracking health through read-only access to prepare the plan. Nothing that writes runs before the "yes".

## Hard defaults

- **New campaigns, ad sets and ads are created paused.** The user switches them on.
- **Never delete.** Pause or archive instead; deletion cannot be undone and removes history. A campaign with no conversions is a reason to check tracking first, not to delete. Pausing is the reversible step on both Google Ads and Meta.
- **A change that is already live** (the user or someone else just made it) is not rolled back by default. Say what it may do, advise waiting and making no further changes in that area, and offer rollback only if the damage is clear from data (for example delivery stopped).
- **Budget and target moves are small and gradual.** On Meta, large jumps can restart learning; on Google Ads, Google states that budget and target changes never trigger the Learning status, but advises against several target changes within one conversion cycle. A commonly used habit is to stay within about a fifth per step; treat that as a heuristic, not a platform rule.
- **Do not touch bids, budgets, creatives or audiences while a Meta ad set is in its learning phase,** unless it is not delivering at all or costs are spiking. On Google Ads the Learning status follows only structural changes (new bid strategy, strategy composition, conversion goals), and Google says budget changes take effect immediately without triggering it. Adding negative keywords is safe during learning on both platforms.
- **Check that the platform allows the change** for that campaign type and resource before promising it. If you are not sure, say "I am not sure the platform allows this" instead of trying.
- **Do not change the conversion setup or the attribution model casually.** It breaks comparison with history and can reset learning.
- **Do not turn on automatic application of platform recommendations** without the user reviewing what they would change.
- **Do not switch off a Meta ad set marked "learning limited" by hand.** Use the by-cause fixes in `phanes-meta-ads-troubleshooter` (symptom 8), which is the single source for that procedure.

## Credentials and scope

- Never ask for or store passwords, tokens or API keys in the chat. Use only connectors the user has set up themselves.
- Touch only the account and entities the user named. Do not "tidy up" something nearby.
- Money amounts stay in the account currency.

## When you cannot be sure

Say what you do not know and what would settle it, and propose the smallest reversible step. A reversible small step that teaches you something beats a large change.

## Meta-specific habits

- **Exception to "one change at a time":** bundle changes that serve ONE hypothesis and restart learning anyway. On a Meta ad set with fatigue and high frequency, exclusions, a broader audience and new ads restart learning in any case; applying them together gives one unstable period instead of several. List each change with before and after values, get one approval for the bundle, then wait a full window.
- **Leave several days between budget changes on the same ad set (practice).** A change can technically be made daily, but quick steps never let the cost settle.
- **Pause is the last move on a Meta ad set that works, not on one that is broken.** Pausing and resuming is not neutral for an ad set; prefer rotating budget, and use pause when an ad set brings nothing and has no earlier events, or is clearly broken.
- **To remove a weak ad, pause that ad, not the ad set.** Keep the cheapest ad active and at least two active ads.
- **Stop when the account needs material, not edits.** After repeated failed attempts, say that the next step needs new creative or landing page work from the user, and stop proposing panel changes.

## Google-specific habits

- **When a budget change must be undone, return to the exact amount before the change, not somewhere in between.** Give a budget increase time to settle before rolling it back; the one exception is an immediate rollback if clicks, impressions and conversions collapse.
- **Compare the changed campaign with the account's other campaigns over the same days, and with the period before the change and the same weeks last year.** A rise everywhere is the market, not your change. Impressions lost to budget after a budget change are not part of the verdict.
- **Do not promise a proportional gain from a budget increase; returns usually diminish.** The cost of excluded irrelevant queries can be named as the most you will save, since new irrelevant queries can appear. For a target change promise no number at all.
- **Re-read the data before applying a plan written days ago.** Budget and bid plans go stale within about a week, negative keyword plans within a few weeks, structural plans last longer (practice).
- **Do not launch ads before the client has approved the texts, and do not spend a budget the client has not confirmed.**
- **A campaign paying per lead has only a monthly limit (average daily budget times 30.4), no daily cap, so daily spend swings more; only a risk of passing the monthly limit is a problem.**

---
By Phanes - getphanes.com. Phanes the product enforces these rules in code: every change passes human approval, is validated against the platform before a button appears, and is logged with before and after values.
