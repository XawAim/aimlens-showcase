# AimLens

**Training analytics for aim trainers.** The app collects your run history, computes the
metrics and explains what is happening to your skill: where the growth is, where the
plateau is, what exactly has dropped and what to look at next.

> This is a project showcase. The source code is closed — this repository only describes
> the product.

---

## Why

Aim trainers give you a table of results: score, accuracy, reaction time. What they do
not answer is the real question — **am I actually getting better, and why**.

AimLens looks at the whole history: it finds personal bests, computes the median and
stability, shows the trend and tells a real improvement apart from a lucky spike.
Separately, per skill: clicking, tracking, target switching, reaction.

## What it does

- **Import from trainers.** Fitz's Aim Trainer today: automatic database discovery and
  manual `.json` import. Aimlabs, KovaaK's and other trainers are planned.
- **Live updates.** The app watches the data every 5 seconds: new runs show up in the UI
  without a reload.
- **Metrics.** Personal Best, median, stability, trend, training volume, per-skill
  breakdown.
- **Insights in plain words.** Not a chart on its own, but a statement: growth is
  happening, plateau, accuracy dropping as speed rises, not enough data for a conclusion.
- **Scenario page.** History of a single scenario: KPIs, score chart, skill breakdown,
  personal records.
- **Shot map.** Hit map with a before/after comparison across periods.
- **Notes.** Attach a note to a run straight from the table.
- **Period reports** and **database backup** with restore.
- **Light and dark themes**, icons, custom dashboard layout.

## Stack

| Layer | What is used |
|---|---|
| Shell | Tauri 2 |
| Core | Rust |
| UI | React + TypeScript |
| Storage | SQLite |

Platforms: macOS and Windows.

## Status

MVP in active development. Done: Fitz's import, dashboard, scenario page, records feed,
period reports, notes, shot map, settings, first-run wizard, backup and restore.

Next: more data sources (Aimlabs, KovaaK's and others), adaptive training plan,
recommendations.

## Contact

Maintained by [@XawAim](https://github.com/XawAim). The source code is private; for
questions about the project, a demo or collaboration — open a GitHub issue.
