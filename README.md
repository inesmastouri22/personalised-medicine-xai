# Personalised medicine with explainable AI

Can a model estimate a breast cancer patient's risk of dying within 5 years, explain it **for each patient**, and can we trust that explanation?

**Data:** METABRIC, 1,904 real patients. The model uses 1,844 of them, with 9 features: 4 genes, 3 treatments, ER status and age.

> Learning project. Not a medical tool.

## Each patient gets a personal explanation

![Three patients](figures/three_patients.png)

## But are the explanations stable?

I trained the model 30 times on slightly different patients and explained the same test patients again.

![Stability](figures/stability.png)

Only **22%** of the patients keep the same main reason in at least 80% of the runs.

![One patient with uncertainty](figures/patient_uncertainty.png)

## Main results

| Question | Answer |
|---|---|
| How good is the model? | Modest: test AUC 0.69 (0.5 = guessing) |
| Is random forest better than logistic regression? | No, both reach 0.69 |
| Largest effects | Age, PGR, MKI67 |
| Same main reason in 80% or more of the runs | 22% of the patients |
| Main reason changes in more than half of the runs | 35% of the patients |

**Stable does not mean causal.** Chemotherapy always "raises" the predicted risk, because it was given to patients with more aggressive tumours. It does not show that the treatment is harmful.

## A data problem I found

The columns in the file have no names. Many papers list the genes as MKI67, EGFR, PGR, ERBB2, but this order does not fit the values. The order that fits known biology is **EGFR, PGR, ERBB2, MKI67** (see Step 3 in the notebook). With the wrong names, the explanations would be wrong too.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook personalised_medicine_xai.ipynb
```

The notebook downloads the data by itself and runs in a few minutes.

## Limits

- Tumour size, stage and lymph nodes are not in the data
- 60 patients with unknown 5-year outcome were removed
- Deaths may include other causes than breast cancer
- No test on patients from another hospital

## Sources

- Data: Curtis et al. (2012), *Nature*, METABRIC study
- Prepared file: Katzman et al. (2018), [DeepSurv](https://github.com/jaredleekatzman/DeepSurv)
- Gene order: [CoxKAN paper](https://arxiv.org/abs/2409.04290)
- SHAP: Lundberg and Lee (2017)
