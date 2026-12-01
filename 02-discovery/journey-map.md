# Spotlight: Future-State Journey

**Persona:** 

The Overwhelmed Evening Browser. A casual viewer who opens the app at the end of the day to relax, not to do research.

**Goal:** 

Find something that fits tonight's mood within a few minutes.

**Strategy:** 

Restore brand authority and win back users by putting human-led curation and restoration ahead of mass-market scale.

**Value proposition:** 

For subscribers overwhelmed by choice, Spotlight puts a small, high-quality, curated selection front and center and retires the least-watched, lowest-quality titles. Finding something worth watching then takes minutes instead of a twenty-minute scroll.

---

## Visual timeline

```
 0 min            1–2 min            2–4 min            < 5 min
   │                 │                  │                  │
   ●─────────────────●──────────────────●──────────────────●
 1. Settle in    2. Name the mood   3. Pick with trust  4. Watch & return
```

| | 1. Settle in | 2. Name the mood | 3. Pick with trust | 4. Watch & return |
|---|---|---|---|---|
| **Time** | 0–1 min | 1–2 min | 2–4 min | Under 5 min |
| **Action** | Opens app at 9pm; calm, short shelf | Taps "Quiet Sunday" or types a mood | Scans ~10 picks + curator notes | Presses play; resumes anywhere |
| **Feeling** | Tired → at ease | Unsure → understood | Overwhelmed → confident | Satisfied → comes back |
| **Fixes** | Trailer audio blast (BUG-1077) | No mood browse, failed search (UXR-09, BUG-1080) | 20-min scroll, filler titles | Comfort-show rut, lost picks |

> **Dependency:** sync and resume must be fixed before stage 4 ships.

---

## The 4 stages

### 1. Settle in (0–1 min)
- **User action:** Opens Spotlight at 9pm → lands on a calm, short curated shelf, not a wall.
- **Internal state:** Tired and wary → muted previews let her relax instead of grabbing the remote.
- **Pain point addressed:** Trailers start silent (BUG-1077 fixed) → Dana can unmute her TV again.

### 2. Name the mood (1–2 min)
- **User action:** Taps "Quiet Sunday" or types "slow quiet French drama" → gets relevant results.
- **Internal state:** Unsure what she wants → feels understood when the app speaks her language.
- **Pain point addressed:** Mood browsing (UXR-09) and natural-language search (BUG-1080) → no dead ends.

### 3. Pick with trust (2–4 min)
- **User action:** Scans about ten picks with curator notes → compares quickly without endless scrolling.
- **Internal state:** Overwhelmed → confident, because every option is vetted and worth her evening.
- **Pain point addressed:** Least-watched, low-quality titles retired → the twenty-minute scroll shrinks to minutes.

### 4. Watch and return (under 5 min)
- **User action:** Presses play; picks and progress sync → she resumes on any device tomorrow.
- **Internal state:** Relaxed and satisfied → trusts Spotlight enough to open it first next evening.
- **Pain point addressed:** The evening ends with something watched → no fallback to the DVD or comfort shows.

---

## Competitive advantages over the manual workaround

*(Workaround: the DVD shelf and the same four comfort shows)*

1. **Something new without the risk:** vetted new picks → the safety of a rewatch, plus something fresh.
2. **Matches tonight's mood:** mood shelves and search that works → the right fit, not just the familiar one.
3. **Follows her across devices:** synced picks and progress → she can carry on anywhere, no disc needed.

---

## Assumptions to validate
- The stage timings are targets, not measured results.
- The 10-to-1 swap (retire ten weak titles for each curated pick) is a hypothesis to test.
- Stage 4 depends on the sync and resume fix.
