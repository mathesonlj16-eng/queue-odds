# Data dictionary

## upgrade_costs.csv: interconnection study costs, one row per project and study
| Column | Meaning |
|---|---|
| request_id | Project key, `<grid operator>:<queue id>`, matching Berkeley Lab's Queued Up data |
| iso | Grid operator whose study it is (PJM, SPP) |
| q_id | Queue position as the grid operator writes it |
| phase | SIS = PJM serial-queue System Impact Study; PH1/PH2/PH3 = PJM transition-cycle phase; FS = SPP Facility Study |
| study_date | Report date or release date |
| total_cost | Total cost the study assigns to this project, US dollars as printed (nominal) |
| if_cost | Interconnection facilities part, where the study states it separately |
| nu_cost | Network upgrades part (for SPP: non-shared plus this project's allocation of shared upgrades) |
| total_has_tbd | True if the total also includes amounts "to be determined" (so it's a floor) |
| source_url | The public report the figures were read from |
| cost_page | Page of the cost table in that report (PDF reports) |

Only studies whose line items add up to their stated total, and whose report names the project, are included.

## queue_scores.csv: projects still in a grid operator queue (seven ISOs), scored
| Column | Meaning |
|---|---|
| request_id, iso, q_id | As above |
| project_name, state, county, fips, technology, mw | Project facts from Berkeley Lab |
| request_date | Queue request date (PJM requests re-dated by Berkeley Lab to their transition-cycle entry are given their original window date) |
| score_kind | `p5` = chance of coming online within 5 years of the request (requests from 2021 on); `p_event` = rough chance of eventually coming online (requests already waiting more than 5 years) |
| score | The probability |
| band | Low (< 5%), Medium (5-15%), High (>= 15%) |
| top_factors | The three inputs that moved this project's score most, in plain words |
| typical_years_to_operation | Median years from request to operation among similar projects that came online |
| first_study_cost_per_kw | Cost per kW from the project's first extracted study, if any (shown, not used in the score) |

## backtest.json, backtest_calibration.csv
Time-based backtest: models trained on requests up to 2017, tested on 4,846 requests filed 2018-20 in
the seven ISOs, target = online within 5 years. AUC, Brier score, calibration by risk band, worst band gap.
