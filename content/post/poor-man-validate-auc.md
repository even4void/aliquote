---
title: "Poor man model performance correction"
date: 2026-12-23T10:35:19+01:00
draft: false
tags: ["python", "statistics"]
categories: ["2026"]
---

In my biostats project I deliberately skipped the `rms::validate` part of the
logistic regression model. This procedure relies on [optimism bootstrap][1] to
correct the apparent performance of the original model fit (e.g., OLS or
logistic regression). There are many other goodies in this procedure, including
the case of backward elimination for variable selection, using penalized models
or clustered data, etc. See this Cross Validated [thread][2] for further
discussion.

Fitting a logistic regression model in Python is quite easy thanks to the
[statsmodels][3] module, and it is not difficult to implement bootstrap
resampling. Let's fire up a small uv project (`uv init --no-package`), add the
following dependencies: `rdatasets`, `numpy`, `pandas`, `statsmodels`,
`scikit-learn`.

The base model is defined as follows:

```python
import numpy as np
import pandas as pd
import statsmodels.api as sm
from rdatasets import data
from sklearn.metrics import roc_auc_score
from statsmodels.formula.api import glm

birthwt = data("MASS", "birthwt").iloc[:, 1:]

birthwt["lwt"] = birthwt["lwt"] * 0.45
birthwt["race"] = pd.Categorical(
    birthwt["race"].map({1: "white", 2: "black", 3: "other"}),
    categories=["white", "black", "other"],
)
birthwt["smoke"] = pd.Categorical(
    birthwt["smoke"].map({0: "non-smoker", 1: "smoker"}),
    categories=["non-smoker", "smoker"],
)
birthwt.loc[birthwt["ftv"] > 2, "ftv"] = 2
birthwt["lowc"] = pd.Categorical(birthwt["low"])

fm = "low ~ lwt + race + smoke + ui"
m = glm(fm, data=birthwt, family=sm.families.Binomial()).fit()
print(m.summary())
```

Next, we want to sample with replacements and refit the same model, say, 200
times:

```python
rng = np.random.default_rng(42)
orig_auc = roc_auc_score(birthwt["low"], m.predict(birthwt))
optimisms = []

for _ in range(200):
    boot_idx = rng.choice(len(birthwt), size=len(birthwt), replace=True)
    boot_df = birthwt.iloc[boot_idx]
    try:
        m_boot = glm(fm, data=boot_df, family=sm.families.Binomial()).fit()
        auc_boot = roc_auc_score(boot_df["low"], m_boot.predict(boot_df))
        auc_orig = roc_auc_score(birthwt["low"], m_boot.predict(birthwt))
        optimisms.append(auc_boot - auc_orig)
    except ValueError:
        pass

corr_auc = orig_auc - np.mean(optimisms)
print(f"Apparent AUC: {orig_auc:.4f} (Dxy: {2 * orig_auc - 1:.4f})")
print(f"Optimism-corrected AUC: {corr_auc:.4f} (Dxy: {2 * corr_auc - 1:.4f})")
```

If you're not a big fan of AUC-based metrics, you can just look at Somers' rank
correlation between predicted probabilities and outcomes (`Dxy`). Here are the
results I got:

```shell
validate master? py:3.13 (validate) 18s
» uv run test.py
                 Generalized Linear Model Regression Results
==============================================================================
Dep. Variable:                    low   No. Observations:                  189
Model:                            GLM   Df Residuals:                      183
Model Family:                Binomial   Df Model:                            5
Link Function:                  Logit   Scale:                          1.0000
Method:                          IRLS   Log-Likelihood:                -105.96
Date:                Wed, 23 Dec 2026   Deviance:                       211.91
Time:                        10:29:39   Pearson chi2:                     181.
No. Iterations:                     4   Pseudo R-squ. (CS):             0.1134
Covariance Type:            nonrobust
===================================================================================
                      coef    std err          z      P>|z|      [0.025      0.975]
-----------------------------------------------------------------------------------
Intercept          -0.3866      0.898     -0.431      0.667      -2.146       1.373
race[T.black]       1.3104      0.510      2.571      0.010       0.311       2.309
race[T.other]       0.9557      0.417      2.290      0.022       0.138       1.774
smoke[T.smoker]     1.0292      0.382      2.694      0.007       0.280       1.778
lwt                -0.0266      0.014     -1.890      0.059      -0.054       0.001
ui                  0.7785      0.439      1.773      0.076      -0.082       1.639
===================================================================================
Apparent AUC: 0.7025 (Dxy: 0.4050)
Optimism-corrected AUC: 0.6680 (Dxy: 0.3360)
```

For reference, with R I got an original `Dxy=0.4039` and a corrected
`Dxy=0.3404`.

{{% music %}}Warhaus • *Love's A Stranger*{{% /music %}}

[1]: https://search.r-project.org/CRAN/refmans/rms/html/validate.lrm.html
[2]: https://stats.stackexchange.com/q/561922
[3]: https://www.statsmodels.org/stable/index.html
