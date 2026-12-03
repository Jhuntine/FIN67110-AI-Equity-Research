# Team 7 · Checkpoint 4

| Deliverable | Location |
| --- | --- |
| Setup, run and demo instructions | [README](README.md#checkpoint-4-quick-start) |
| Product manual and evidence tables | [Product manual](PRODUCT_MANUAL.md) |
| Client recommendation and decision log | [Client decision log](CLIENT_DECISION_LOG.md) |
| Individual contributions | [Team contributions](TEAM_CONTRIBUTIONS.md) |
| Human audit worksheets and role diagnosis | [ADI team report audit](checkpoint_evidence/checkpoint4/ADI_HUMAN_AUDIT_WORKSHEET.md), [Netflix 11-claim audit](checkpoint_evidence/checkpoint4/CLAIM_AUDIT.md) |
| This week's earnings runs | [December 1 attempts](PRODUCT_MANUAL.md#december-1-live-run-attempts). A passing report and a publication timestamp are still pending. |

For Brightspace, submit the repository tree permalink at the reviewed full commit SHA.

## Verification so far

The updated snapshot passed 229 desk unit and integration tests and 97 seeker
tests. The saved-report page backend loaded the prior ADI report from its
completed run folder. The tests include a fabricated growth result that is
four percentage points above the source-based result, an archive checksum
check, and a dated closing-price receipt test. A fresh semantic run for this
snapshot remains open.

## Workshop demo

1. Enter a ticker in the local desk page. Use the instructor's ticker for the live run.
2. Show the SEC accession, a claim with its evidence, and the worksheet below the verified report. A saved report can illustrate these while a new run is in progress. Identify it as saved output.
3. Show the market-cap sensitivity table and explain which missing disclosures prevent the current cohort from ranking.
4. Show where a stage failure is saved. Explain the difference between missing evidence and a verified zero.
