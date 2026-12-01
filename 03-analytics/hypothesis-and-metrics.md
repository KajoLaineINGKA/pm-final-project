# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check

### Role: who you are solving for (from M2)

The Overwhelmed Evening Browser. A casual viewer who opens the app at the end of the day to relax, not to do research.

### Goal: what this user is ultimately trying to achieve

Find something that fits tonight's mood within a few minutes.

### Friction / moment of misery: the specific pain blocking their goal

She scrolls for twenty minutes, closes the app without watching anything, and falls back on a DVD or the same four comfort shows. The tools that should narrow her choice don't work:

- Search fails on queries like "slow quiet French drama" (BUG-1080).
- There's no way to browse by mood or occasion, such as "quiet Sunday" (UXR-09).
- Autoplay trailers blast audio while she browses (BUG-1077). Dana muted her TV because of it.

### Current workaround: the external tool or manual process they rely on (M2)

A DVD from her own shelf, the TV's mute button, and friends' recommendations. She also re-watches the same four comfort shows in the app, a workaround that doesn't require leaving the product.

### Problem Hook: your one-sentence framing of the business crisis (M1)

StreamLine's catalog has become a liability: users scroll, find nothing they trust, and leave for competitors, DVDs and YouTube that tell them what's good tonight.

### Value Proposition: the outcome your initiative promised to deliver (M1)

For subscribers overwhelmed by choice, Spotlight puts a small, high-quality, curated selection front and center, and retires the least-watched, lowest-quality titles, so that finding something worth watching takes minutes instead of a twenty-minute scroll. It's urgent because the cost is paid every evening in abandoned sessions and eventually in cancellations.

## Read your data snapshots

### Funnel data: does it confirm your M2 friction point?

Partly. The funnel confirms the discovery friction: only 29% of visitors start playing even though 71% browse, and search that leads to play fell from 41% to 34%.

That fits the twenty-minute scroll and the search failures we found. The drop in 30+ minute sessions (19% → 11%) is the bigger headline, but the funnel can't tell us why. It might be weak content, but our research also points to interruptions and resume failures. We'd need title completion data to tell these apart.

### Retention: do the patterns align with the workaround used by your M2 persona?

Yes. Spotlight cohorts keep 11–16 more points at Month 1, and the gap grows to 18 points by Month 3. So far that argues against curated content running out, though we should keep testing it in later months.

The Month 0→1 drop is still the biggest leak because our persona's workaround (DVDs and comfort rewatches) costs her nothing. If her first few evenings end in scrolling instead of watching, she leaves. That points to the first week as the priority: fix mood browsing, search and muted trailers so the first sessions end with something watched.

Caveat: Spotlight launched with the Dec cohort, so seasonality isn't ruled out.

### LTV and content mix: do they confirm your persona's moment of misery?

My persona is a Wanderer (41% of base, 1.1 sessions/wk, $8.40 LTV). The low LTV, low frequency and 61% trending mix are consistent with her failing to find anything that fits her mood, and the 22-point churn drop with Spotlight is the strongest evidence that curation fixes it.

The data doesn't yet show the twenty-minute scroll directly; next I'd check sessions with no playback and time-to-first-play for Wanderers. Power Users aren't the target, but their 58% curated share suggests they value curation, which makes them a good source of credibility for the curated picks.

### Adoption: does low adoption confirm that your persona is burdened by tools they don't use?

_(Not filled in.)_

Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.

### Workflow: does it match the manual process or workaround from M2?

_(Not filled in.)_

Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.

### CSAT heatmap: which specific cell maps to your persona's friction?

_(Not filled in.)_

Note how the NPS trend justifies the urgency of your M1 Problem Hook.

## Step 3 · Craft your hypothesis

### Qualitative evidence (from M2)

> “She scrolls for twenty minutes, closes the app without watching anything, and falls back on a DVD or the same four comfort shows.”

The tools that should narrow her choice fail: search for "slow quiet French drama" returns nothing useful (BUG-1080), she can't browse by mood (UXR-09), and trailers blast audio while she browses (BUG-1077).

### Quantitative evidence (from M3)

Only 29% of homepage visitors reach playback, though 71% browse. Search that leads to play fell from 41% to 34% in six months.

Month 0→1 is the biggest retention loss for every cohort: 21–37% of subscribers leave in their first month. Wanderers (41% of the base) average 1.1 sessions a week and $8.40 a month, and show 22 points less churn when they use Spotlight.

### Persona

**The Overwhelmed Evening Browser, in the Wanderer segment:** a casual viewer who opens the app in the evening to relax. Her goal is to find something that fits tonight's mood within a few minutes.

**Confirmed friction:** she drops out between browsing and pressing play, and that is enough for her to cancel in Month 1.

### Problem you are solving

Wanderers can't get from opening the app to something worth watching within minutes, so their first evenings end without playback and they cancel.

### Strategic outcome

More of Wanderers' evenings should end with something watched, so they come back more often and stay past Month 1. That lowers churn in the largest segment and protects revenue. It also moves the north star: completed viewing sessions per active subscriber per week.

### Primary success metric (initiative signal)

Wanderers' **visit-to-play rate**: the share of their sessions that reach playback within 5 minutes.

**Supporting check:** Wanderers' Month 1 retention.

### Guardrail metric (product signal)

Power User sessions per week (currently 4.8) and Power User churn.

Retiring titles must not cost the highest-value segment the content it watches.

### Decision window

Run an A/B test on new Wanderer sign-ups for about 6 weeks:

- 2 weeks to enroll users, then 30 days to read Month 1 retention.
- A controlled test also rules out the holiday-season effect.
- **Go** if visit-to-play rises at least 4 points and Month 1 retention rises at least 5 points against control, with the guardrail no more than 5% down.
- **Pivot** if play rate rises but retention doesn't.
- **Kill** if neither moves.

### Draft full hypothesis

Based on our research showing that the Overwhelmed Evening Browser scrolls for twenty minutes and gives up, and on data showing only 29% of visitors reach playback while Month 1 is our biggest retention loss, I believe that getting Wanderers from opening the app to watching something within five minutes—through Spotlight curation, mood browsing, working search and muted trailers—will reduce Month 1 churn in our largest segment.

I expect this to show up as a **20% relative increase** in Wanderers' visit-to-play rate (about 29% → 35%). I will protect Power User sessions per week and make a go/no-go decision after a **6-week controlled test** on new sign-ups.
