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
