# 🌳 Bonsai Steroid

**Pot, wire and pruning cycles planned.**

Built for bonsai keepers and tree artists: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Bench log** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Bonsai Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Pot width guide: Tree height (cm) = 45, Share of height (%) = 65 → **29.25 cm**
- Pot soil volume: Length (cm) = 28, Width (cm) = 20, Depth (cm) = 8 → **4.48 L**
- Wire length: Branches = 14, Wire per branch (cm) = 45 → **6.30 m**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/bonsai-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Bench log board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Pot width guide** (cm)
- **Pot soil volume** (L)
- **Wire length** (m)
- **Wire thickness guide** (mm)
- **Watering days per week** (days)
- **Fertiliser dose** (ml)
- **Repotting interval** (months)
- **Trunk taper** (%)
- **Collection bench area** (m2)
- **Soil mix total** (L)
- **Akadama share** (L)
- **Tree age estimate** (years)

## Honest limits

- Planning estimates only: conditions, bodies and gear vary — check local rules, weather and safety guidance, and stop if anything hurts or feels unsafe.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
