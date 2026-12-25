# Does model complexity improve five-year mortality prediction in breast cancer?

**Nupur Nagarkatti and Yago Parada.** Course project, STA 9797, Baruch College (CUNY).

Two patients with breast cancer can have tumors of similar size and grade, yet have very
different outcomes. Gene-expression profiles might tell them apart. But measuring
hundreds of genes only helps prediction if they add information beyond what the
clinical record already contains.

Using the public **METABRIC** cohort, we asked:

1. Do **489 gene-expression measurements** improve on logistic regression with **11 clinical variables**?
2. With the same inputs, does a **neural network** rank patients better than a **penalized (lasso) logistic model**?

## Results

All three models use the same 1,312 training patients and the same 436 test patients
(97 deaths). Cutoffs are chosen on training data with a 3:1 cost for a missed death,
and the test set is used once.

| Model | Test AUC (95% CI) | ΔAUC vs. clinical (95% paired bootstrap CI) | Deaths identified (of 97) | False alarms |
|---|---|---|---|---|
| 1. Clinical logistic regression | 0.731 (0.672–0.788) | — | 67 | 118 |
| 2. Clinical + genes, lasso | 0.740 (0.681–0.796) | 0.008 (−0.004 to 0.020) | 67 | 116 |
| 3. Clinical + genes, neural network | 0.746 (0.692–0.798) | 0.015 (−0.032 to 0.063) | 58 | 90 |

- **Neither the genes nor the neural network clearly improved on the clinical model.**
  Both paired intervals include zero. The lasso kept 34 of the 489 genes and gained less than 0.01 in AUC.
- **The highest AUC isn't the safest model.** At its training-selected cutoff, the
  network identified 9 fewer deaths than the clinical model. It traded missed
  deaths for fewer false alarms, so the weighted costs were nearly identical (207 vs. 208).
- **The clinical model is the preferred one:** similar discrimination, good calibration
  (Brier 0.148 vs. 0.173 for a constant prediction) and interpretable odds ratios. For example,
  age over 80 had OR 3.86 and 10 or more positive nodes had OR 6.50.

## Methods in brief

- **Outcome:** death from any cause within 60 months. Patients censored before 5 years were excluded (60 patients).
- **Cohort:** 1,748 complete cases, split 75/25 stratified by outcome (seed 9797). We checked patient IDs to confirm the sets don't overlap.
- **Clinical predictors:**
  - age (4 groups, U-shaped risk)
  - log tumor size
  - positive lymph nodes (0, 1–3, 4–9, 10+)
  - grade, ER, PR, HER2
  - chemotherapy, hormone therapy, radiotherapy and surgery type
- **Excluded predictors:** the Nottingham Prognostic Index (77% explained by its components) and tumor stage (26% missing).
- **Model 2:** lasso with only the genes penalized, and λ chosen by cross-validation.
- **Model 3:** a feed-forward network with ReLU and dropout. It was tuned with the same five folds, with early stopping on an inner split.
- **Uncertainty:** 2,000 paired bootstrap resamples of the test set, shared across all three models.
- **Cutoffs:** out-of-fold training predictions with a 3:1 cost rule. 2:1, 5:1 and Youden cutoffs are shown for reference.

## Files

```
metabric_mortality.ipynb   full analysis in R, with outputs
report.pdf                 written report
```

## Run it

Open the notebook in Google Colab with an R runtime, or in Jupyter with the IRkernel.
The first cell downloads the
[Kaggle copy of METABRIC](https://www.kaggle.com/datasets/raghadalharbi/breast-cancer-gene-expression-profiles-metabric)
with `kagglehub`. The packages used are `dplyr`, `caret`, `pROC`, `glmnet` and `torch`.

## Limitations

- **Single cohort, no external validation.** The exploratory analysis used the full sample.
- **Complete-case analysis.** The 96 excluded patients had a similar death rate (21.9% vs. 22.4%).
- **All-cause mortality** includes deaths that neither tumor features nor genes can predict.
- **Recorded treatments depend on patient characteristics,** so their coefficients aren't causal effects.

## Data

Curtis C, et al. The genomic and transcriptomic architecture of 2,000 breast tumours reveals
novel subgroups. *Nature* 486, 346–352 (2012). Public data via cBioPortal and Kaggle.
