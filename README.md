# WealthLens

Client portfolio reporting prototype for wealth advisors: holdings, family holdings, mutual fund reports and multi-asset portfolios with XIRR, CAGR, FIFO capital-gains preview, allocation drift and report-clarity checks (stale NAV, missing folio, concentration).

**Honesty:** synthetic fictional family data only. No real clients, folios, NAVs, users or tax advice. Capital-gains thresholds are illustrative.

## Why
Clients distrust returns they cannot reconcile. Absolute return hides SIP timing; XIRR beside absolute return, dated cashflows, and explicit data-quality flags make a report explainable in one sitting.

## Run
Open `index.html` — it is self-contained (logic inlined, sample family data prefilled, charts render on load with no setup or upload). Visual-first, no raw tables: growth line (contributions vs value), allocation donut, family-member stacked bars, XIRR-vs-absolute paired bars per holding, holdings invested-vs-current bars, and a FIFO capital-gains waterfall. Hover any point/bar/slice for exact numbers; click a donut slice, family row or holding to filter/select — every chart and KPI updates. `logic.js` is kept as the tested source of the inlined code. Tests: `node test/logic.test.js` (16 tests: XIRR, CAGR, FIFO ST/LT split, allocation, clarity checks, growth series, returns/family chart data, waterfall reconciliation).

## Design token plan
1. Domain metaphor: advisor's ledger / client report sheet, signed off in a review meeting.
2. Palette: emerald #0b3d2e, gold rule #b8860b, paper #f7f5ef, ink #14231c, signal green/red.
3. Type: Fraunces (report headings) + IBM Plex Sans (UI) + IBM Plex Mono (tabular money).
4. Layout: emerald rail (what/why/how) beside a sharp-cornered report sheet; chart cards with one-line insights, no raw tables.
5. Signature: gold-ruled report sheet; linked charts (click to filter) plus clarity checks that flag what would break client trust. Asset colours: MF emerald, Equity terracotta, Debt slate, Gold ochre.
6. Voice: precise, reconciling, plain. Buttons: "Preview capital gains", "Download holdings CSV".

## Product notes
- Family/member toggle answers "whose money is this?" before performance.
- XIRR and absolute return always paired; takeaway sentence updates per view.
- Redemption preview uses FIFO lots and splits short/long-term gains.
- Clarity checks are a product feature, not QA: stale NAV and missing folio are shown to the advisor before the client sees the report.
