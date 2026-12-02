# Feature Roadmap, Module 4 · StreamLine Spotlight

**Team:** 2 engineers + 1 designer

## Strategic anchors
- **Persona:** The Overwhelmed Evening Browser, in the Wanderer segment. A casual viewer who opens the app at the end of the day to relax, not to do research.
- **Primary metric:** completed viewing sessions per active subscriber per week
- **Moment of misery:** She scrolls for twenty minutes, closes the app without watching anything, and falls back on a DVD or the same four comfort shows."  The tools that should narrow her choice don't work:  Search fails on queries like "slow quiet French drama" (BUG-1080). There's no way to browse by mood or occasion, such as "quiet Sunday" (UXR-09). Autoplay trailers blast audio while she browses (BUG-1077). Dana muted her TV because of it.
- **Guardrail:** Power User sessions per week (currently 4.8) and Power User churn. Retiring titles must not cost the highest-value segment the content it watches.

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| A1 Spotlight Curated Rail | 4 | 2 | Quick Win | Now | It gives her a short, trusted list in place of endless algorithm rows, so she spends less time scrolling. It needs a CMS rail and editors, not machine learning. |
| A2 'Why You'll Love This' Label | 2 | 3 | Time Sinker | Next | It shows on hover, but she watches on a TV with a remote, where hover barely exists. It also adds more text to read when she's already overwhelmed, and AI-written reasons need quality checks. |
| A3 Hidden Gem Badge | 2 | 1 | Fill-In | Later | A tired viewer wants something she knows is safe, and "few people watched this" signals the opposite. It's cheap, though, and Power Users may like it. |
| A4 Mood-Based Entry Point | 5 | 3 | Major Project | Next | This is the only feature that fixes a known problem directly: there's no way to browse by mood or occasion (UXR-09). Most of the effort is tagging titles by mood, and you can shrink that a lot (see below). |
| A5 Personalized Spotlight Queue | 2 | 4 | Time Sinker | Cut | It's one more algorithm row, which is exactly what A1 is meant to get around. Her problem is too many choices, not poor personalisation. |
| A6 Spotlight Digest Email | 2 | 2 | Fill-In | Later | It reaches her in her inbox, not when she's deciding on the sofa at night. It could reuse A1's picks later. |
| A7 Curator Profiles | 2 | 4 | Time Sinker | Cut | Following curators is a Power User habit. Building profiles and a follow system takes the whole sprint and doesn't shorten her twenty minutes. |
| A8 Watch Party (Spotlight) | 1 | 5 | Time Sinker | Cut | She watches alone to unwind. Synced playback and chat is a large build that only helps a sales demo. |
| A9 Advanced Filter Engine | 2 | 3 | Time Sinker | Cut | Filtering by decade and language is research, and she isn't there to do research. The runtime filter is worth keeping as a mood/occasion option inside A4, for example "under 45 min". |
| A10 Offline Download (Spotlight) | 1 | 5 | Time Sinker | Cut | She watches at home in the evening. This adds DRM and licensing work and does nothing to help her choose. |

## Roadmap
### NOW, 3-week sprint
- **A1 Spotlight Curated Rail**, It gives her a short, trusted list in place of endless algorithm rows, so she spends less time scrolling. It needs a CMS rail and editors, not machine learning.

### NEXT, following 1-2 sprints
- **A2 'Why You'll Love This' Label**, It shows on hover, but she watches on a TV with a remote, where hover barely exists. It also adds more text to read when she's already overwhelmed, and AI-written reasons need quality checks.
- **A4 Mood-Based Entry Point**, This is the only feature that fixes a known problem directly: there's no way to browse by mood or occasion (UXR-09). Most of the effort is tagging titles by mood, and you can shrink that a lot (see below).

### LATER, backlog
- **A3 Hidden Gem Badge**, A tired viewer wants something she knows is safe, and "few people watched this" signals the opposite. It's cheap, though, and Power Users may like it.
- **A6 Spotlight Digest Email**, It reaches her in her inbox, not when she's deciding on the sofa at night. It could reuse A1's picks later.

### ✂ Cut List
- **A5 Personalized Spotlight Queue**, It's one more algorithm row, which is exactly what A1 is meant to get around. Her problem is too many choices, not poor personalisation.
- **A7 Curator Profiles**, Following curators is a Power User habit. Building profiles and a follow system takes the whole sprint and doesn't shorten her twenty minutes.
- **A8 Watch Party (Spotlight)**, She watches alone to unwind. Synced playback and chat is a large build that only helps a sales demo.
- **A9 Advanced Filter Engine**, Filtering by decade and language is research, and she isn't there to do research. The runtime filter is worth keeping as a mood/occasion option inside A4, for example "under 45 min".
- **A10 Offline Download (Spotlight)**, She watches at home in the evening. This adds DRM and licensing work and does nothing to help her choose.
