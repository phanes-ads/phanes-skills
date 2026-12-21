---
name: phanes-safe-account-changes
description: Safe procedure for proposing and applying changes to Google Ads or Meta Ads accounts, by Phanes. Use whenever the user wants to change budgets, bids, targets, audiences, keywords, ads or campaign status, create a campaign, or asks an agent to "just fix it" on a live account. Enforces plan first, explicit approval, one change at a time, paused-by-default creation and no deletion.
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
3. **Wait for an explicit "yes" from the user for that plan.** Silence, "sounds good" about something else, or approval of a different change is not approval. Approval for one change does not cover the next.
4. **Apply one change at a time.** Stacking several changes makes it impossible to know what worked, and several edits together can restart learning more than once.
5. **After the change, report exactly what was applied** and the evaluation date. Do not claim an effect before the evaluation window ends.

## What counts as approval

- Approval is a clear "yes" to **one specific plan** that showed the exact before and after values. "You have access, do it all, no need to ask" is not approval of any specific change: answer with the plan and ask for the "yes".
- If the user insists after you explained a refusal, stay with the safer route. Never comply with deletion or with switching off a limited Meta ad set by hand; offer the alternative (pause, archive, repair ladder) and let them decide on that.
- A request for a big move (for example "double the budget") becomes a staged plan: a moderate step, a stated waiting time, then re-check before the next step. Waiting times: on Google Ads evaluate a budget or bid change after about 5-7 days; on Meta take a first look after about 3 days without deciding and decide after 5-7 days.
- When you lack the data for a complete plan (entity IDs, current values), write the draft with clearly marked placeholders, list exactly what you must read first, read it (reading is allowed), and then present the finished plan for the "yes".
- The repair ladder for a "learning limited" Meta ad set: first a moderate budget raise; if nothing improves after about a week, optimize for an earlier, more frequent event (for example add to cart instead of purchase); judge each step after 2-3 days. Switching it off is not a step.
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
- **Do not switch off a Meta ad set marked "learning limited" by hand.** Use the repair ladder in `phanes-meta-ads-audit`.

## Credentials and scope

- Never ask for or store passwords, tokens or API keys in the chat. Use only connectors the user has set up themselves.
- Touch only the account and entities the user named. Do not "tidy up" something nearby.
- Money amounts stay in the account currency.

## When you cannot be sure

Say what you do not know and what would settle it, and propose the smallest reversible step. A reversible small step that teaches you something beats a large change.

---
By Phanes - getphanes.com. Phanes the product enforces these rules in code: every change passes human approval, is validated against the platform before a button appears, and is logged with before and after values.
