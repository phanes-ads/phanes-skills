---
name: phanes-measurement-health
description: Checks whether Google Ads and Meta Ads conversion tracking can be trusted, by Phanes. Use when conversion numbers look wrong or inconsistent, when Ads and GA4 disagree, when Pixel or Conversions API setup is in question, when someone asks "are my conversions real", or before making any budget decision on cost per conversion or ROAS. Read-only.
---

# Measurement health by Phanes

Most ad accounts are optimized on numbers that are partly wrong. Every other recommendation depends on this check, so run it first.
Read-only. Answer in the user's language. Use only data the user provides; never invent a number.

## The rule behind everything

**A number is only a verdict when its inputs are complete.** Zero conversions can mean "no demand" or "tag broken". An empty report can mean "nothing happened" or "report cut off". Until you know the input is complete, the honest answer is "cannot judge yet" and what to check.

## Step 1: Does the funnel make sense? (works for both platforms)

Healthy tracking sends signals whose volumes are logical: more views than add-to-carts, more add-to-carts than checkouts, more checkouts than purchases. Violations point to double counting, a wrongly wired event, or a missing one.
Compare the platform against the site analytics for the same period: sessions, product views, add to cart, checkout, purchase.

## Step 2: Google Ads checks

- Tags fire once, on the right step (confirmation, not a mid-funnel page). Verify with Tag Assistant, within 1-2 days of launch.
- Enhanced conversions and consent mode present.
- One primary action per business stage. Several primaries for the same sale or lead inflate counts.
- Conversion value is real (dynamic from the store or GA4); without it ROAS is meaningless.
- Leads: best is CRM outcomes sent back (offline import or enhanced conversions for leads). Without CRM, assign values by lead quality. A conversion chosen for optimization should happen soon after the click.
- Protect leads from junk: reCAPTCHA, double opt-in or server-side validation.
- Attribution default data-driven; window at least as long as the typical lag.

## Step 3: Meta Ads checks

- Pixel and Conversions API both send the same events and are **deduplicated** (matching event name and event ID on both sides). Without dedup, purchases are counted twice.
- Event match quality: aim for Good or Great. The strongest signals are email and phone (hashed), country, and IP together with user agent, sent from both browser and server.
- Standard events present and named correctly; custom events only where no standard one fits.
- Purchase campaigns count purchases as results; do not count leads there.
- Attribution default is 7-day click plus 1-day view. The 28-day click and 7-day view windows are no longer offered in the ad set setting. Some conversions of users who declined tracking are modeled, so Meta shows more than GA4.
- Lead campaigns: the strongest setup teaches Meta from CRM stages rather than from the form submit.

## Step 4: Explain the gap before blaming tracking

**Meta vs GA4:** Meta counts view-through and modeled conversions, GA4 does not count view-through; Meta credits the click or impression day, GA the conversion day; Conversions API recovers events that browsers block.
**Google Ads vs GA4:** click date vs event date; counting method (every event vs one per click); different conversion windows; different attribution models; tagging and consent coverage.
Align what can be aligned (same window, same counting) and compare again. Only an unexplained residual gap is a tracking problem.

**How big is a normal gap?** There is no universal range. Do not call a percentage normal or abnormal. Align windows, counting and dates first, then compare again; only what remains unexplained is suspect. A strong cross-check is the shop backend: orders and revenue from the store, split by channel through UTM tags or the order-source field, compared with what each platform claims. The shop is the closest thing to ground truth for real sales, and the platforms are estimates around it.

**Which duplicate stays primary?** Keep the conversion action whose count and values match the shop's orders most closely over the same dates, and make the rest secondary. If you cannot tell, ask for conversions segmented by conversion action plus the shop totals.

## Step 5: What the problem does to decisions

| Symptom | Effect on counts | What you must not conclude |
|---|---|---|
| Missing or blocked events, no consent mode | Counts too low | "This campaign does not work" or "cost per conversion is too high" |
| Double counting, duplicate primaries, page-load conversion | Counts too high | "This campaign is efficient" or "scale it" |
| Value without real purchases | Value too high | "ROAS is on target" |

## Step 6: After a fix

Wait two to three days before trusting the new numbers and before making budget decisions. The data needs time to reflect the corrected setup.

## Output

1. **Verdict:** trusted / doubtful / broken / cannot tell.
2. **Evidence:** the specific numbers or setting that led to it.
3. **The fix, in order,** cheapest first.
4. **What not to decide until it is fixed.**
5. For each claim, say whether it is proven by the data, likely, or a thesis to test.

When the user wants to apply a fix, use `phanes-safe-account-changes`.

---
By Phanes - getphanes.com. Phanes the product re-checks measurement continuously and blocks recommendations that rest on numbers it cannot trust.
