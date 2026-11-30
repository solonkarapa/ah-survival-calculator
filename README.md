# Severe AH 3-month survival calculator

A web calculator for original and recalibrated 3-month survival in severe alcohol-associated hepatitis, based on the CLIF-C ACLF, Lille (day 7) and MELD scores.

It implements the scores and the intercept–slope recalibration described in:

> Karapanagiotis S, et al. Model updating and external validation of prognostication scores for 3-month survival in severe alcohol-associated hepatitis. *Communications Medicine* (in revision).

**For research and educational use only. This tool is not a medical device and must not be used to make clinical decisions.**

## Use

Open `index.html` in any web browser, or use the hosted version (link to be added). All calculations run in the browser; no data are sent or stored anywhere except, optionally, the user's own browser.

## Scores

| Score | Original 3-month survival | Recalibration (intercept, slope) |
| --- | --- | --- |
| CLIF-C ACLF | exp(−0.0079 × exp(0.0869 × CLIF-C ACLF)) | 6.83, −0.12 |
| Lille (day 7) | 1 / (1 + exp(−R)) | 1.04, 0.35 |
| MELD-Na | MELD1: 0.707^exp(0.1 × MELD − 1.127); MELD2: 0.98465^exp(0.1635 × (MELD − 10)) | 3.72, −0.13 |

Recalibrated 3-month survival = 1 / (1 + exp(−(intercept + slope × original score))), with the coefficients estimated in the STOPAH trial (Supplementary Table S2). For Lille, the original score is the linear predictor R.

The CLIF-C ACLF score is calculated as in the derivation cohort (STOPAH), where renal replacement therapy, vasopressor use and oxygenation were not recorded: the kidney sub-score uses creatinine only, the circulatory sub-score uses mean arterial pressure only (at most 2), and the respiratory sub-score is set to 3 for all patients.

## Validation

The score calculations were checked against the R analysis code for all STOPAH patients (MELD n = 1,021, Lille n = 681, CLIF-C ACLF n = 975); results agree to within floating-point rounding.

## Citation

If you use this calculator, please cite the paper above and this repository (DOI to be added).

## Licence

MIT – see `LICENSE`.
