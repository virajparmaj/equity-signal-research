# Build plan

**Proposed plan.** The default is a free Sharadar sample audit followed by the full-history study if access is approved. The free path produces an audited workflow demo on a small panel. The paid path enables the historically liquid and delisted universe needed to evaluate the risk-budget decision. [Access and terms](data.md#alternative-access-and-terms)

## First three tasks in order

1. **Acquire the free sample and audit the inputs.** Download AAPL ARY fundamentals first, then the prices, identifier and action CSVs listed in [Data and access](data.md#first-download). Save a local manifest and show that the MMM restatement and WMT split behave as expected. If those checks and the required schemas pass, decide on the full-history subscription. Audit the permanent-security map, historical listing eligibility, terminal returns and four event cases on the full panel before interpreting a backtest. The output is a data audit with each case marked passed, failed or outside coverage and 100 sampled filing-to-cutoff checks.
2. **Run the Novy-Marx-style reproduction on development data.** Produce value-weighted GP/A quintile returns, the top-minus-bottom spread with uncertainty, HML and size exposures, and security coverage for the common period. Compare with Table 2 and log material differences in universe and timing. A clean reproduction attempt with a weak spread still completes this task. [Reproduction target](literature.md#published-baseline-to-reproduce)
3. **Establish the paired Phase 1 reference.** Record the preliminary universe, point-in-time joins, denominator and ranking rules, portfolio weights, costs and attribution. Check feasibility and coverage with development/validation data only. Keep 2019 onward sealed while preparing the Phase 2 audit and protocol. [Draft experiment](methodology.md)

## Four-to-six-week milestone

| Week | Deliverable |
| --- | --- |
| 1 | Sample manifest and schema/event audit. Make the paid-access decision and schedule the full-history audit if proceeding. |
| 2 | Reproducible historical universe and returns panel, full event audit, and first GP/A development table. |
| 3 | Complete the Phase 1 paired runs through validation and record the reference results. |
| 4 | Complete the Phase 2 security-state and terminal-wealth audit and validate the evaluation and cost comparisons. Freeze the final protocol once those checks pass. |
| 5–6 | Open the single 2019–November 2026 final historical test after the freeze. Produce the PM scorecard, memo, evidence appendix and short walkthrough. At the first eligible rebalance after the freeze, record the first prospective paper portfolio. |

## Phase 2 milestones and gates

1. **Audit gate.** Deliver a historical `as_of(cutoff)` security/filing view and report reconciling dates, tickers, exchanges and share classes, and split, acquisition and delisting events. If material gaps remain, repair the source or scope the deliverable to data quality and reproduction until the results can be interpreted. [Phase 2 data checks](data.md#phase-2-historical-state-and-return-audit)
2. **Validation gate.** On 2013–2018, compare raw rank IC with the controlled accounting coefficient, check the effect of stock-level exposures, and verify the paired `ΔIR_net` and incremental break-even calculations. Preserve a clean null if both the reproduced baseline and controlled validation test are weak after manual reconciliation. [Phase 2 protocol](methodology.md#phase-2-improved-methodology)
3. **Decision and monitoring.** Freeze the dated protocol before any final historical performance run. Produce one scorecard based on the frozen comparison, with data coverage and bootstrap uncertainty. Log the prospective targets, decisions, costs, and returns separately. Evaluate the buy/hold portfolio rule later with the same signal if the audit and stock-selection tests support an implementation experiment.

## Open decisions

- **Access.** Decide whether to pay for long history after the free-sample checks. One monthly period is listed at US$69. Plan for a second month if the six-week schedule requires active access beyond the initial term, or choose the free workflow demo. Keep acquisition and reruns within the license terms. [Sharadar pricing](https://sharadar.com/subscribe) · [Terms](https://sharadar.com/terms)
- **Sharing and retention.** Confirm public and interview permissions for derived results, exhibits and live demos before sharing them. Set a deletion date for any one-month licensed data and reconstructable copies. [Licensing details](data.md#alternative-access-and-terms)
- **Coverage.** Verify historical classification and terminal payoffs, plus the price and factor vintages through November 2026. Record gaps and freeze how they affect the eligible universe and recommendation before viewing the final test. [Phase 2 audit cases](data.md#phase-2-historical-state-and-return-audit)

**Measured in this repo.** None. Filing and planning are complete. Data acquisition, the audit and all experiments are pending.
