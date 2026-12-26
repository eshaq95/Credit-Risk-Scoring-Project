# Credit risk scorecards

Which loan applicants are likely not to repay? I built four scorecards on the German Credit data, which covers 1,000 applicants. Of these, 300 were bad risks.

MSc Data Science and Analytics, Cardiff University · May 2023 · Python (pandas, optbinning, scikit-learn)

## What I found

**The applicant's checking account says a lot about the risk:**

| Checking account | Applicants | Bad risks |
| --- | --- | --- |
| 1: overdrawn | 274 | 49.3% |
| 2: up to 200 DM | 269 | 39.0% |
| 3: 200 DM or more | 63 | 22.2% |
| 4: no checking account | 394 | 11.7% |

**The scorecards are better than guessing, but modest.** An AUC of 0.5 is guessing and 1 is perfect. Linear and logistic regression came out almost the same:

| Applicants | Model | AUC | Gini | KS |
| --- | --- | --- | --- | --- |
| Account 1 or 2 | Linear regression | 0.634 | 0.269 | 0.229 |
| Account 1 or 2 | Logistic regression | 0.629 | 0.258 | 0.228 |
| Account 3 or 4 | Linear regression | 0.645 | 0.290 | 0.325 |
| Account 3 or 4 | Logistic regression | 0.645 | 0.289 | 0.314 |

<img src="images/roc-curves.png" width="640" alt="ROC curves for the two groups of applicants. In both, the linear and logistic regression curves run close together, a little above the diagonal line for guessing.">

*ROC curves on the validation data. The dashed line is guessing.*

The scores for accounts 3 and 4 are less certain, because their validation data has only 14 bad risks.

## How I did it

1. Split the applicants into two groups by checking account: 1 or 2, and 3 or 4.
2. Checked the data for outliers, then split each group into 70% training and 30% validation data with the same share of bad risks.
3. Chose the variables with Information Value and grouped their values with optimal binning.
4. Fitted a linear and a logistic regression for each group, and compared them on AUC, Gini and KS.

## Files

| File | What it is |
| --- | --- |
| [`code/Optimized_Final_Code.ipynb`](code/Optimized_Final_Code.ipynb) | The Jupyter notebook with all the code |
| [`data/GermanCreditData.xlsx`](data/GermanCreditData.xlsx) | The German Credit data |
| [`report/Credit Risk Report.pdf`](report/Credit%20Risk%20Report.pdf) | The full report |

---

An interactive chart of these results is on [my website](https://eshaq95.github.io/portfolio/#credit-risk).
