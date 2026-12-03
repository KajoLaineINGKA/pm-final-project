# GTM Launch Plan, StreamLine (B2C)

| Field | Value |
|---|---|
| Feature | Spotlight Curated Rail |
| Goal | Engagement |
| Launch tier | M, Targeted (pilot). L only after a go decision |
| Status | Revised after pre-sign-off review. Values in [brackets] must be filled in before sign-off |

## Goal & Audience
- **Goal:** Engagement. Spotlight sits inside the app she already pays for, so she doesn't need to hear about StreamLine or be sold a subscription. What fails is the step from browsing to pressing play: only 29% of TV sessions reach playback within 5 minutes. The launch works if more of her evenings end with something watched.
  - **Primary target:** TV visit-to-play for treatment is at least **+4 points above holdout** (statistically significant) by the decision date. 35% (from 29%) is the directional ambition, not the pass bar.
  - **Secondary target:** Month 1 retention is at least **+5 points above holdout**.
  - **Guardrail:** treatment users' total weekly TV watch time is no lower than holdout's.
  - Awareness is out of scope. It would bring in new users who then hit the same browse-to-play problem.
  - Confirm before launch that the 29% baseline uses the same 5-minute, TV-only definition. *Data analyst, [date]*
- **Target audience:** New StreamLine subscribers in their first 30 days who watch mainly on TV and are classified as Wanderers by **[rule: onboarding answer / propensity score ≥ X at sign-up]**. They are randomised **[50/50]** into treatment and holdout at the point of classification.
  - **Out of scope for the pilot:** tenured Wanderers, Power Users and phone-only viewers.
  - If the classification rule needs 7 days of behaviour, the welcome emails move from days 1, 3 and 7 to days 7, 10 and 14.
  - Power Users remain the guardrail for the later rollout (sessions per week around 4.8, measured against a Power User holdout), not for the pilot, because they don't see the rail during it.

## Launch Tier
- **M, Targeted.** Wanderers are 41% of subscribers, but the pilot reaches only new TV Wanderer sign-ups enrolled over 2 weeks: about **[N] users per arm** (new sign-ups in 2 weeks × TV share × Wanderer share × 50%).

**Sample size check:** if Month 1 retention is around 70%, detecting +5 points needs about 1,300 users per arm (80% power, α 0.05). If [N] is lower, either extend enrolment or treat Month 1 retention as a directional read and decide on visit-to-play. *Data analyst, [date]*

**Revenue impact:** [monthly new Wanderer sign-ups] × 5 pts Month 1 retention × [ARPU] × [average subsequent tenure] = **[€X]/year** if the pilot hits target and rolls out. The prototype's 22-point churn gap for Wanderers exposed to Spotlight is a hypothesis, not a forecast. The people who saw the rail were the people who opened the app, so selection bias is likely.

**What silence would risk:** less than for most launches, because the rail appears on her home screen without any announcement. The real risks are around her:
- Low-frequency viewers may not open the app in time to see the rail. Email and push cover this.
- Support can't explain why one person has the rail and another doesn't, or why it disappeared. The Support brief covers this.
- Editors miss a weekly refresh and the rail hides. The named backup editor and alert SLA cover this.

## Channels
**Global frequency cap:** at most 3 marketing touches a week across email and push, because she's tired and easily overwhelmed.

**Holdout design:** equal-touch. The holdout gets the same email and push cadence with generic, non-Spotlight content, such as StreamLine's existing welcome sequence. Treatment vs holdout then isolates the rail and its curation, not the effect of being contacted. *Option if traffic allows:* a 3-cell design (holdout / rail only / rail + messaging), which needs about 50% more sign-ups.

1. **Owned: the rail on the TV home screen (main channel).** It reaches her when she's deciding what to watch, on the device she uses. A one-time label appears the first time she sees it: "New: tonight's picks from our editors. A fresh list every week." The weekly promise goes live only once a backup editor is named.
2. **Owned: welcome emails to treatment-group sign-ups**, sent on days 1, 3 and 7 at [18:00 local time]. Each shows that week's Spotlight picks visually as they appear on the TV, with the call to action "It's on your TV home screen tonight". No deep link to the phone or web app. This uses the editors' existing picks and isn't the A6 Digest email.
   - **Measure:** email open → TV session within 24 hours.
   - **Check first:** are these service or marketing messages, and does sending them need opt-in in [markets]? *CRM manager + Legal, [date]*
3. **Owned: evening push on her phone at 19:30 local time, at most 1 a week** within the global cap. It carries one pick, e.g. "Tonight on your TV: Small Hours, a 94-minute cosy mystery our editors picked." The pick must be on the rail and playable that evening.
   - **Go/no-go for this channel:** measure the share of treatment users with the phone app installed and push enabled. If it's below [X]%, drop push from the pilot. *CRM manager, [date]*
   - A push tap opens the phone app. Those phone sessions are excluded from the TV visit-to-play metric.

**No earned or paid channels during the pilot.** They reach the general public, including the holdout. Editor-led social posts, which fit the "restore brand authority" strategy, are held until after the go decision. Press is not part of this launch. If it's used at rollout, it's a separate awareness goal with its own metric.

## Enablement & Assets
- **Support:** a short brief explaining what Spotlight is and why only some viewers see it ("we're testing a new row with some members"), why the rail can disappear (fewer than 8 playable titles) and how to escalate. Includes ready-made replies and a help-centre article that is unlisted and linked only from Support's replies, so holdout users don't come across it.
- **Editors / content team:** a weekly publishing calendar, 10 picks plus backup titles, a maturity-rating check, and a named response to the "rail hidden" alert: the lead editor acts within [4] hours, with [backup editor] as cover.
- **CRM / marketing:** a messaging brief with the value proposition, tone and words to avoid, plus the treatment and holdout send lists. Both lists are pulled from the analyst's assignment table, which is the single source of truth. The holdout gets only the generic equal-touch sequence.
- **Analytics:** agreed definitions, signed off by [date]:
  - **Session:** a TV app session. Phone and web sessions are excluded.
  - **Playback:** at least [30] seconds of content. Autoplay previews and trailers are excluded.
  - **Impression:** the rail is at least [50]% on screen for at least [1] second.
  - **Spotlight play:** a play started from a Spotlight tile.
  - **Spotlight completion:** at least [90]% of a Spotlight-started title watched within 7 days.
- **Assets to build:**
  - A one-page messaging guide.
  - The prototype as a demo for internal teams.
  - Templates for the email, the push notification and the in-app label. Existing email templates are reused unless the PM decides otherwise.
  - Support FAQs and ready-made replies.

The audience is new subscribers who are still active but rarely open the app, not lapsed users. Email and push bring her to the TV; the rail turns that visit into something watched.

## Ownership, Budget & Timeline
- **Ownership** (every role needs a named person before sign-off):

| Activity | Owner |
|---|---|
| Launch plan, go/pivot/kill decision, authority to pause the pilot | [PM name] |
| Rail build and the three prototype fixes | [One named engineer] |
| Time-on-task test (6–8 people) | [Designer name], with PM |
| Team dogfood week | [PM name] |
| Rail intro label, email and push design | [Designer name] |
| Weekly picks, backup titles, maturity check, "rail hidden" response | [Lead editor name], backup [editor name] |
| Editor coverage after the pilot | [Content lead name], decision by week 4 |
| Welcome emails, push, frequency cap, holdout sequence | [CRM manager name] |
| Support brief, ready-made replies, help-centre article | [Support lead name] |
| Wanderer classification, randomisation, event definitions, weekly readout | [Data analyst name] |
| Pilot market and language | [PM name]: pilot runs in [market / language] only, because copy can't be translated per region yet |

- **Pre-launch blockers.** Each must be answered by its date, or launch moves:
  - [ ] Can the A/B tool split users by segment and sign-up date? *Data analyst, [date]*
  - [ ] Can CRM send to a segment at a set local time with no extra vendor cost? If not, what does it cost and who approves it? *CRM manager, [date]*
  - [ ] Is Spotlight completion within 7 days trackable by launch? If not, the Spotlight play rate ships without completion. *Engineer, [date]*
  - [ ] Designer capacity: email and push templates vs rail work. Default: reuse existing email templates. *PM decides, [date]*
  - [ ] Email consent status (service vs marketing) in [markets]. *CRM manager + Legal, [date]*
  - [ ] Push-reachable share of treatment users ≥ [X]%, or push is dropped. *CRM manager, [date]*
  - [ ] Wanderer classification rule agreed and it works at sign-up. *Data analyst, [date]*

- **Budget and resource gaps:**
  - **Editor time:** about 10 picks, backup titles and short notes every week. This is new, ongoing work. The pilot has a named backup editor; coverage after the pilot is decided by week 4.
  - **Design time:** the one designer is already on the sprint. Reusing existing email templates limits the conflict.
  - **Analytics:** Spotlight completion tracking and segment/sign-up-date splits may need new work (see blockers).
  - **Email and push:** segment sends at a chosen local time may need engineering work and sending-service cost (see blockers).
  - **Not buildable yet:** mood-based entry points (A4 isn't built), copy translated per region, and anything paid. There's no paid budget, and none is needed for an M launch.

- **Timeline:**
  - **Phase 1, beta (weeks −3 to −1):**
    - Fix the three prototype gaps: completion credit, the rule that hides the rail below 8 titles, and where focus goes when the rail disappears.
    - Run the time-on-task test with 6–8 people.
    - The team uses the rail themselves for a week.
    - Brief Support. Editors prepare the first two weekly lists plus backups.
    - Close every pre-launch blocker.
  - **Phase 2, launch (week 0):**
    - Turn on the rail for the treatment group.
    - Welcome emails and evening push start for treatment. The holdout gets the generic equal-touch sequence.
    - Enrolment runs for 2 weeks (days 0–14).
  - **Phase 3, after launch (weeks 1–7):**
    - Weekly readout of visit-to-play, Spotlight play rate, warning signals and the watch-time guardrail. *Data analyst, every [weekday]*
    - Month 1 retention is read only for cohorts that have completed 30 days. The last enrolled cohort completes Month 1 around day 44.
    - **Go/pivot/kill decision at week 7 (day 49)**, so that every enrolled cohort has a complete Month 1.
    - If it's a go: roll out to tenured Wanderers as a second test, with the Power User guardrail live. Tier L follows if that test holds. Editor-led social posts are added then.

## Success Metrics
- **Metrics:**
  - **Primary: TV visit-to-play for treatment:** the share of TV sessions that reach playback within 5 minutes. **Pass: at least +4 points above holdout, statistically significant.** Directional ambition: 29% → 35%.
  - **Secondary: Month 1 retention for new Wanderer sign-ups:** the share still subscribed at day [31]. **Pass: at least +5 points above holdout.**
  - **Diagnostic: Spotlight play rate:** the share of rail impressions that lead to a Spotlight play, and the share of those completed within 7 days. **Provisional floor:** ≥ [X]% of impressions lead to a play (based on existing rails' play rate) and ≥ [Y]% of those plays are completed. The floor can change at week 2 only if the analyst documents why.
  - **Pilot guardrail:** treatment users' total weekly TV watch time is no lower than holdout's by more than 5%, so Spotlight isn't just cannibalising plays they'd have made anyway.
  - **Rollout guardrail:** Power User sessions per week (around 4.8) against a Power User holdout. Pause if the drop vs holdout exceeds 5%.

- **Bad signals to watch for:**

| Signal | Threshold | Checked | Action | Owner |
|---|---|---|---|---|
| Messages opened, TV not | Email open ≥ [X]% but email → TV session within 24h < [Y]% | Weekly from week 1 | Change the call to action to "on your TV tonight". Test a send time 1 hour earlier | CRM manager |
| Rail seen, not played | Spotlight play rate below the floor for 2 weeks running | Week 2 onward | Editors change the mix and add a one-line note per title | Lead editor |
| Played, not finished | 7-day completion < [Z]% | Week 3 | Add titles under 100 minutes and show running time on tiles | Lead editor + designer |
| Novelty decay | Play rate for the week-1 cohort drops more than [30]% from week 1 to week 3 | Week 3 | Flag to PM. The decision uses data from weeks 4–7 only | Data analyst |
| Rail hidden | Hidden on more than [5]% of eligible sessions in any week | Daily alert | Fix the backup process. That week's data is excluded from the readout | Lead editor |
| Cannibalisation | Treatment watch time below holdout by more than 5% | Weekly | Pause the pilot and investigate | PM |

Season is not on this list. The holdout controls for it.

- **Decision rule (week 7):**
  - **Go:** visit-to-play ≥ +4 points vs holdout (significant), Month 1 retention ≥ +5 points, the watch-time guardrail holds, and the rail is hidden on fewer than 5% of sessions.
  - **Pivot:** visit-to-play passes but Month 1 retention is under +2 points. The rail helps her choose but doesn't keep her subscribed, so pair it with mood-based entry points (A4) and search fixes. Also pivot if the Spotlight play rate passes but completion doesn't, which points to a curation problem.
  - **Kill:** visit-to-play is under +2 points vs holdout, or the guardrail is breached.
  - Results between these bands go to the PM's call, with the reasoning written up in the readout.

- **Likely post-launch decision:** Pivot. Spotlight should raise visit-to-play, because it removes the twenty-minute scroll. But it doesn't fix mood browsing (UXR-09) or search (BUG-1080), so Month 1 retention will probably move less than 5 points by week 7. The likely next step is to keep the rail and add A4 mood entry points before a second retention test.
