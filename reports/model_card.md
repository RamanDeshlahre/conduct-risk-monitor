# Model card: complaint uphold likelihood

## Purpose
Rank incoming complaints by how likely an ombudsman is to uphold them, so a second-line team
can review the riskiest cases first. It supports human judgement and is not an automated decision.

## Data
Financial Ombudsman Service published final decisions.
Decisions dated: train 2026-06-01 to 2026-07-31 (6,311 decisions), validation 2026-08-01 to 2026-08-19 (1,686),
test 2026-08-20 to 2026-09-25 (2,506).

The split is by time (by decision date: oldest 60% train, next 15% validation, newest 25% test, because the decisions span only 4 calendar months and the month-based split needs 12), so every test decision post-dates everything the model learned from.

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
| baseline_base_rate | 0.5 | 0.2486 | 0.0 | 0.0 | 0.0 | 0.2072 |
| baseline_firm_sector_theme | 0.6406 | 0.3544 | 0.3127 | 0.6886 | 0.4301 | 0.4223 |
| text_logistic_regression | 0.6536 | 0.3771 | 0.3404 | 0.6196 | 0.4394 | 0.4821 |
| text_xgboost | 0.6376 | 0.3705 | 0.3075 | 0.695 | 0.4264 | 0.4422 |

Best model: **text_logistic_regression**. The base uphold rate in the test period is 24.9%.
Reviewing the top 10% of scored cases finds upheld complaints at 48.2%,
which is 1.9 times the base rate. The firm, sector and theme baseline reaches 0.3544 PR-AUC,
so the text adds +0.023.

## What drives the score
From the text logistic regression's coefficients (the most readable of the models, even when another scores higher).

Terms that raise it: car, property, quality, information, isa, supplied, general insurance, loss, alphera, car supplied, incorrect information, caused, service, complains service, complains provided.

Terms that lower it: unfairly, decision, says, complains insurance, says lost, life, disclose, money says, essence, protect, unfairly unreasonably, commission, complaint essence, amended, medical insurance.

## Limitations
Published decisions are cases that reached a final ombudsman decision, so they over-represent disputed
complaints and don't reflect every complaint a firm handles. Outcomes reflect the ombudsman's approach at
the time, which shifts with regulation (for example the 2024 APP scam reimbursement rules), so the model needs
retraining as policy moves. Firm rates penalise firms with past problems, so scores should never be used to
judge an individual customer, only to order a review queue.
