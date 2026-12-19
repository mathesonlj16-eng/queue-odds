# Queue Odds data release (2026-12-19)

Interconnection study costs extracted from public grid-operator reports, and odds for projects waiting in
US grid connection queues, built from public data.

**A statistical estimate from public data, not an engineering study.** Scores say how similar projects
have fared historically. They can't see a project's finances, permits or contracts.

## Files
- `upgrade_costs.csv`: 3,125 study costs for 2,411 projects (2,763 from PJM studies, 362 from SPP), each linked to its source report and page.
- `queue_scores.csv`: 5,190 projects in the seven ISO queues with a probability, band, top factors and typical time to operation.
- `backtest.json`, `backtest_calibration.csv`: how well the scores worked in a time-based backtest.
- `DATA_DICTIONARY.md`: every column.

## How well it works
Trained only on requests filed up to 2017 and tested on 4,846 requests filed 2018-20 (seven ISOs;
target: online within 5 years of the request, known for every test request):
model AUC 0.791 vs 0.675 for historical rates; Brier score 0.0609 vs 0.0679; worst gap between predicted and
actual rates across risk bands 4.4 points (baseline 18.0). The model was chosen after seeing the test
(a pre-set variant ranked worse), so treat these as slightly optimistic.

## Limits
- Seven ISOs only (PJM, MISO, ERCOT, CAISO, SPP, NYISO, ISO-NE).
- Study costs cover PJM and SPP reports with standard cost tables, mostly 2014 on; older and image-only reports are not read.
- Requests filed after 2020 are scored as if filed in 2020; FERC Order 2023 cluster processes are newer than the training data.
- At very low probabilities the relative error is large.

## Credits and sources
- Lawrence Berkeley National Laboratory, *Queued Up* interconnection queue data, CC BY 4.0. Project history and facts.
- *gridstatus* (open-source library) for current ISO queue status.
- PJM Interconnection System Impact Study reports (pjm.com) and Southwest Power Pool Facility Study reports
  (opsportal.spp.org). Figures were read from these public reports; the reports themselves are not redistributed.
  Each row links to its source.

## License
This release is licensed under Creative Commons Attribution 4.0 International (CC BY 4.0),
https://creativecommons.org/licenses/by/4.0/ . Please credit "Queue Odds" and the sources above.
