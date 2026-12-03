# Team 7 product manual

The desk helps an absolute-return investor review an earnings release or screen for U.S. spin-offs. The final report includes the source accessions, verified research, and a worksheet. See the [README](README.md#checkpoint-4-quick-start) for installation and commands.

| Stage | What it does | Evidence to inspect |
| --- | --- | --- |
| SEC input | Selects filings and stores responses with checksums. Later runs can reuse archived filing responses and refresh issuer metadata. An explicit release cutoff saves a dated unadjusted closing-price receipt. | `sec_cache/index.json`, `team/selected_filings.json` |
| Seeker | Screens spin-offs within 90 calendar days after distribution. Missing evidence can leave a name unranked. | `seeker/screen.json`, `skill/seeker_output.txt` |
| Research Analyst | Uses filing text to explain the business and identify a driver with a cited Insight and a condition for reassessment. | `team/research_analyst.json` |
| Financial Analyst | Uses comparable reporting periods and Python-calculated ratios. | `team/facts.json`, `team/calculations.json` |
| Investment Advisor | Uses the analysts' outputs to explain a view and cite a deciding metric. | `team/investment_advisor.json` |
| Manager and Verifier | Check the five parts, require Insight lines, and check numbers against saved evidence. A failure keeps the run folder for review. | `team/review_final.json`, `team/run_status.json`, `team/verified_report.md` |
| Worksheet and hook | Read the saved team output and check the assembled report. Reviewed worksheet inputs include dated prices and liquidity evidence where available. | `team/worksheet_input.json`, `worksheet/worksheet.md`, `final_report.md` |

## Spin-off screen sensitivity

| Scenario | Market cap | Insider ownership | Equity incentives | Ranked names |
| --- | ---: | ---: | ---: | ---: |
| Baseline | 50 | 30 | 20 | 0 |
| Market-cap weight set to zero | 0 | 30 | 20 | 0 |

Both screens use the same saved registry, as of November 12, 2026, and the same August 14, 2026 start date. The registry contained 3,537 candidates. Two names reached factor scoring, and both lacked the necessary market-cap, insider ownership and incentive inputs. Removing market cap did not produce an eligible name. The other factor points stayed the same, with no verified nonzero retained points in this cohort. Ranking sensitivity will need a cohort with supported factor inputs. [Saved comparison](checkpoint_evidence/checkpoint4/spinoff-sensitivity.json)

## Runs and limits

| Run | Evidence | Scope |
| --- | --- | --- |
| Alphabet and Microsoft | [Joseph's reports and comparisons](https://github.com/Jhuntine/Financial-Analysis/blob/00b65aaa9387a82e80ad64a8bba830fd1605a5cb/Checkpoint%203/Completed_Worksheets_2026-11-22/README.md) | Earlier offline replay with saved team inputs. Joseph used Windows. |
| Analog Devices | [Published report](https://github.com/hermione0305/FIN67110-AI-Equity-Research/blob/a38efecb3853904368f79cc8d12e190d39c9c861/runs/live/ADI_2026-11-24_12-37-52_083862-0500_a5ba5da0f8/final_report.md) | Prior-week report ran on macOS, passed the final hook, and was committed 5h 36m 54s after EDGAR accepted the 8-K. The worksheet is labeled practice/after. |
| This week's report | Team member's report permalink pending insertion | Record the EDGAR acceptance and publication time before reporting the interval. |

Keep provider exports in the locally authorized data location. A clean clone does not carry licensed market data or private credentials. A production demo can reuse saved SEC evidence and request missing records. Keep the data date, source, and filing period visible. Results can still depend on source availability, model capacity and latency.
