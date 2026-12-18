<img width="1566" height="832" alt="image" src="https://github.com/user-attachments/assets/f45f1acd-6465-4bc4-bd8b-e08447700259" /># Bayesian Ordered Probit Analysis of Liver Cirrhosis Stages

Modeling how four blood biomarkers relate to histological cirrhosis stage (1–4) using a Bayesian ordered probit model in JAGS.

*Course project, STAT8150, Macquarie University. Author is not a medical expert; results describe statistical associations in a historical dataset, not clinical guidance.*

## Summary

- **Model:** Ordered probit (latent severity scale with 3 cutpoints), fitted in JAGS via `rjags`.
- **Predictors:** Albumin, Copper, Platelets, Prothrombin Time (standardized).
- **Data:** Mayo Clinic liver cirrhosis dataset (1974–1984), 412 patients with a recorded stage. Source: [add link]. The data file is not included in this repository.
- **Questions:** (1) Which biomarker is associated most strongly with each stage transition? (2) How do biomarker changes shift Stage 4 probability? (3) How well does the model classify Stage 3 and 4 patients?

## Method

- **Missing values:** Copper (102), Platelets (11) and Prothrombin Time (2) were imputed inside the JAGS model by giving each predictor a normal distribution with its own mean and precision.
- **Priors:** Weakly informative normal priors on coefficients and cutpoints (`dnorm(0, 0.001)`) and vague gamma priors on precisions, chosen because the author has no clinical prior knowledge. Cutpoints are kept ordered with `sort()`.
- **Sampling:** 3 chains, 1,000 adaptation steps, 2,000 burn-in, 5,000 retained iterations per chain.
- **Convergence:** Trace plots, Gelman–Rubin R-hat and effective sample size.
- **Variable screening:** Candidate predictors were ranked by Spearman correlation with stage on the full dataset before the final four were chosen.

## Results

**Coefficients.** The 95% credible intervals for all four biomarkers exclude zero. Albumin and Platelets are negatively associated with stage; Copper and Prothrombin Time are positively associated.

**Largest contributor per stage transition** (heuristic: |coefficient × stage-mean of standardized predictor|, normalized to 100%):

| Transition | Largest contributor | Approx. share |
|---|---|---|
| Stage 1 → 2 | Albumin | ~41% |
| Stage 2 → 3 | Copper | ~34% |
| Stage 3 → 4 | Albumin | ~46% |

This is a descriptive summary, not a formal importance measure.

**Approximate turning points** (read from predicted-probability curves with the other predictors held at their means, where Stage 4 overtakes Stage 3): Albumin < ~3.3 g/dL, Copper > ~150 µg/dL, Platelets < ~200 ×10³/µL, Prothrombin Time > ~12.5 s.

**Classification (evaluated on the training data, no hold-out set):**

- Overall accuracy: 48.5%.
- Recall: Stage 3 = 68% (106/155), Stage 4 = 56% (81/144).
- 284 of 299 (about 95%) Stage 3–4 patients were classified as Stage 3 or 4; the other 15 were classified as Stage 2, and none as Stage 1.
- The model never outputs Stage 1, so Stage 1 recall is 0/21. It also over-flags: 98 of 113 Stage 1–2 patients were classified as Stage 3 or 4.

The model therefore leans toward over-diagnosis rather than missing advanced disease, but it separates early stages poorly.

## Limitations

- Performance is in-sample; no train/test split or cross-validation was used, so accuracy is likely optimistic.
- Predictions use posterior-mean parameters, which discards posterior uncertainty. Missing values at prediction time are filled with the mean, which differs from the imputation inside the JAGS model.
- Predictor screening used the same data as model fitting.
- Findings are associations, not causal effects. Turning points are read visually from curves and have no uncertainty estimates.
- Adjacent stages overlap heavily, and the four biomarkers alone do not capture individual variation.

## Next Steps

- Hold-out or cross-validated evaluation, with ordinal-aware metrics.
- Posterior predictive classification that propagates uncertainty.
- Compare with a frequentist ordinal logistic model as a baseline.
- Add further covariates (e.g., bilirubin, age).

## Reproducing

- Requirements: R, [JAGS](https://mcmc-jags.sourceforge.io/), and the R packages `rjags`, `coda`, `car`, `ggplot2`, `dplyr`, `tidyr`, `patchwork`, `gridExtra`, `knitr`, `ggthemes`.
- Place `cirrhosis.csv` in the project folder and render `Liver_Cirrhosis_Analysis_R.qmd` with Quarto.
- A slide summary is in `Liver_Cirrhosis_Analysis_Summary.pptx`.
