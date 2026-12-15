# Presentation and interview prep

**Proposed employer work sample.** *From Filing to Portfolio: A Point-in-Time Test of Accounting Quality in U.S. Equities*. Lead with a two-page PM memo, backed by a reproducible repository and a six-to-ten-page technical note. Provide an auditable configuration, run instructions, data provenance and clearly marked access requirements. Share the actual result and its uncertainty once measured, subject to the [data-sharing decision](data.md#alternative-access-and-terms). A synthetic or permitted public-data fixture can support a public walkthrough.

| Piece | What the reader should see |
| --- | --- |
| PM memo, page 1 | The allocation recommendation, the historical universe and filing cutoff, and a compact comparison of the value-plus-momentum portfolio with and without accounting. Include controlled rank evidence, paired net IR and its uncertainty, FF5 plus momentum attribution, turnover and break-even cost. |
| PM memo, page 2 | The constraints, historical test and prospective coverage, the main limitation or reason the overlay failed, and what evidence would change the recommendation. |
| Technical note and repo | A worked filing-to-trade audit, a delisting/identifier audit, the paper comparison with matched units, the frozen protocol, and reproduction instructions. Include quintile ordering, gross and net active returns, exposure decomposition and the net IR versus cost chart. |
| Three-minute walkthrough | Spend 30 seconds on the question and risk decision, 45 on the audit, 45 on the paired result and exposures, 40 on the constraints and cost curve, and 20 on the recommendation. |

For the Phase 2 memo, show one fiscal-period-to-trade timeline and one terminal-wealth reconciliation. Put the controlled accounting slope beside the raw rank IC, then show the distribution of `ΔIR_net` and the incremental break-even curve. Label the frozen historical test and prospective paper results in separate rows so the reader can tell how each was produced.

## Main interview concepts

| Concept | Explain it with project evidence |
| --- | --- |
| Point-in-time joins and restatements | Walk from `permaticker` and an annual fiscal period to the original filing date, the strict cutoff and the first eligible holding month. Show how using the restated value would change that row. |
| Survivorship and corporate actions | Show historical universe construction, ticker changes, split-adjusted versus total-return prices, and how a delisting payoff enters P&L. Explain any unresolved coverage gap. |
| Reproduction and contribution | Walk through the paper's GP/A denominator, value weighting, NYSE breakpoints and annual cadence. Explain why the modern paired overlay experiment changes the allocation question. |
| IC, controls and factor attribution | Rank IC measures ordering. The controlled regression checks the incremental stock-level relationship. The FF5 plus momentum regression describes the realized portfolio's exposures, including profitability and investment. Explain where sector or size concentration entered the results. |
| Chronology and uncertainty | Describe development, validation, the frozen historical test and the final audit holdout. Explain how one primary specification and time-series uncertainty limit what you claim. |
| Constraints and implementation | Explain ex-ante versus realized tracking error, turnover against drifted holdings, the matched cost grid and why break-even depends on additional turnover relative to the baseline. |
| A weak or null result | Show whether the failure occurred in raw ordering, incremental selection, factor exposure or net implementation. Give the associated allocation decision and what would change it. |
| Model scope | Explain why fixed annual ranks isolate the first test and how a cash-based profitability substitution would test the separate accrual leg with the same data and constraints. |

**Measured in this repo.** None. Use paper results with attribution and fill the memo's project results from completed runs.
