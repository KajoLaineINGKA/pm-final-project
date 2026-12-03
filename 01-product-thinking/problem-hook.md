# Problem Hook & Value Proposition (Module 1), v3

*Refocused on the Spotlight track: a curated way through the catalog, not a smaller catalog. Updated with the funnel and retention data from Module 3. Earlier evidence: 11 interviews, 1 focus group, 10 bug reports.*

## Responses

- **Chosen path, which scenario are you committing to? (StreamLine or RouteLogic, or your own):**

StreamLine, Spotlight initiative.

- **Strategic crisis, based on the brief, if the company does nothing for 12 months, what happens to its market position?:**

StreamLine has plenty of content, but it gives viewers no trusted way to choose from it, and that already shows in the funnel. 71% of homepage visitors browse, but only 29% start playing. Over six months, the share of searches that lead to playback fell from 41% to 34%, and the share of 30+ minute sessions fell from 19% to 11%. Every cohort loses its biggest share in Month 0→1: 21–37% of new subscribers leave in their first month.

Wanderers make up 41% of the base and have the lowest engagement (1.1 sessions a week, $8.40 LTV). They're the ones drifting away. If nothing changes for 12 months, StreamLine keeps paying to acquire subscribers who never form a viewing habit. Meanwhile, competitors that tell viewers what's worth watching tonight become the default answer to "what should I watch?"

- **Moment of misery, what is the user likely doing outside the product (Google, spreadsheets, a competitor) because your tool isn't serving them?:**

She opens the app to unwind and scrolls for twenty minutes. Search doesn't understand "slow quiet French drama" (BUG-1080), there's no way to browse by mood (UXR-09), and trailers blast audio until she mutes the TV (BUG-1077). Then she closes the app and puts on a DVD or one of the same four comfort shows, or she goes with a friend's recommendation or a competitor's weekly picks. Choosing what to watch has become work, and when nobody she trusts has already done that choosing, she gives up.

- **Problem hook, summarize the business risk and user pain into one urgent sentence.:**

StreamLine doesn't lack content. It lacks a trusted answer to "what should I watch tonight?", so most evening visits end in scrolling instead of watching, and up to a third of new subscribers leave before their first month is out.

- **Value proposition, based on the proposed initiative (Spotlight or Velocity), what is the new value and why is it urgent to launch now?:**

For subscribers who open StreamLine to unwind and end up scrolling, Spotlight puts a short list of tonight's picks, chosen by our editors, on the TV home screen and refreshes it every week, so getting from opening the app to pressing play takes minutes instead of twenty.

It's urgent because the cost is paid in the first month: each new subscriber whose first evenings end in scrolling is a likely Month 1 cancellation, and Wanderers are the largest segment at risk.

*Hypotheses to test, not claims:*
1. A short list picked by people beats algorithm rows for this persona.
2. Faster choosing turns into Month 1 retention, not just more plays.

*Early signal:* Wanderers who saw Spotlight show 22 points less churn, but that's likely selection bias (the people who saw it are the people who opened the app), and the effect may be partly seasonal.

## Cold-read your own hook

- **Is the business risk high enough to justify a new initiative, a high-stakes threat, or a minor inconvenience?:**

High. The losses now have numbers: a 29% visit-to-play rate and 21–37% Month 1 churn, concentrated in the largest segment. The causal link to curation is still unproven, which is what the pilot is for.

- **Is the moment of misery a systemic problem or just an edge case?:**

Systemic. The scroll-and-quit pattern shows up across interviews, the focus group (3 of 6 participants said the amount of choice made them anxious), bug reports and the funnel.

## What changed and why (v2 → v3)

1. **Catalog pruning is out of the value proposition.** v2 paired curation with retiring the least-watched, lowest-quality titles (the 10-to-1 swap). The research never showed low-quality titles were the cause. Retiring titles also puts the Power User guardrail at risk, and it isn't in the roadmap. Spotlight adds a curated layer on top of the full catalog. Any pruning is a separate content-strategy decision.
2. **The problem hook moved from "the catalog is a liability" to "there's no trusted way through it."** The catalog isn't the enemy. The lack of a way to choose from it is.
3. **The strategic crisis is now sized** with the Module 3 funnel and retention data, which replaces the v2 note "add churn or retention figures".
4. **The scope is explicit.** The Spotlight rail removes the twenty-minute scroll. Mood browsing (A4, UXR-09) and search (BUG-1080) are the next steps and aren't promised here.
5. **Watchlist sync and resume moved from a dependency to a rollout risk.** The pilot is TV-only and limited to new subscribers, so cross-device problems don't block it. They need fixing before a wider rollout.
