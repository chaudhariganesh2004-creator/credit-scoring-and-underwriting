# Credit scoring and underwriting

Compare three classifiers on German Credit data and apply example underwriting thresholds to random forest scores.

[View notebook](credit-scoring.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/chaudhariganesh2004-creator/credit-scoring-and-underwriting/blob/main/credit-scoring.ipynb)

## Underwriting decisions

This notebook trains three classifiers on [IBM’s German Credit data](https://github.com/IBM/predict-credit-risk-with-jupyter-on-cloud-pak-for-data/blob/main/data/german_credit_data.csv). It applies two classroom thresholds to the random forest scores. The saved run assigned 1,500 test records as follows.

| Model score | Example decision | Records |
| --- | --- | ---: |
| Below 0.30 | Standard rate | 817 |
| 0.30 to below 0.50 | Higher rate or lower limit | 322 |
| 0.50 and above | Reject or review manually | 361 |

These thresholds illustrate how a model score changes a decision. They have no policy approval or calibration for real lending.

![Applicant counts by example underwriting decision](assets/results.png)

## Get started

Open the notebook in Colab with internet access and run the cells in order. For a local run, use a fresh Python environment.

```bash
git clone https://github.com/chaudhariganesh2004-creator/credit-scoring-and-underwriting.git
cd credit-scoring-and-underwriting
python -m pip install -r requirements.txt
python -m jupyterlab credit-scoring.ipynb
```

---

MBA FinTech · GTU FT 08 · Educational exercise
