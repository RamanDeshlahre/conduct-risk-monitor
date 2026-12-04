# Model card: complaint uphold likelihood

## Purpose
Rank incoming complaints by how likely an ombudsman is to uphold them, so a second-line team
can review the riskiest cases first. It supports human judgement and is not an automated decision.

## Data
Financial Ombudsman Service published final decisions.
Decisions dated: train 2026-06-01 to 2026-08-27 (8,728 decisions), validation 2026-08-28 to 2026-09-18 (2,230),
test 2026-09-19 to 2026-10-20 (3,578).

The split is by time (by decision date: oldest 60% train, next 15% validation, newest 25% test, because the decisions span only 5 calendar months and the month-based split needs 12), so every test decision post-dates everything the model learned from.

**Short history.** These results come from a few weeks of decisions, so they are a first read, not a validated model: the test window is short, seasonal and policy effects are invisible, and the firm rates rest on few decisions per firm. Re-run on 12 months or more before relying on it.


## Features
Text of "The complaint" section only, with any sentence mentioning the investigator, the ombudsman or an
outcome removed. Sector, primary theme and the firm's smoothed historical uphold rate, computed out-of-fold.
Excluded on purpose: "What happened" (it reports the investigator's view), decision length (upheld decisions are longer),
titles such as Mr, Mrs and Miss (a proxy for sex, a protected characteristic) and firm-name words (the firm rate
already carries firm history, and names would otherwise dominate the explanation below).

## Results on the test set
| Model | ROC-AUC | PR-AUC | Precision | Recall | F1 | Precision in top 10% |
|---|---|---|---|---|---|---|
| baseline_base_rate | 0.5 | 0.2457 | 0.0 | 0.0 | 0.0 | 0.2598 |
| baseline_firm_sector_theme | 0.5967 | 0.32 | 0.2889 | 0.686 | 0.4066 | 0.3911 |
| text_logistic_regression | 0.6403 | 0.366 | 0.2967 | 0.7361 | 0.4229 | 0.4413 |
| text_xgboost | 0.6288 | 0.3634 | 0.2989 | 0.7099 | 0.4206 | 0.4246 |

Best model: **text_logistic_regression**. The base uphold rate in the test period is 24.6%.
Reviewing the top 10% of scored cases finds upheld complaints at 44.1%,
which is 1.8 times the base rate. The firm, sector and theme baseline reaches 0.32 PR-AUC,
so the text adds +0.046.

## What drives the score
From the text logistic regression's coefficients (the most readable of the models, even when another scores higher).

Terms that raise it: car, isa, lost falling, resulting, service, handled, quality, loans, property, requested, scam director, declined reimburse, caravan, information, deal.

Terms that lower it: says, unfairly, decision, complains insurance, says lost, life, commission, disclose, accident, checks, complains failed, says didn, misled, entered, treated.

## Limitations
Published decisions are cases that reached a final ombudsman decision, so they over-represent disputed
complaints and don't reflect every complaint a firm handles. Outcomes reflect the ombudsman's approach at
the time, which shifts with regulation (for example the 2024 APP scam reimbursement rules), so the model needs
retraining as policy moves. Firm rates penalise firms with past problems, so scores should never be used to
judge an individual customer, only to order a review queue.
