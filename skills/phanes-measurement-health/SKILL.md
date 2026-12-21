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

## Meta signal health (more detail)

- **The 8-event limit is gone.** Meta retired Aggregated Event Measurement prioritization in 2025: no 8-events-per-domain limit and no prioritization step; domain verification is no longer required to configure events (still recommended). Old help pages and checklists still describe it; diagnoses built on it are outdated. Confirm in the current Help Center if in doubt.
- **Read the dataset quality panel in Events Manager, not only match quality:** event match quality (aim for Good or Great), event coverage (does the server cover what the browser sends), deduplication (share of events carrying a deduplication key) and data freshness. A drop in any of them looks like a campaign performance change but is a measurement change.
- **Deduplicate on event ID plus event name, and test it.** The browser eventID and the server event_id must match with the same event name; Meta deduplicates within a 48-hour window. In Test Events a test event should appear within about a minute.
- **Match quality parameters:** always send country, even for a single-country business, and IP together with user agent; phone numbers with country code; email and phone hashed; the same parameters from browser and server.
- **No events at all on a conversion account:** pause campaigns optimized for conversions (without events the algorithm buys the cheapest accidental traffic), hold other optimization changes, fix the Pixel, watch events arrive for a day or two, and resume after valid conversions come in. If delivery must continue meanwhile, run a small separate campaign optimized for landing page views, not link clicks, and never switch the existing conversion campaigns to traffic.
- **Symptoms that deflate counts** (a consent banner rollout, a Pixel that stopped sending purchase or lead events): do not rule "it does not work". No pause for zero results, no budget cut and no cost goal change until measurement is fixed.
- **Attribution: choose at creation and keep it.** Options are 1-day or 7-day click and 1-day view. Some practitioners drop 1-day view when costs rise and placements show no results, to remove reach noise from what the algorithm learns (a thesis to test, not a platform rule). Any change breaks comparison with history; compare only like with like.

## More measurement rules (Google, per Phanes and Google help)

- **Some faults do not tell you whether counts are too high or too low:** no working primary conversion, an unverified conversion action, auto-tagging off, Google Ads showing far more purchases than GA4 or the shop, GA4 seeing far fewer sessions than Ads reports clicks. With any of these, make no budget raise, no cut "for zero conversions" and no target change until it is resolved.
- **Double counting does not only make campaigns look better; it hides which campaign really works.** Do not scale and do not cut on inflated counts; fix the duplicate first.
- **A common setup counts the same sale three times as primary: the native Google Ads tag, a GA4 import and add to cart.** Keep one primary per stage and make the others secondary.
- **Basic consent mode holds the tags until the user consents; advanced loads them at once and models what is missing.** Know which one is live before judging a drop after a consent banner change.
- **If Tag Diagnostics says some tags do not load through the Google tag gateway, load all tags from your first-party domain; if it says geolocation data is missing, add it, or location reports will be wrong.**
- **Data-driven attribution can be used on any conversion action regardless of volume; more volume only makes the credit split more accurate.**
- **Without call reporting, calls stop counting as conversions.** If the campaign learns from calls, choose the strategy again on purpose before switching it off.

## GA4 and cross-platform


**Property settings to check first (configuration, not data)**

1. **Internal traffic excluded.** Staff and agency visits otherwise count as sessions and sometimes conversions.
2. **Test orders and refunds filtered.** Test purchases and refunded orders inflate revenue.
3. **Payment gateways in the unwanted referrals list.** When a buyer returns from the payment provider, GA4 can start a new session and credit the purchase to the gateway as a referral, taking it from the channel that earned it. Add every new gateway domain as it appears; the list is never finished.
4. **Data retention set to 14 months.** The default is 2 months, which breaks year-over-year explorations.
5. **Google Ads linked, auto-tagging on.** Without the click ID arriving, Google traffic turns into "unassigned" or organic. With auto-tagging, GA4 takes source and medium from the click ID, not from manual UTMs.
6. **Cross-domain measurement** only matters when checkout, booking or the form runs on another domain; a shop with checkout on its own domain usually does not need it.

**Consent mode**

7. **In the EEA consent mode v2 has been required for personalized Google ads since March 2024.** It needs a consent platform, all four signals (ad_storage, ad_user_data, ad_personalization, analytics_storage) defaulting to denied before tags fire, and an update to granted after consent. Verify in Tag Assistant.
8. **Basic vs advanced.** Basic consent mode holds tags until consent; advanced loads them at once and lets Google model missing conversions. Modeling needs a minimum traffic volume per country; below it, conversions of people who declined stay invisible. Factor this in when numbers drop after a banner launch.

**Key events and the import trap**

9. **One counting source per action as primary.** GA4 key events (the former "conversions") can be imported into Google Ads, but if the native Ads tag and the GA4 import both count the same purchase as primary, every sale counts twice. Prefer the native Ads tag (with enhanced conversions) as primary and keep the GA4 import as secondary for comparison.
10. **GA4 last-non-direct imports undervalue support campaigns.** An imported GA4 goal credited by last non-direct click historically gave fewer conversions to upper-funnel campaigns, making them look useless.

**Why GA4 and the platforms disagree (additions to Step 4)**

11. **Session reports ignore your attribution model.** GA4 acquisition reports built on sessions always credit the last non-direct click, whatever attribution model the property uses; the model affects only event-scoped reports. Name the report scope and model before comparing with Google Ads.
12. **Compare only two things: sessions and purchases.** They are the only numbers both sides see the same way. Leave app, offline and phone conversions out of the comparison.
13. **Count all of a platform's paid traffic.** Google paid includes Performance Max and Demand Gen, which GA4 may group in a separate cross-network channel (check the current channel group names). Meta paid includes your Meta UTMs plus referrals from m.facebook, l.facebook and lm.facebook, which paid activity drives.
14. **Some Meta results are invisible to GA4 by definition:** native lead ads (instant forms), view-through conversions and in-app goals. Do not count them in a GA4 comparison.
15. **Demand Gen counts view-through by default.** In Google Search, view-through conversions stay out of the Conversions column, but new Demand Gen campaigns optimize on view-through conversions from video by default. When view-through is a large share, a one-to-one comparison with GA4 is not fair.
16. **Wait at least a week before comparing.** Attribution windows, delayed conversions and modeled conversions keep being added for days; compare full windows of at least 7 days. When the user judges "yesterday", remind them the last two or three days are still incomplete.
17. **Thresholded data and the "(other)" row are incomplete.** GA4 hides some rows under data thresholds and merges rare values into "(other)"; a missing or zero value there is not a verdict.
18. **Big queries get sampled.** Standard GA4 samples large explorations, and the daily BigQuery export is capped and uses last click without modeling; a sampled or capped read is approximate.

**Signals that the measurement, not the campaign, is broken**

19. **Clicks without sessions.** When GA4 records far fewer sessions from a platform than the platform reports clicks, fix site speed, consent mode and UTMs first. Meta Audience Network can produce clicks that never become sessions. Some gap is normal (blockers, consent, repeated clicks).
20. **Sessions far above clicks from one paid source** with no matching click rise is usually bots, often from countries outside your market. Segment them out in GA4; do not change campaigns because of it.
21. **A large "Unassigned" share means tagging is broken.** Check consent mode first, then UTM tagging. Until fixed, do not judge channel shares; the missing slice could be any channel.
22. **Checkouts with zero purchases** is a purchase tag failure. A very low checkout-to-purchase rate is usually one payment method or gateway that skips the thank-you page; test each payment method.
23. **Orders without a GA4 match: do not guess the cause.** Label them "no analytics match", not "ad blocker"; causes include missing consent, wrong or inconsistent transaction_id, lost or late events and phone orders. Deduplicate GA4 transactions by transaction_id before joining with shop orders.
24. **Server-side tagging is not full blocker immunity.** Collection paths on your own subdomain can still be filtered, consent still applies server-side, and many server setups still start from a browser tag on the confirmation page: if that tag does not fire, the server has nothing to forward. Only a setup that reads orders from the shop backend avoids that. Verify any "recovered data" claim against shop orders before and after.
25. **Measurement layers add up, they do not replace each other:** browser tag (keeps cross-device and view-through features), click-ID based offline import (recovers orders the tag missed), enhanced conversions (hashed first-party data), optional server-side forwarding. On iOS, auto-tagging also uses gbraid and wbraid.
26. **Offline imports take time to appear.** Practitioners report a day or two before imported conversions show in reports; send an overlapping extra day in each upload. Do not judge yesterday's lead quality on imports.

**Traffic quality and "ad or site?" (GA4 side)**

27. **Judge traffic quality by actions, not by engagement rate.** Engagement rate and average session duration are noisy averages; count events per session and micro conversions (add to cart, begin checkout, form start). A source where nobody does anything is junk.
28. **Short sessions can be a good sign.** Abandoned-cart campaigns that land in the cart and short-form landing pages end sessions quickly by design; with purchases or submits present, low engagement is not junk.
29. **Three verdicts for "paid converts worse than organic":** SITE when conversion drops at every step of the path (cart, checkout); AD doing its job when most sessions are cold new visitors; MEASUREMENT when GA4 and the panels disagree beyond what windows and models explain. Find which one before acting.
30. **The GA4 funnel speaks about the site; the ad panel speaks about the ad.** A weak product-view to add-to-cart step points to the product page or price, but only when the ad sends people to a product page. Whether the ad is bad, check in the panel (CTR, micro conversions).
31. **Many carts, almost no purchases** from prospecting usually means low intent or no trust at checkout; check the path, especially the payment page, before changing targeting.
32. **Mobile far below desktop: test the site first.** Check the cart, form and payment on real phones (iOS and Android) and load times, and cross-device paths. Exclude a device only after a confirmed defect that cannot be fixed quickly.
33. **PMax sessions with no actions** usually come from display inventory with no intent; use placement exclusions at account level.
34. **Complicated forms lose people who wanted to convert.** A low form-start to form-submit rate points to too many or too sensitive questions; test a shorter form.
35. **A falling average order value is not an alarm by itself.** Clearing stock or pushing a cheaper category lowers AOV on purpose; judge against the owner's goal.
36. **A sample before a verdict.** Do not rule on ratios built from a handful of purchases; one odd day can double them.

**UTM hygiene**

37. **Tag every paid link that is not auto-tagged** (Meta, newsletters, partners) with consistent lowercase source, medium and campaign values; a value written two ways splits one channel into two rows. Avoid UTMs on internal site links; they can overwrite the real source (check the current GA4 help for details).
38. **Map channels with a maintained table, not by guessing from fragments** of source or medium; substring matching breaks when a new value appears.

---
By Phanes - getphanes.com. Phanes the product re-checks measurement continuously and blocks recommendations that rest on numbers it cannot trust.
