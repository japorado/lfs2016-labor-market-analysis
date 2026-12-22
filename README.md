# Labor Force Survey 2016: Predicting Employment Status

A machine learning course project on the Philippine Statistics Authority's **Labor Force Survey (LFS), April 2016 Public Use File**. It explores the survey data, then trains three models to predict whether a person is employed, unemployed, or not in the labor force.

> **Read this first.** The models score up to 99% accuracy, but that number is misleading. Some of the inputs reveal the answer (data leakage). See [Why the scores are too good](#why-the-scores-are-too-good).

## At a glance

| | |
|---|---|
| **Question** | Can survey answers predict a person's employment status? |
| **Data** | 180,862 people and 50 columns in the raw file; 92,058 people aged 15–65 after cleaning |
| **Target** | `PUFNEWEMPSTAT`: 1 = Employed, 2 = Unemployed, 3 = Not in the Labor Force |
| **Models** | Multinomial logistic regression, XGBoost, Categorical Naive Bayes |
| **Setup** | 60/20/20 stratified split, random search tuned on macro F1 |
| **Main lesson** | A near-perfect score on survey data is a reason to look for leakage |

After cleaning, 59.6% of the sample is employed, 37.1% is not in the labor force and 3.3% is unemployed.

## Results

Test set scores, as printed in the notebook. Macro F1 gives each of the three classes equal weight, so it is more useful here than accuracy.

**Run 1: all selected features** (92,058 people; 18,412 in the test set)

| Model | Accuracy | Macro F1 | Unemployed: precision | Unemployed: recall |
|---|---|---|---|---|
| Always predict "employed" | 60% | 0.25 | n/a | 0.00 |
| Logistic regression | 98% | 0.93 | 0.76 | 0.89 |
| XGBoost | 99% | 0.93 | 0.72 | 0.96 |
| Categorical Naive Bayes | 94% | 0.71 | 0.30 | 0.20 |

**Run 2: after removing region and province** (52,960 people; 10,592 in the test set)

| Model | Accuracy | Macro F1 | Unemployed: precision | Unemployed: recall |
|---|---|---|---|---|
| Always predict "employed" | 54% | 0.23 | n/a | 0.00 |
| Logistic regression (also without the job columns) | 75% | 0.77 | 0.66 | 1.00 |
| XGBoost | 99% | 0.94 | 0.79 | 0.89 |
| Categorical Naive Bayes | 95% | 0.66 | 0.45 | 0.02 |

The two runs use different groups of people, so do not compare them directly. See [Known problems](#known-problems).

## Why the scores are too good

The survey only asks some questions to some people. If you have a job, you are asked about your occupation. If you do not, you are asked whether you are looking for one. Whether an answer is blank can therefore reveal the person's status.

- **Job columns.** Occupation, industry, nature of employment and class of worker are blank for exactly 37,178 people. That is the number of people who are unemployed (3,030) plus those not in the labor force (34,148).
- **Job-search columns.** The notebook adds flags for whether questions such as "available for work?" were answered. Those questions are only asked to people without a job.

The project removed the most obvious columns ("did you work last week?", "did you have a job?", "did you look for work?") but kept the ones above. In run 2, logistic regression no longer used the four job columns, and its accuracy fell from 98% to 75%. Even that score still uses the job-search flags.

**No leak-free score has been measured yet.** An honest version would use only facts that everyone was asked about, such as age, sex, education, marital status, household and location. Its scores should be much lower.

## What the data shows

These are counts from the cleaned sample. They are not weighted, so they do not describe the whole Philippine population.

- **Sex:** about 75% of men in the sample are employed, compared with about 43% of women. Most of the gap is women who are not in the labor force.
- **Age:** people aged 15–19 are mostly not in the labor force. From 20–24 up, the employed are the largest group in every age band.
- **Unemployed is the hardest class.** It is only 3.3% of the sample, and it is mostly confused with "not in the labor force".

![Age distribution by employment status](figures/age_distribution_by_employment.png)

![PCA projection by employment status](figures/pca_projection.png)

The clean gaps in the PCA chart are another sign of leakage.

## Known problems

These need the raw data and a rerun, so they are **not fixed yet**:

1. **Leakage**, as described above.
2. **Technical and college graduates are missing.** The education filter treats degree codes 501–589 and 601–689 as invalid, although the PSA dictionary defines them. "College" in the charts means people who started college without a degree.
3. **Run 2 uses a different group.** It also drops people whose highest grade is elementary graduate or high school graduate, and it does not apply the 15–65 age filter.
4. **No survey weights.** National estimates would need `PUFPWGTFIN`.
5. **Old data.** The survey is from April 2016.

## Next steps

- Fix the education filter and rerun with leak-free features only
- Compare that model with the "always employed" baseline
- Check which features matter, using SHAP or permutation importance
- Use the survey weights for the descriptive charts

## Run it yourself

The dataset is not in this repository. Request it from the Philippine Statistics Authority and save it as `data/raw/LFS_PUF_April_2016.csv`.

```bash
git clone https://github.com/japorado/lfs2016-labor-market-analysis.git
cd lfs2016-labor-market-analysis
pip install -r requirements.txt
jupyter notebook notebooks/labor-force-survey-analysis.ipynb
```

## Files

```
├── data/
│   ├── raw/README.md                         where to put the dataset
│   └── metadata/lfs_dictionary.xlsx          PSA column names and codes
├── figures/                                  charts saved by the notebook
├── notebooks/labor-force-survey-analysis.ipynb
└── requirements.txt
```

## Changes since the course submission

**December 2026**

- Corrected the class names in the legends of the age and PCA charts. The plotted data did not change.
- Corrected notebook text and tables that did not match the printed results.
- Rewrote this README to report the results, the leakage and the known problems.
- Added missing packages to `requirements.txt`.

The models were not rerun.

## Contributors

Jonalaine Aporado, Dustin Daniel Jamias and Vince Jefferson Tadeo

The data comes from the Philippine Statistics Authority. The analysis is for academic purposes only.
