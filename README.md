# WealthLens

Client portfolio reporting prototype for wealth advisors: holdings, family holdings, mutual fund reports and multi-asset portfolios with XIRR, CAGR, FIFO capital-gains preview, allocation drift and report-clarity checks (stale NAV, missing folio, concentration).

**Honesty:** synthetic fictional family data only. No real clients, folios, NAVs, users or tax advice. Capital-gains thresholds are illustrative.

## Why
Clients distrust returns they cannot reconcile. Absolute return hides SIP timing; XIRR beside absolute return, dated cashflows, and explicit data-quality flags make a report explainable in one sitting.

## Run
Open `index.html`, or serve the folder statically. Tests: `node test/logic.test.js` (10 tests: XIRR, CAGR, FIFO ST/LT split, allocation, clarity checks).

## Design token plan
1. Domain metaphor: advisor's ledger / client report sheet, signed off in a review meeting.
2. Palette: emerald #0b3d2e, gold rule #b8860b, paper #f7f5ef, ink #14231c, signal green/red.
3. Type: Fraunces (report headings) + IBM Plex Sans (UI) + IBM Plex Mono (tabular money).
4. Layout: emerald rail (what/why/how) beside a sharp-cornered report sheet; dense tables.
5. Signature: gold-ruled report sheet with clarity checks that flag what would break client trust.
6. Voice: precise, reconciling, plain. Buttons: "Preview capital gains", "Download holdings CSV".

## Product notes
- Family/member toggle answers "whose money is this?" before performance.
- XIRR and absolute return always paired; takeaway sentence updates per view.
- Redemption preview uses FIFO lots and splits short/long-term gains.
- Clarity checks are a product feature, not QA: stale NAV and missing folio are shown to the advisor before the client sees the report.
