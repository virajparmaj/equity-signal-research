# Methodology and novelty

**Proposed research question.** Among historically liquid U.S. primary common stocks, do filing-date-available annual accounting ranks improve next-month stock selection beyond value, momentum, size and sector, and does that improvement survive long-only constraints and trading costs?

**Practical decision.** Decide whether a portfolio manager should give a small pilot active-risk budget to an accounting tilt on an existing value-plus-momentum strategy. Use the controlled stock-level signal to diagnose selection and the paired net portfolio result to decide on the pilot.

**Phase 1** builds the data and portfolio prototype and reproduces the published baseline on development and validation data. **Phase 2** strengthens the historical records and runs the final evaluation. Use the Phase 2 test window and decision rules for the final portfolio recommendation.

## Default specification

**Proposed experiment.** Reproduce the [Novy-Marx GP/A sort](literature.md#published-baseline-to-reproduce) first. For the smallest incremental test, change one input to an otherwise identical long-only portfolio. Add a fixed accounting score at one-third weight to a value-plus-momentum score. This tests the three accounting ideas as a single overlay and gives up evidence about individually optimized weights. Use annual ARY and a fixed rank rule. Annual filings update slowly but make availability dates, restatements and fiscal-year alignment easier to audit than quarterly or trailing-12-month inputs. Keep fitted weights and ML outside the first result.

| Input | Proposed definition |
| --- | --- |
| Eligible universe | Historical domestic primary common shares on NYSE, Nasdaq or NYSE American. Exclude ADRs, secondary classes and financials (SIC 6000–6999). At the cutoff, require as-traded close of at least $5, market cap above the 20th percentile of historically eligible NYSE primary nonfinancial common shares before applying the liquidity and feature-completeness screens, and trailing 60-session median split-adjusted close × volume of at least $2 million. Apply historical classification coverage checks from the [data audit](data.md#audit-before-testing-returns). |
| Timing | Use information through the penultimate trading day's close for market data and only ARY records with `filing_date < cutoff_date`. Select the latest qualifying annual fiscal period and associated original filing. At the first trading day's close in the following month, rebalance and measure total returns through the next first-trading-day close. Include documented terminal proceeds for intervening exits. |
| Gross profitability | `gp / assets`, with positive fiscal-period-end assets. |
| Cash-flow accrual quality | `(ncfo − netinc) / assetsavg`, with positive average assets. Higher scores represent lower accruals. |
| Investment | `−(assets / prior_fiscal_year_assets − 1)` using an adjacent annual period already known at the cutoff with positive prior assets. |
| Comparator features | Book-to-market = ARY `equity` / cutoff market cap in matching units, with positive book equity. 12–2 momentum = cumulative total return from the end of month `m−12` to the end of `m−1`, with `m` the formation month and its last return skipped. Size = log cutoff market cap. |

Use the same complete-case eligible panel for both portfolios and report the excluded counts and capitalization by date. At each cutoff, winsorize raw characteristics at that month's 1st and 99th percentiles and take cross-sectional percentile ranks with average ranks for ties. The baseline score equally weights book-to-market and momentum. The accounting score equally weights the three oriented accounting ranks. The candidate score is two-thirds baseline and one-third accounting, so the relative weight of value and momentum stays fixed. The eligible universe's cap-weight portfolio provides a market reference.

**Signal evidence.** Compute monthly Spearman rank IC against next-month total returns and value-weighted quintile spreads. Run a monthly cross-sectional regression of next-month return rank on the accounting score, value rank, momentum rank, log market cap and sector indicators. Report the time-series mean and uncertainty for the accounting coefficient, together with comparisons across sectors and size groups. Use FF5 plus momentum for ex-post return attribution. RMW and CMA describe profitability and investment exposures and remain outside the stock-level score construction. [Factor definitions](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)

## Portfolio and cost comparison

**Proposed assumptions.** Use the same cap-weight reference, trailing-return covariance estimate, score scale, risk penalty, turnover penalty and constraints for both strategies. Maximize benchmark-relative score exposure after these penalties. Start with long-only weights summing to one, a per-name cap of the greater of 2% and its benchmark weight, sector bands of ±2 percentage points, a roughly 3% annual ex-ante tracking-error target, and a 20% monthly one-way turnover cap. Check feasibility on development/validation before freezing the rules and record binding constraints. Report realized tracking error and one-way turnover for both books.

At each rebalance use `TO = 0.5 × sum(abs(target_weight − drifted_pretrade_weight))` and charge `c × TO` to each portfolio. Use cost rates of 0, 5, 10, 25 and 50 bp per unit of this one-way turnover measure. Use 10 bp as the proposed reference scenario in the decision rule. Compute the paired monthly difference `candidate net return − baseline net return` and annualize its mean divided by its standard deviation with `sqrt(12)` for the paired spread IR. When the gross increment and additional turnover are both positive, break-even is the mean gross return difference divided by the mean turnover difference. Otherwise report whether and where the difference crosses zero on the grid. Report candidate and baseline turnover and costs separately.

## Phase 1 development and validation

**Proposed chronological split.** Use 2001–2012 for engineering, the GP/A reproduction and exploratory development. Use 2013–2018 to verify the paired portfolio setup and feasibility. Keep performance outcomes from January 2019 onward sealed for Phase 2.

**Useful null.** A reliable panel, a documented attempt to recover GP/A ordering, and a paired result that identifies where value disappears are usable evidence. If there is gross ordering but zero net improvement, the cost curve and attribution can distinguish expensive implementation from overlap with existing exposures. If the controlled estimate is imprecise, report the range of plausible effects and the evidence needed to decide.

## Phase 2 improved methodology

**Proposed experiment.** Keep the GP/fiscal-period-end-assets baseline and the fixed accounting ranks from Phase 1. Ask whether the equal-weight accounting composite provides incremental stock-level ordering and improves a matched long-only value-plus-momentum portfolio. Phase 2 adds stronger evidence about which securities and filings were available, how terminal wealth was measured, and what the overlay contributed after controls and costs.

### Historical security state and filing availability

- At every cutoff, reconstruct listing status, ticker, exchange, share class, and SIC/sector from dated records. Store `permaticker` at the share-class level, an effective-dated issuer/CIK mapping where available, and separate corporate-action lineage. Form the NYSE breakpoints from that month's eligible NYSE names. [Phase 2 data audit](data.md#phase-2-historical-state-and-return-audit)
- Keep the strict ARY filing cutoff and reconcile a small filing sample to EDGAR acceptance times, original values, restatements, and earlier relevant 8-Ks. Preserve vendor update dates and download vintages. The resulting evidence supports a filing-date point-in-time claim. Earliest market availability and exact historical vendor snapshots remain unverified. [Filing semantics](https://sharadar.com/docs/fundamentals) · [SEC submissions and XBRL](https://www.sec.gov/search-filings/edgar-application-programming-interfaces)
- Carry accounting inputs forward until a new comparable ARY filing becomes eligible or an input expires. **Proposed default:** expire the latest observation 18 months after fiscal period-end and require consecutive comparable fiscal years for asset growth. Confirm this cutoff on development/validation data. Use the current eligible cross-section to form monthly ranks, so peer changes may move ranks even when a company's raw accounting data are unchanged. Label `(ncfo − netinc) / assetsavg` as a CFO-based accrual quality proxy.
- Use `closeadj` for ordinary total returns. Reconcile cash/stock acquisition consideration and bankruptcy/delisting outcomes from source records to terminal portfolio wealth. Freeze how unresolved events affect coverage and sensitivity before viewing test outcomes. [Prices](https://sharadar.com/docs/stocks) · [Corporate actions](https://sharadar.com/docs/actions)

### Stock selection, portfolios, and costs

**Stock selection.** Make the monthly cross-sectional regression of next-month total-return rank on accounting rank, book-to-market rank, 12–2 momentum rank, log market cap and historical sector indicators the primary selection diagnostic. Report the time-series mean of the accounting slope with Newey–West uncertainty. Keep raw rank IC and value-weighted quintiles as descriptive checks. Use FF5 plus momentum on the realized candidate-minus-baseline return series for portfolio attribution. Keep the equal-weight signal fixed during evaluation. If the raw signal is positive and the controlled slope collapses, the evidence for incremental selection is weak. [Cross-sectional method](literature.md#phase-2-evaluation-and-implementation-evidence)

**Primary portfolio metric.** Use `ΔIR_net = IR_net(value + momentum + accounting) − IR_net(value + momentum)`, with each annualized IR computed against the same cap-weight reference on matched months. Retain the IR of the paired net return difference as a separately named diagnostic. Use a paired moving-block bootstrap that resamples the same months for both portfolios and the reference, recomputing both IRs and their difference in each draw. The share of positive draws is a project decision input.

**Trading economics.** Run both books under the same name, sector, tracking-error and cost settings. Measure each book's traded dollars from drifted pre-trade weights, then compute incremental break-even as mean gross return difference divided by mean additional one-way turnover when both are positive. Where the denominator is zero or negative, use the paired cost curve and report whether the overlay stays ahead through 25 bp. Keep the 0/5/10/25/50 bp sensitivity grid. Track lagged average daily dollar volume, trade participation under a stated paper portfolio size, the share of trades in the least-liquid quintile, and turnover related to filing refreshes, changes in value/momentum, benchmark and price drift, and risk controls. Document any overlap between these turnover diagnostics.

### Final test and decision

**Proposed chronology.** Freeze the protocol, data screens, signal, cost rules, primary metric, bootstrap settings, and data-completeness policy using data through 2018. Open one final historical test covering January 2019–November 2026. Check concentration in 2019–2021 and January 2022–November 2026 as two pre-declared slices of that same test. Confirm month availability before reading performance, label any incomplete months, and use matched outcome/factor coverage for attribution. The test is a historical simulation with a frozen specification. Start a prospective paper portfolio at the next eligible rebalance after the freeze and log targets and trades before observing their outcomes. Label variants developed after opening the historical test as exploratory.

| Decision | Proposed rule on the primary test |
| --- | --- |
| Withhold pilot risk | At the 10 bp reference cost, `ΔIR_net` is nonpositive, or the stock-selection effect disappears after controls. Withhold pending data repair if unresolved corporate actions or historical coverage could reverse the conclusion. |
| Allocate a small pilot | At the 10 bp reference cost, `ΔIR_net ≥ 0.40`, at least 80% of paired bootstrap draws are positive, and the mean accounting slope, mean rank IC and FF5 plus momentum overlay alpha are positive. Require break-even of at least 25 bp or positive net performance through 25 bp when additional turnover is nonpositive. Check sector, size and pre-declared subperiod contributions for concentration before allocating. |
| Continue research | Valid positive evidence with insufficient cost headroom, concentrated gains or wide uncertainty. Preserve the frozen result and state the outstanding evidence needed for a decision. |

Treat the fixed composite as the sole primary hypothesis. Treat separate leg tests as one secondary family with Holm adjustment. Pre-declare a Ball-style cash-based operating profitability robustness test only if exact field coverage passes. Substitute it for the profitability and accrual pair at the same combined weight on a matched panel and hold the remaining rules fixed. Use the paper's lagged-assets scaling and published working-capital adjustments. [Ball et al. evidence and inputs](literature.md#phase-2-evaluation-and-implementation-evidence)

### Later portfolio experiment

Once the data and selection evaluation are credible, hold the signal fixed and compare the monthly portfolio rule with a joint risk-and-trading-cost rule using stricter thresholds for opening positions than for keeping them. Estimate costs from liquidity and drifted holdings, keep exposure limits comparable, and set entry/exit thresholds on validation for a prospective comparison. A common shrinkage of the score toward zero is an optional implementation sensitivity. Track reduced turnover alongside stale holdings, tracking error and net returns. Defer fitted signal weights, hierarchical models, quarterly features and nonlinear predictors.

**Measured in this repo.** None. The definitions, thresholds and cost rates are proposed design choices.
