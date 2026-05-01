# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This directory contains standalone HTML digital products — self-contained single-file tools that require no build step, no server, and no dependencies. Open any `.html` file directly in a browser.

## Products

| File | Title | Theme |
|---|---|---|
| `credit-score-repair-system.html` | CreditFix Pro — 90-Day Credit Score Repair System | Dark UI (`#0f1117` bg, purple accent `#6c63ff`) |
| `credit-repair-premium.html` | Credit Repair Luxury Planner | Light/luxury (cream `#FDFAF6`, gold `#C9A84C`, rose `#D4899A`) |

## Architecture

Each file is a single-page app using:
- **Vanilla HTML/CSS/JS** — no frameworks, no bundler, no npm
- **`localStorage`** — all user data persisted under a single key (e.g. `creditfix-state`) as a JSON blob
- **Inline `<style>`** — all CSS lives in the `<head>`, using CSS custom properties (`--var`) for theming
- **Inline `<script>`** — all JS lives at the bottom of `<body>`; one global `state` object, `save()` writes it to localStorage

### CreditFix Pro features (tabs)
- **Dashboard** — score input, ring visualization, breakdown by FICO factor, score progress log
- **Score Simulator** — select actions (pay down utilization, authorized user, dispute errors, etc.) and see projected score range
- **90-Day Plan** — 13 collapsible week-blocks with checkable tasks, persisted in `state.planChecked`
- **Letter Generator** — 7 letter types (dispute, goodwill, debt validation) with field forms that generate ready-to-send text
- **Utilization Calculator** — per-card balance/limit inputs, overall utilization meter, pay-down recommendations
- **Debt Payoff Simulator** — Snowball vs. Avalanche comparison with month-by-month simulation
- **Quick Wins** — ranked action list with effort/time/points estimates

### State shape (CreditFix Pro)
```js
{
  score: null,          // current FICO score
  simSelected: [],      // array of sim action IDs
  planChecked: {},      // { "weekIdx-taskIdx": true }
  utilCards: [],        // [{ name, balance, limit }]
  debtRows: [],         // [{ name, balance, apr, min }]
  scoreLog: [],         // [{ score, note, date }]
}
```

## Conventions

- CSS variables are defined in `:root` — change colors there, not inline
- Each tab is a `<div id="page-X" class="page">` shown/hidden by toggling the `.active` class
- Tab navigation: `showPage(id)` hides all pages and activates the clicked tab
- All render functions (`initPlan`, `renderUtilCards`, `runDebtCalc`, etc.) are called once on load and re-called after any state mutation
- The premium file uses Google Fonts (`Playfair Display` + `Lato`) via `@import`; the standard file uses system fonts only
