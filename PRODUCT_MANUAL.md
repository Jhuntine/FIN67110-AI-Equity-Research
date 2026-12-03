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

Shashank also checked a separate three-name snapshot as of November 22 using
evidence retrieved December 2. Vylor and MSG Rangers kept 20 equity-award points
each in both runs. Both remained unranked due to missing inputs. The later
retrieval date limits point-in-time interpretation. [Source review](https://github.com/shashankgopalakrishnan-dotcom/Equity-Analyst-Project/blob/2168930fe46ccb219dc1aa1fab7bbf0f9a5bdea3/WEEK_7/spinoff_review/UPDATED_SOURCE_REVIEW.md)
and [comparison](https://github.com/shashankgopalakrishnan-dotcom/Equity-Analyst-Project/blob/2168930fe46ccb219dc1aa1fab7bbf0f9a5bdea3/WEEK_7/spinoff_review/updated_comparison.json).

## Runs and limits

| Run | Evidence | Scope |
| --- | --- | --- |
| Alphabet and Microsoft | [Joseph's reports and comparisons](https://github.com/Jhuntine/Financial-Analysis/blob/00b65aaa9387a82e80ad64a8bba830fd1605a5cb/Checkpoint%203/Completed_Worksheets_2026-11-22/README.md) | Earlier offline replay with saved team inputs. Joseph used Windows. |
| Analog Devices | [Published report](https://github.com/hermione0305/FIN67110-AI-Equity-Research/blob/a38efecb3853904368f79cc8d12e190d39c9c861/runs/live/ADI_2026-11-24_12-37-52_083862-0500_a5ba5da0f8/final_report.md) | Prior-week report ran on macOS, passed the final hook, and was committed 5h 36m 54s after EDGAR accepted the 8-K. The worksheet is labeled practice/after. |
| This week's report | [December 1 live-run attempts](#december-1-live-run-attempts) | The team member reported three attempted filings and no passing final report or worksheet. |

Keep provider exports in the locally authorized data location. A clean clone does not carry licensed market data or private credentials. A production demo can reuse saved SEC evidence and request missing records. Keep the data date, source, and filing period visible. Results can still depend on source availability, model capacity and latency.

## December 1 live-run attempts

Team member's status update for branch `checkpoint4-progress-20261201`. The
team member reported using Purdue GenAI's `gpt-oss:120b` with the evidence and
verification safeguards enabled.

| Ticker | Result |
| --- | --- |
| CPRT | Item 7 lookup failed on the first attempt. The team member reports a locally tested heading fix. The next attempt exceeded the Research Analyst's context budget. |
| VSTS | The Research Analyst's initial evidence packet exceeded the context budget. |
| CTRN | The initial Research Analyst request ran. The repair request exceeded the context budget, and the Verifier recorded 112 unresolved numeric claims. |

The team member reports 72 passing offline tests on that branch, including the
Item 7 regression, and a clean-clone CLI/UI help check using an existing
environment. The ADI human-audit worksheet is prepared and awaits human
review and sign-off. The team member reported no qualifying final report
or worksheet published for these attempts. The stated CPRT and CTRN
24-hour cutoffs were December 2 at 6:30:40 a.m. and 7:00:06 a.m. ET,
respectively.

### Later attempts and handoff

Shashank's [dated handoff](https://github.com/shashankgopalakrishnan-dotcom/Equity-Analyst-Project/blob/2168930fe46ccb219dc1aa1fab7bbf0f9a5bdea3/WEEK_7/RESTART_HERE_CHECKPOINT4.md) reports no committed
passing live report. It also records a late Marvell attempt, a Cracker Barrel
attempt that still needed review, and a new clean virtual-environment check
where a patched run received Purdue HTTP 500. The newest attempts in that
record were in progress. The workshop notes must use the final run status and
actual push time if those attempts are subsequently completed.

The [revised product manual draft](https://github.com/shashankgopalakrishnan-dotcom/Equity-Analyst-Project/blob/2168930fe46ccb219dc1aa1fab7bbf0f9a5bdea3/WEEK_7/CHECKPOINT_4_PRODUCT_MANUAL_REVISED_DRAFT.md)
has the supporting tables. This branch includes the Item 7 heading fix and
its regression test. [Original patch](https://github.com/shashankgopalakrishnan-dotcom/Equity-Analyst-Project/blob/2168930fe46ccb219dc1aa1fab7bbf0f9a5bdea3/WEEK_7/team_desk_item_heading_fix.patch).
