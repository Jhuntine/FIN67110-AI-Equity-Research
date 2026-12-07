# Team 7 product manual

The desk helps an absolute-return investor review an earnings release or screen for U.S. spin-offs. The final report includes the source accessions, verified research, and a worksheet. See the [repository README](../README.md#checkpoint-4-quick-start) for installation and commands.

## 1. Ready check

| Date (ET) | Runner | Environment | Commands | Help and barriers | Result |
| --- | --- | --- | --- | --- | --- |
| Dec. 6, 2026 | Joseph Huntine | Fresh clone of `checkpoint4` at `df361fc`. Windows PowerShell, Python 3.12.10 and a new `.venv`. I used my own Purdue GenAI Studio `API_KEY` and `SEC_USER_AGENT` in the local `.env`. | [Exact PowerShell commands](#powershell-commands) | Codex helped locate the branch and local settings, adapt the setup commands, prepare the COST filing packet, and diagnose Windows failures. The `py` launcher was unavailable and Windows Application Control blocked the `uv` Python executable. The Microsoft Store Python worked. | Dependencies installed, `pip check` and CLI help passed, and the page returned HTTP 200 at `127.0.0.1:8080`. Purdue model discovery and a short request passed with `gpt-oss:120b`. The seeker suite passed all 97 tests. The targeted desk suite ran 47 tests with 1 failure and 2 errors. The live COST run failed in the Team stage. |

### PowerShell commands

The first clone used the default `main` branch. Codex ran the setup and checks on my Windows machine from the root of a separate fresh clone of `checkpoint4`, the branch that contains this manual. Codex copied `.env.example` and filled in the two settings from my local files. The web page had no completed saved report when first opened.

```powershell
git clone --branch checkpoint4 https://github.com/hermione0305/FIN67110-AI-Equity-Research.git FIN67110-AI-Equity-Research-checkpoint4
python -m uv venv --python 3.12 --seed .venv
winget install --id 9NCVDN91XZQP --exact --source msstore --accept-package-agreements --accept-source-agreements --disable-interactivity
python3.12.exe -m venv --clear .venv
.venv/Scripts/python.exe --version
.venv/Scripts/python.exe -m pip install -r requirements_lab08.txt
if (!(Test-Path .env)) { Copy-Item .env.example .env }
.venv/Scripts/python.exe desk.py --help
.venv/Scripts/python.exe -m pip check
.venv/Scripts/python.exe lab05_page.py
```

The server ran in a separate PowerShell session for these checks. I used UTF-8 mode for tests and desk runs because an earlier Windows test decoded an em dash incorrectly.

```powershell
(Invoke-WebRequest -UseBasicParsing http://127.0.0.1:8080/).StatusCode
(Invoke-WebRequest -UseBasicParsing http://127.0.0.1:8080/api/latest).StatusCode
.venv/Scripts/python.exe check_purdue.py --list-only
.venv/Scripts/python.exe check_purdue.py
.venv/Scripts/python.exe -X utf8 -B -m unittest -v test_integrated_desk.DeskTests.test_screen_order_local_inputs_one_folder_and_hook_every_output test_integrated_desk.DeskTests.test_offline_replay_rebuilds_identical_report_without_any_network
.venv/Scripts/python.exe -X utf8 -B -m unittest -v test_reviewed_worksheet test_saved_registry_screen test_integrated_desk.DeskTests test_integrated_desk.IntegrationBoundaryTests test_closing_price test_lab09_quarterly_saved
.venv/Scripts/python.exe -X utf8 -B spinoff_seeker/run_tests.py
```

The offline replay fixture passed. Two desk tests reported `[WinError 5]` when renaming a `SCREEN_…` run directory during ticker selection. One web test expected a Unix-style `/desk.py` suffix on a Windows path. An offline replay of an older saved Microsoft report stopped in the Team stage when the verifier could not reuse the saved semantic responses.

```powershell
$p = 'C:\Users\josep\orca\Financial-Analysis\Checkpoint 3\FIN67110-AI-Equity-Research-lab08-team-share\runs\live\MSFT_2026-11-22_14-32-40_879763-0500_17f05cb9f6'
.venv/Scripts/python.exe -X utf8 -u -B desk.py --replay $p
```

For COST, I reused saved filing documents and company facts, retrieved the three filing indexes from EDGAR using my `SEC_USER_AGENT`, and built a checksum manifest for seven filing documents. The closing-price attempt stopped at Inputs because Windows Application Control blocked pandas from loading its `tzconversion` extension. I retried without a price.

```powershell
.venv/Scripts/python.exe sec_reuse.py sec_inputs/COST
.venv/Scripts/python.exe -X utf8 -u -B desk.py COST --mode annual --price-cutoff 2026-09-24T16:17:37-04:00 --price-calendar NASDAQ
.venv/Scripts/python.exe -X utf8 -u -B desk.py COST --mode annual
```

The retry exited with code 1. Purdue returned `finish_reason=length` on the Research Analyst repair. The Verifier completed semantic checks in 15 batch attempts and recorded 48 unresolved numbers out of 146. The run saved its draft and audit in `runs/live/COST_2026-12-06_20-43-19_106111-0500_b1fcf14aa3/`. It stopped before producing a final report or worksheet.

## Desk stages

| Stage | What it does | Evidence to inspect |
| --- | --- | --- |
| SEC input | Selects filings from prepared local issuer data and reuses checksum-validated local documents. Missing SEC inputs stop the run. The optional market-price lookup can save a dated unadjusted closing-price receipt. | `sec_cache/index.json`, `team/selected_filings.json` |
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

Both screens use the same saved registry, as of November 12, 2026, and the same August 14, 2026 start date. The registry contained 3,537 candidates. Two names reached factor scoring, and both lacked the necessary market-cap, insider ownership and incentive inputs. Removing market cap did not produce an eligible name. The other factor points stayed the same, with no verified nonzero retained points in this cohort. Ranking sensitivity will need a cohort with supported factor inputs. [Saved comparison](../checkpoint_evidence/checkpoint4/spinoff-sensitivity.json)

Shashank also checked a separate three-name snapshot as of November 22 using
evidence retrieved December 2. Vylor and MSG Rangers kept 20 equity-award points
each in both runs. Both remained unranked due to missing inputs. The later
retrieval date limits point-in-time interpretation. [Source review](https://github.com/shashankgopalakrishnan-dotcom/Equity-Analyst-Project/blob/2168930fe46ccb219dc1aa1fab7bbf0f9a5bdea3/WEEK_7/spinoff_review/UPDATED_SOURCE_REVIEW.md)
and [comparison](https://github.com/shashankgopalakrishnan-dotcom/Equity-Analyst-Project/blob/2168930fe46ccb219dc1aa1fab7bbf0f9a5bdea3/WEEK_7/spinoff_review/updated_comparison.json).

## Runs and limits

| Run | Evidence | Scope |
| --- | --- | --- |
| Alphabet and Microsoft | [Joseph's reports and comparisons](https://github.com/Jhuntine/Financial-Analysis/blob/00b65aaa9387a82e80ad64a8bba830fd1605a5cb/Checkpoint%203/Completed_Worksheets_2026-11-22/README.md) | Earlier offline replay with saved team inputs. Joseph used Windows. |
| Analog Devices (ADI), Nov. 24 | [Week 6 live report](../runs/live/ADI_2026-11-24_12-37-52_083862-0500_a5ba5da0f8/final_report.md) and [audit worksheet](../checkpoint_evidence/checkpoint4/ADI_HUMAN_AUDIT_WORKSHEET.md) | Checkpoint 3 historical case. The worksheet was written after EDGAR accepted the earnings filing, and the report was committed before the regular market close. The `practice / after` worksheet is excluded from pre-release hit-rate scoring. Independent human review is pending. |
| Kroger (KR), Dec. 3 | [Original GitHub report](https://github.com/shashankgopalakrishnan-dotcom/Equity-Analyst-Project/blob/bc0680d230e03282f5be2c1f3d556e8ce7452bd4/WEEK_7/runs/live/KR_2026-12-03_10-33-46_460344-0500_fa2c4db9f6/final_report.md), [team copy](../checkpoint_evidence/checkpoint4/kroger/final_report.md), and [worksheet](../checkpoint_evidence/checkpoint4/kroger/worksheet/worksheet.md) | Passed 23/23 numeric checks on Shashank's patched clone. EDGAR accepted the 8-K at 7:04:21 a.m. ET. Shashank recorded the push to his branch at 10:45:25 a.m. ET, 3h 41m 4s after acceptance. The worksheet has no supported per-share value or dated receipt for the input price. |

Keep provider exports in the locally authorized data location. A clean clone does not carry licensed market data or private credentials. A new analysis uses a prepared local SEC packet. The desk identifies any missing required filing without issuing an SEC request. Keep the data date, source, and filing period visible. Results can still depend on source availability, model capacity and latency.

### Local desk integration check

| Date (ET) | Runner | Environment | Setup help | Result |
| --- | --- | --- | --- | --- |
| Dec. 6, 2026 | Hermione Jiang | macOS, Python 3.12.4, existing virtual environment and Checkpoint 4 worktree | Codex supplied the test command | Both tests passed. Terminal reported `Ran 2 tests in 0.103s` and `OK`. |

From the Checkpoint 4 project root, Hermione ran:

```bash
CREWAI_STORAGE_DIR="$(mktemp -d)" \
CREWAI_DISABLE_TELEMETRY=true \
"$HOME/FIN67110/.venv/bin/python" -B -m unittest -v \
  test_integrated_desk.DeskTests.test_screen_order_local_inputs_one_folder_and_hook_every_output \
  test_integrated_desk.DeskTests.test_offline_replay_rebuilds_identical_report_without_any_network
```

The first test exercised the integrated stage order, report assembly, and output
checks with test inputs. The second rebuilt an identical fixture report offline.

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
environment. The team member reported no qualifying final report
or worksheet published for these attempts. The stated CPRT and CTRN
24-hour cutoffs were December 2 at 6:30:40 a.m. and 7:00:06 a.m. ET,
respectively.

### Later attempts and handoff

Shashank's [earlier dated handoff](https://github.com/shashankgopalakrishnan-dotcom/Equity-Analyst-Project/blob/2168930fe46ccb219dc1aa1fab7bbf0f9a5bdea3/WEEK_7/RESTART_HERE_CHECKPOINT4.md) records the unresolved attempts before the successful Kroger run. It also records a late Marvell attempt, a Cracker Barrel
attempt that still needed review, and a new clean virtual-environment check
where a patched run received Purdue HTTP 500. See the [December 3 handoff](https://github.com/shashankgopalakrishnan-dotcom/Equity-Analyst-Project/blob/1466933f4fe44d1b8647e9f255976bc9900c0110/WEEK_7/RESTART_HERE_CHECKPOINT4.md) for the subsequent Kroger results.

The [revised product manual draft](https://github.com/shashankgopalakrishnan-dotcom/Equity-Analyst-Project/blob/2168930fe46ccb219dc1aa1fab7bbf0f9a5bdea3/WEEK_7/CHECKPOINT_4_PRODUCT_MANUAL_REVISED_DRAFT.md)
has the supporting tables. The team branch integrated Shashank's Item 7
heading fix and regression test in commit `9ce0fa7`. [Original Item 7 patch](https://github.com/shashankgopalakrishnan-dotcom/Equity-Analyst-Project/blob/2168930fe46ccb219dc1aa1fab7bbf0f9a5bdea3/WEEK_7/team_desk_item_heading_fix.patch).

Shashank's successful Kroger run used a patched clone based on `aa200e5` and
his local key. That patch overlaps the team's later filing parser and context
changes. Integration of the Kroger patch and an independent clean-clone run of
the team snapshot remain open. [Kroger patch review notes](https://github.com/shashankgopalakrishnan-dotcom/Equity-Analyst-Project/blob/1466933f4fe44d1b8647e9f255976bc9900c0110/WEEK_7/TEAM_DESK_KROGER_PATCH_NOTES.md).
