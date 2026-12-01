# Strategic Discovery Map: StreamLine (Module 1)

*Built from the problem hook v2, the user research synthesis (11 interviews, 1 focus group) and the 10 logged bug reports. Effort and impact ratings are my estimates, not validated with engineering or data. Treat them as hypotheses.*

---

## 1. The map at a glance

```mermaid
flowchart TD
  NS["North star: completed viewing sessions per active subscriber per week"]
  BET["Strategic bet: Spotlight, quality beats quantity"]
  NS --> BET

  BET --> J1["J1: Pick something good fast"]
  BET --> J5["J5: Trust the pick"]
  BET --> J3["J3: Find by feeling or occasion"]
  NS --> J2["J2: Pick up where I left off, on any device"]
  NS --> J4["J4: Don't get in my way while watching"]

  J1 --> F1["F1 Curated Tonight's picks"]
  J1 --> F5["F5 Just tell me, single pick"]
  J5 --> F1
  J5 --> F2["F2 Prune low-quality catalog"]
  J5 --> F3["F3 Weekly curated email"]
  J5 --> F6["F6 Diverse Because you watched"]
  J3 --> F4["F4 Mood and occasion browse"]
  J3 --> F7["F7 Natural-language search"]
  J2 --> F8["F8 Watchlist sync"]
  J2 --> F9["F9 Cross-device resume"]
  J4 --> F10["F10 Playback drop on Tizen"]
  J4 --> F11["F11 Autoplay controls"]
  J4 --> F12["F12 Cold start time"]
```

---

## 1b. Discovery mind map

Where section 1 starts from the strategy, this view starts from what discovery found: who is struggling, where the experience breaks, what users do instead, and what is still unknown.

```mermaid
mindmap
  root((StreamLine discovery))
    Who is struggling
      Heavy viewers
        Scroll 20 minutes then leave
      Casual viewers
        Re-watch the same four shows
      Lapsed subscribers
        Catalog feels like a warehouse
      Older focus group
        Choice makes them anxious
    Where it breaks
      Finding
        Choice overload
        Search only matches exact titles
        No mood or occasion browse
        Repetitive recommendations
      Trusting
        Algorithm feels built to keep scrolling
        Missing human curation
      Continuing
        Watchlist does not sync
        Resume restarts at zero
      Watching
        Playback drops on Tizen TVs
        Slow cold start on older TVs
        Loud autoplay trailers
    What users do instead
      DVD
      YouTube
      Competitor curated emails
      Friends recommendations
      Re-watching comfort shows
    Opportunities
      Curated Tonights picks
      Mood and occasion browse
      Single pick for tonight
      Weekly curated email
      Diverse recommendations
      Descriptive search
    Foundations to protect
      Watchlist sync
      Cross device resume
      Stable playback
    Unknowns to validate
      Does completion predict retention
      How much viewing do low quality titles carry
      What pruning costs in licensing
      How big is the churn problem
      Does curation beat the algorithm
```

---

## 2. Strategic frame

| Layer | Definition |
|---|---|
| **Business risk** | A large catalog is turning into a liability: users scroll, find nothing they trust, and leave. |
| **North star (proposed)** | Completed viewing sessions per active subscriber per week. A session counts when the user starts a title and watches most of it (about 80% or more, to be tuned). |
| **Strategic bet** | Spotlight: fewer, better, curated. Quality beats quantity. |
| **Retention link** | People who find something worth finishing in a short time have a reason to stay. The assumption is that completion predicts retention, and it must be validated in StreamLine's own data. |

---

## 3. User jobs (JTBD) and evidence

| # | Job: "When ... I want to ... so I can ..." | Evidence |
|---|---|---|
| **J1** | When I have a free evening, I want to find something good fast, so I can actually watch it instead of scrolling. | UXR-01, 03, 09, 12 |
| **J2** | When I switch devices, I want my saved titles and my place in a film to follow me, so I can finish what I started. | UXR-06, 11; BUG-1058, 1061 |
| **J3** | When I'm in a certain mood or situation, I want to describe it, so I can find a fitting title without knowing its name. | UXR-07, 09; BUG-1080 |
| **J4** | When I'm watching, I want the app to be quick and quiet, so I'm not pushed out of the experience. | UXR-05, 08; BUG-1042, 1077, 1110 |
| **J5** | When I'm choosing, I want a recommendation I trust, so I'm not gambling my evening on an algorithm. | UXR-02, 04, 10; BUG-1091 |

---

## 4. Feature map with strategic weight

**Strategic weight:** *Core* = directly delivers the Spotlight bet. *Enabler* = makes Core work better. *Foundation* = must work, or Core is undermined. *Hygiene* = removes friction, no strategic upside. *Speculative* = weak evidence.

| ID | Feature | Job | Evidence | Weight | Effort | Impact on north star | Retention link |
|---|---|---|---|---|---|---|---|
| F1 | Curated "Tonight's picks" home module (human or editorial) | J1, J5 | UXR-02, 04, 09, 12 | **Core** | M | High | Fewer abandoned sessions |
| F2 | Prune or demote low-quality, low-watch titles from the main surfaces | J5 | UXR-01, 04 | **Core** | L (licensing, content ops) | High, but risky | Reduces the "warehouse" feeling |
| F3 | Weekly hand-picked email or push | J5 | UXR-04 | **Core** | S | Medium | Re-engages lapsed and idle users |
| F4 | Mood and occasion browse ("quiet Sunday", "book club") | J1, J3 | UXR-09 | **Core** | M (needs tagging) | Medium to high | Faster time to first play |
| F5 | "Just tell me what's good tonight" single pick | J1 | UXR-12, 09 | **Core** | S (once F1 exists) | Medium | Lowers decision fatigue |
| F6 | Diversity cap in "Because you watched" | J5 | BUG-1091, UXR-02 | **Enabler** | S to M | Medium | Restores trust in suggestions |
| F7 | Natural-language and descriptive search | J3 | BUG-1080, UXR-07 | **Enabler** | L | Medium | Serves users who know what they want but not the title |
| F8 | Fix watchlist sync across devices | J2 | BUG-1058 (Critical, 340+ tickets), UXR-06 | **Foundation** | M | High | Curated picks are lost without it |
| F9 | Fix cross-device resume position | J2 | BUG-1061 (High), UXR-11 | **Foundation** | M | High | Top driver of "couldn't finish" |
| F10 | Fix playback drop on Samsung Tizen 2021+ | J4 | BUG-1042 (High) | **Foundation** | M | Medium | Users switch apps |
| F11 | Autoplay: respect volume, add an off switch | J4 | BUG-1077, UXR-05 | **Hygiene** | S | Low to medium | Removes an irritant |
| F12 | Cold-start time on older TVs | J4 | BUG-1110 | **Hygiene** | M | Low | Perceived slowness |
| F13 | Friend recommendations and sharing | J5 | UXR-10 only | **Speculative** | M | Unknown | Single-source signal |
| F14 | Follow-a-curator profiles | J5 | Inferred from UXR-02, no direct demand | **Speculative** | M | Unknown | No evidence users want it |
| F15 | Taste-profile onboarding quiz | J1 | No evidence; users distrust being profiled | **Speculative** | S | Unknown | May repeat the algorithm problem |

**Minor technical debt (not mapped):** subtitle drift (BUG-1099), grey cover-art placeholders (BUG-1104), finished titles in Continue Watching (BUG-1121).

---

## 5. How the map reads

- **The bet lives in F1 to F5.** These are the only items that directly answer "why will users stay?"
- **The foundation is a precondition, not a feature.** F8 to F10 don't create value on their own, but without them Spotlight leaks: a user saves a curated pick on their phone, and it's gone on the TV.
- **Hygiene (F11, F12) and debt are real but not strategic.** They justify themselves by cost and risk, not by the bet.
- **The speculative items (F13 to F15) are where roadmap pressure will come from.** "Social" and "personalization" features sound right for a streaming app and have almost no evidence here.

---

## 6. Stress test: your turn

The module asks you to challenge your own map. These are the questions, with the candidates I'd look at first. The answers should be yours.

1. **Which feature could you not justify to an engineer asking "why is this a priority for our 12-week roadmap?"** Candidates: F13, F14, F15.
2. **Which feature looks "correct" for a streaming app but has zero strategic weight, with no evidence that anyone asked for it or that it makes money?** Candidates: F15 (a taste quiz is standard, yet users distrust profiling), F14.
3. **Compare this map to a first-pass version you'd get from a generic prompt. What changed, and is it better because the AI got smarter or because you supplied the JTBD, evidence and bet?**
4. **Key takeaway: how does this show the PM's job is to think while the AI's job is to execute?**

**One thing worth checking first:** F2 (pruning the catalog) is rated "High impact, but risky" on judgment alone. Before it earns a Core slot, you'd want data on how much viewing the low-quality titles actually carry and what they cost to license.
