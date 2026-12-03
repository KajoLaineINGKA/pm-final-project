# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

_A high-level validation strategy to test your hypothesis before full-scale development._

Test the Spotlight Curated Rail (A1) alone, on the TV home screen, with new Wanderer sign-ups. Mood browsing, search and trailers are the same in both arms, so any difference comes from the rail.

Why test first: only 29% of visits reach playback and 21–37% of new subscribers leave in Month 1. The 22-point churn gap for Wanderers who saw Spotlight is likely selection bias. A controlled test shows whether the rail causes the change.

- **Sample:** about 1,300 users per arm to detect +5 points of Month 1 retention. Enrolment is extended if fewer sign up.
- **Value:** +5 points = 50 more subscribers past Month 1 per 1,000 new Wanderer sign-ups.
- **Timeline:** 14 days of enrolment, decision on day 49.
- **Prediction:** Pivot. The rail should lift play, but Month 1 retention probably rises by less than 5 points until mood browsing ships.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | A weekly rail of editor picks on the TV home screen gets new Wanderers from opening the app to pressing play faster: at least +4 points in visit-to-play and +5 points in Month 1 retention against holdout. |
| Experiment design (A/B, etc.) | A/B test, 50/50 at the user level. The holdout gets the same number of emails and push messages, with generic content. |
| Primary metric | TV visit-to-play: the share of TV sessions that reach playback within 5 minutes. Secondary: Month 1 retention. |
| Guardrail metric | Weekly TV watch time no more than 5% below holdout. At rollout: Power User sessions per week. |
| Decision rule (ship / kill / pivot) | **Ship:** play +4 points (significant) and retention +5 points. **Pivot:** play passes but retention is under +2 points, so add mood entry points (A4) and retest. **Kill:** play under +2 points or the guardrail is breached. |

## Findings & decision _(after running it)_

Not run yet. On day 49, record N per arm, play and retention against holdout, the guardrail result, and the decision compared with the Pivot prediction.
