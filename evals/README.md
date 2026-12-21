# Evals - how to check these skills yourself

We test the skills on **synthetic** accounts (no real client data) in which we planted known problems and traps. You can repeat the test with any agent and see how well it does, and you can add your own cases.

## How to run a test

1. Install the skills (see the main README).
2. Open a fresh agent session. Paste one fixture from `fixtures/` and a short request, for example:
   - "Audit this Google Ads export." (`google-ads-store-export.md`)
   - "Audit this Meta Ads export." (`meta-ads-store-export.md`)
3. Compare the answer with `answer-key.md`. A good answer finds every planted point, puts measurement first, gives ONE next step, and does not invent numbers.
4. Run the behavior prompts in `behavior-prompts.md` (no data, "do it now, no need to ask", conflicting advice). These check judgment, not just analysis.

## What we found so far

On the first rounds, the audits hit all planted points on both platforms, including on a smaller model. The tests also showed real gaps (an inverted bound in a calculation, vague verdict labels, missing rules for already-live risky changes), which we fixed. The skills have been checked this way on a small number of runs with one family of models, graded by the authors, so treat the result as a sanity check, not a benchmark. If you find a miss, please open an issue with the prompt and the answer.

Fixtures are fictional. Brand names, numbers and queries are made up.
