Name - Marta Andrade e Sousa
Number - 20260664

Run: 20260916_124128
Model: decision_tree  params={'max_depth': 5}
Test size: 0.2  random_state: 42
============================================================

Train accuracy: 0.680
Test accuracy:  0.668
Gap (train - test): +0.012

Run: 20260916_120921
Model: logistic_regression  params={'max_iter': 1000}
Test size: 0.2  random_state: 42
============================================================

Train accuracy: 0.679
Test accuracy:  0.677
Gap (train - test): +0.002


Conclusions:
The logistic regression achieved a slightly higher test accuracy (0.677 vs. 0.668)
However, the logistic regression model demonstrates better generalization and stability, as indicated by its smaller gap between training and test accuracy (+0.002 compared to +0.012 for the decision tree)


# Week 3 - Cleaning pipeline
Model: decision_tree  params={'max_depth': 5}

Train accuracy: 0.683
Test accuracy:  0.680
Gap (train - test): +0.003
----------------------------------------------------------

Model: logistic_regression  params={'max_iter': 1000}

Train accuracy: 0.669
Test accuracy:  0.669
Gap (train - test): -0.000
----------------------------------------------------------

Conclusions:
After applying the cleaning step:
    The decision tree improved its test accuracy (from 0.668 to 0.68) and its gap dropped (from +0.012 to +0.003);
    The logistic regression decreased slightly (from 0.677 to 0.669), with a gap of approximately zero.
As a result, the decision tree now performs slightly better on the test set.

Overall, the main benefit of data cleaning is a more reliable score (the models are now trained on data where each category and value means what it is supposed to mean).

# Week 4 - Preprocessing

Model: logistic_regression  params={'max_iter': 1000}

Train accuracy: 0.678
Test accuracy:  0.674
Gap (train - test): +0.004
-----------------------------------------------------------

Model: dummy  params={}

Train accuracy: 0.549
Test accuracy:  0.550
Gap (train - test): -0.000
-----------------------------------------------------------

Model: decision_tree  params={'max_depth': 5}

Train accuracy: 0.685
Test accuracy:  0.678
Gap (train - test): +0.006
-----------------------------------------------------------

Model: random_forest  params={'n_estimators': 300}

Train accuracy: 0.722
Test accuracy:  0.644
Gap (train - test): +0.078
-----------------------------------------------------------

Conclusions

The results stayed almost the same, with the logistic regression going from 0.669 to 0.674 and the decision tree from 0.68 to 0.678. Both are above the dummy (0.55), which only predicts the most common class, so the models are learning. The random forest did worse (0.644) and had a bigger gap between train and validation (0.078), which suggests it is overfitting.
This week, 20% of the data was set aside as a test set that is not used at all (it will only be used at the end of the project to evaluate the final model). The models were trained on 75% of the remaining data and evaluated on the other 25% (validation), so they learned from fewer people than last weekand were tested on different ones. So, the main improvement this week is a more correct pipeline (no information leaking into the evaluation).

# Week 5 - Cross validation & hyperparameters 

Model: decision_tree  params={'random_state': 42}


Hyperparameters from config.yaml: {'random_state': 42}
Validation  mean = 0.610   std = 0.018

Nested cross-validation (the tuning procedure, estimated honestly):
Validation  mean = 0.672   std = 0.017

Best mean CV score:   0.679  (the maximum over all trials -- optimistic)
optimism = +0.002   -> report the honest one
Best hyperparameters: {'model__max_depth': 6, 'model__min_samples_leaf': 101, 'model__criterion': 'gini'}
-----------------------------------------------------------------------------------------------------------------------
Model: logistic_regression  params={'max_iter': 1000}

Hyperparameters from config.yaml: {'max_iter': 1000}
Validation  mean = 0.672   std = 0.013

Nested cross-validation (the tuning procedure, estimated honestly):
Validation  mean = 0.673   std = 0.016

Best mean CV score:   0.678  (the maximum over all trials -- optimistic)
optimism = +0.002   -> report the honest one
Best hyperparameters: {'model__C': 0.07154217398141553}
--------------------------------------------------------------------------------------------------------------------------
Model: random_forest  params={'n_estimators': 100, 'random_state': 42}

Hyperparameters from config.yaml: {'n_estimators': 100, 'random_state': 42}
Validation  mean = 0.647   std = 0.016

Nested cross-validation (the tuning procedure, estimated honestly):
Validation  mean = 0.679   std = 0.013

Best mean CV score:   0.683  (the maximum over all trials -- optimistic)
optimism = +0.003   -> report the honest one
Best hyperparameters: {'model__n_estimators': 237, 'model__max_depth': 8, 'model__min_samples_leaf': 61, 'model__max_features': 'log2'}
-------------------------------------------------------------------

# Week 6 - Ensembles

| Model | Default: CV mean ± std (gap) | Tuned: nested CV mean ± std (gap) | Tuning score (best trial) | Chosen hyperparameters |
|---|---|---|---|---|
| Logistic regression | 0.672 ± 0.013 (+0.003) | — | — | — |
| Decision tree | 0.610 ± 0.018 (+0.085) | 0.672 ± 0.017 (+0.013) | 0.679 | max_depth=6, min_samples_leaf=101, criterion=gini |
| Random forest | 0.650 ± 0.019 (+0.082) | 0.681 ± 0.015 (+0.009) | 0.683 | max_depth=22, min_samples_leaf=42, max_features=0.5 |
| Oblique random forest | 0.647 ± 0.011 (+0.114) | 0.679 ± 0.013 (+0.013) | 0.683 | tree max_depth=6, min_samples_leaf=3, n_components=5 |
| AdaBoost | 0.676 ± 0.012 (+0.006) | 0.682 ± 0.017 (+0.004) | 0.684 | max_depth=4, n_estimators=220, learning_rate=0.025 |

Adaboost had the highest nested CV score (0.682), followed by the random forest (0.681) and the oblique random forest (0.679) The three ensembles are only 0.001-0.003 apart, and about 0.01 above logistic regression and the tuned tree. These differences are smaller than the fold-to-fold std (~0.015), so no model is clearly better than the others. Without tuning, the forests overfit (gap +0.08 for RF and +0.11 for ORF), and tuning brought the gap down to about +0.01. AdaBoost already had a small gap with the default settings (+0.006). 
The chosen hyperparameters match how each model works. The random forest chose deep trees (max_depth=22), because averaging many trees reduces variance, so each tree can be deep
. AdaBoost chose shallow trees (max_depth=4) and a small learning rate (0.025), because boosting needs weak learners and a small learning rate makes each round change the model less. The number to report is the nested CV score (0.682 for AdaBoost), not the best trial score (0.684), because the best trial is the maximum over 30 trials and is optimistic.
-------------------------------------------------------------------------------------------------------------------------

# Week 7 - boosting & metrics

## Scoreboard (selection metric: ROC-AUC, 5-fold CV, nested CV for tuned models)
| Model | Untuned | Tuned (nested) mean ± std | Floor | Tuned hyperparameters |
|---|---|---|---|---|
| Gradient boosting | 0.727 | 0.727 ± 0.014 | 0.500 | n_estimators=426, learning_rate=0.012, max_depth=3, min_samples_leaf=2, subsample=0.77 |
| HistGradientBoosting | 0.717 | 0.727 ± 0.016 | 0.500 | max_iter=82, learning_rate=0.11, max_leaf_nodes=4, min_samples_leaf=130, l2_regularization=0.0007 |
| AdaBoost | 0.723 | 0.727 ± 0.015 | 0.500 | max_depth=4, n_estimators=55, learning_rate=0.17 |
| Oblique random forest | 0.685 | 0.726 ± 0.015 | 0.500 | tree max_depth=12, min_samples_leaf=87, n_components=8 |
| Random forest | 0.683 | 0.726 ± 0.013 | 0.500 | max_depth=9, min_samples_leaf=42, max_features=0.5 |
| Logistic regression | 0.719 | — | 0.500 | — |
| Decision tree | 0.604 | 0.717 ± 0.017 | 0.500 | max_depth=16, min_samples_leaf=88, criterion=gini |
| Naive Bayes | 0.685 | 0.705 ± 0.012 | 0.500 | var_smoothing=0.091 |
| Dummy | 0.500 | — | 0.500 | — |

All models are well above the floor of 0.5, so they all learn something from the data. The five ensembles end up almost the same after tuning (0.726–0.727), and the differences between them are much smaller than the std, so none of them is really better. Tuning helped the trees and forests a lot (the decision tree went from 0.604 to 0.717) because without limits they overfit, but it changed almost nothing for gradient boosting, because its default settings already use small trees. Naive Bayes is the weakest model, probably because it assumes the features are independent, and here they are not (for example age and age_cat).

## Selection metric
I used ROC-AUC as the selection metric. It measures how well the model ranks people from low to high risk, which is what a risk score like COMPAS is used for. It also doesn't depend on the 0.5 threshold, so choosing the threshold can be a separate decision later.
----------------------------------------------------------------------------------------------------------------------
# Week 8 - Feature Selection

## Pipeline progress
| W8 | XGBoost; feature selection (VoteSelector) inside the pipeline, min_votes tuned with the model; cache folder |

## Feature selection (XGBoost, tuned, ROC-AUC, nested CV)
| Run | Untuned | Tuned (nested) mean ± std | Features kept |
|---|---|---|---|
| Without selection | 0.706 ± 0.024 | 0.727 ± 0.015 | all 10 |
| With selection (VoteSelector, min_votes=1) | 0.706 ± 0.015 | 0.725 ± 0.013 | 2: age, priors_count |

Corrected paired t-test (with selection − without):
mean difference = −0.002, with selection wins in 2/5 folds, t = −0.89, p = 0.42.

With selection, the model only uses 2 of the 10 features (age and priors_count), and its score is almost the same as the model with all 10 (0.725 vs 0.727). The difference is smaller than the std and the p-value is 0.42, so it is not a real difference. This means the other 8 features add almost nothing that age and priors_count don't already give. Nested CV chose min_votes 1 or 2 in the outer folds, but the kept features were always the same 2. I would keep selection on, because a model with 2 features scores the same, is simpler to explain and uses less information about each person.
-------------------------------------------------------------------------------------------------------------------------
# Week 9

## Pipeline progress
| W9 | Pipeline runs on a second dataset (Adult income): config file as an argument, general fairness report and placeholder cleaning, predictions for new data |

## Beyond COMPAS (option A: Adult income)

**Sensitive attribute:** `sex` is audited in the fairness report and is not a feature. `race` is also kept out of the features, because a model that predicts income should not use a person's race, so neither sensitive attribute is used by the model.

### What broke, why, and how I fixed it
| What broke | Why | Fix |
|---|---|---|
| `KeyError: 'score_text'` in the fairness report | COMPAS's own score was written in the code (`fairness_report`, `split_features_target`) | the reference score is now an optional `data.reference_score` in the config; only COMPAS has one |
| `?` stayed as a category (no error) | placeholders were only replaced in the columns listed in `canonical_categories` | `clean_dataset()` now replaces placeholders in every text column; check: 379 / 381 / 86 missing values |
| `main.py` always read `config.yaml` | the config path was fixed in the code | `python main.py <config>`, default `config.yaml` |
| no way to predict new data | the pipeline only evaluated models | new `src/predict.py` and a `predict` section in the config (2,000 rows in, 2,000 out) |

COMPAS gives exactly the same numbers as before these changes.

### Results (5-fold CV on the development set, nested CV for the tuned runs)
| Run | ROC-AUC | Accuracy | F1 | Features kept |
|---|---|---|---|---|
| Dummy (floor) | 0.500 | 0.761 | 0.000 | - |
| Decision tree (default) | 0.726 | 0.801 | 0.583 | all 36 |
| XGBoost (default) | 0.895 | 0.847 | 0.645 | all 36 |
| XGBoost tuned, no selection | 0.906 | 0.860 | 0.663 | all 36 |
| **XGBoost tuned + selection** | **0.910** | **0.861** | **0.678** | 8: age, education_num, capital_gain, capital_loss, hours_per_week, marital_status, occupation, relationship |
| Target | ≥ 0.90 | ≥ 0.855 | ≥ 0.66 | |

Corrected paired t-test (with vs without selection, ROC-AUC, `python compare_runs.py results_adult/runs.csv`): +0.003, with selection wins in 5/5 folds, p = 0.040.
Note: in the run without selection, one of the 30 tuning trials failed because my laptop ran out of memory; Optuna skipped it and the run finished with the other trials.

The hardest assumption to find was the cleaning of the `?` values, because it did not give any error: the pipeline ran, but `?` was treated as a normal category. It only showed up with the check after cleaning, because placeholders were only replaced in the columns listed in `canonical_categories`. The untuned XGBoost was close but below the targets, and tuning was what got the accuracy and the F1 above them. Both tuned runs reach the three targets, but the one with feature selection is better on every metric, and the corrected test shows the ROC-AUC difference is real (p = 0.040, better in all 5 folds). Selection kept only 8 of the 36 features and none of the `v01`–`v25` columns, so the undocumented columns 
did not carry useful information and only added noise.
-------------------------------------------------------------------------------------------------------------------------
# Week 10

## Pipeline progress
| W10 | Numeric imputer as a config option (median, mean, knn, iterative, random_forest); main.py saves the final pipeline; predict.py predicts a new CSV without retraining |

## Missing values

Until now, the numeric gaps were always filled with the median. This week the imputer became a setting in `config.yaml` (`numeric_strategy`), so the same pipeline can use the median, the mean, KNN, MICE (`iterative`) or missForest (`random_forest`). The numeric columns are now scaled first and imputed after, because KNN measures distances and needs every column on the same scale. With the median this order changes nothing: COMPAS gives exactly the same score as before (0.706). All the imputers only learn from the features and never from the target. Methods that fill a gap using the label (like the mean by class) look better in cross-validation, but that is leakage, and they could not run on a new person, because a new person has no label.

I ran the pipeline four times (XGBoost with feature selection, no tuning), changing only the imputer, and compared each one with the median using the corrected paired t-test:

| Numeric imputer | ROC-AUC (5-fold CV) | vs median (corrected t-test) |
|---|---|---|
| median | 0.706 ± 0.015 | - |
| knn | 0.704 ± 0.016 | -0.002, wins 0/5, p = 0.047 |
| iterative (MICE) | 0.706 ± 0.016 | +0.000, wins 2/5, p = 0.94 |
| random_forest (missForest) | 0.707 ± 0.014 | +0.001, wins 3/5, p = 0.73 |

The four imputers give almost the same score: all the differences are 0.002 or less, much smaller than the std between folds (0.015). MICE and missForest are not better than the median (p > 0.7). KNN is even a bit worse, in all 5 folds, and the test says this small difference is real (p = 0.047). The reason is what the imputers can see: the numeric imputer only sees the five numeric columns, and these say little about each other (for example, the number of juvenile charges tells almost nothing about someone's age). So the more complex imputers have no extra information to learn from. The notebook showed that they only help when they can see a related column: with `age_cat`, the error on `age` was cut in half. Also, with feature selection on, the model only uses `age` and `priors_count`, so the imputation of the other columns doesn't matter. I keep the median: it gives the same result, it is the simplest, and it is the fastest (missForest takes about 6 times longer).

## Predicting new data

Before, `main.py` refit the final model at the end of each run and then threw it away. Now it saves the whole fitted pipeline (cleaning rules aside: imputer values, encoder, selected features and model) to `models/model.joblib`. A new script, `predict.py`, loads that file and predicts a new CSV without training again, so the new data never changes anything the model learned. The new data goes through the same cleaning as the training data, but no rows are dropped, because every person needs a prediction.

`predictions.csv` has one row per input row, with the `id`, the `probability` of reoffending and the `prediction` (1 if the probability is 0.5 or more). For `compas_new_people.csv`, 20 rows went in and 20 came out, even though the file is not clean: a `"?"` in `priors_count` became a gap and was filled by the saved imputer, a missing age was also filled, a charge degree never seen in training (`"X"`) did not cause an error because the encoder accepts unknown categories, and the same person written twice kept both rows and got the same prediction (0.554) in both.
-------------------------------------------------------------------------------------------------------------------------
# Week 11

**My guess (before running):** I don't expect the anomaly score to improve the model much. It is computed
from the same features the model already sees, so a strong model like the random forest can probably find
the unusual combinations by itself. As for who reoffends, I expect the most unusual people (e.g. very young,
with many prior offences) to reoffend somewhat more than average, but not to be the majority of reoffenders,
since most people who reoffend look like ordinary cases.

## Outliers and the anomaly score
**My guess (before running):** I don't expect the anomaly score to improve the model much. It is computed
from the same features the model already sees, so a strong model like the random forest can probably find
the unusual combinations by itself. As for who reoffends, I expect the most unusual people (e.g. very young,
with many prior offences) to reoffend somewhat more than average, but not to be the majority of reoffenders,
since most people who reoffend look like ordinary cases.

Top 5% most unusual people (development rows) vs everyone else:
| Detector | Top 5% reoffend | Everyone else |
|---|---|---|
| Isolation Forest | 58% | 44% |
| LOF (k = 20) | 52% | 45% |

| anomaly method | ROC-AUC (5-fold CV, XGBoost, no tuning) | vs none (corrected t-test) |
|---|---|---|
| none | 0.706 ± 0.015 | - |
| isolation_forest | 0.686 ± 0.015 | -0.021, wins 1/5, p = 0.11 |
| lof | 0.694 ± 0.025 | -0.012, wins 1/5, p = 0.24 |

**Was my guess right?** Mostly yes. The most unusual people do reoffend more (58% and 52% vs about 45%),
but the anomaly score did not help the model: both detectors made it slightly worse, winning in only 1 of
5 folds, although the difference is not significant (p > 0.05). The score is built from the same columns
the model already uses (the unusual people are mainly those with many priors and juvenile offences, and the
model sees priors_count directly), so it adds no new information, only a mixed version of what is already
there. We keep `method: "none"`.
--------------------------------------------------------------------------------------------------------------
# Week 13

## Pipeline progress
| W13 | `src/explain.py`: global (permutation importance on each fold's validation rows, mean \|SHAP\|) and local (SHAP waterfall and LIME) explanations of the final model, saved in `results/explain_<run>/`; `explain` section in `config.yaml`, called by `main.py`; `shap`, `lime` and `matplotlib` in `requirements.txt` |

## Explaining the model
Run `20261212_182731`: XGBoost, default hyperparameters, feature selection off (the model sees all 10 features),
ROC-AUC 0.724 ± 0.017 (5-fold CV). Plots in `results/explain_20261212_182731/`.

![Global rankings](results/explain_20261212_182731/rankings.png)

### The 3 most important features
| Rank | Permutation importance (drop in ROC-AUC, mean ± std over 5 folds) | Mean \|SHAP\| (change in probability, 1000 development rows) |
|---|---|---|
| 1 | `priors_count` 0.146 ± 0.016 | `priors_count` 0.140 |
| 2 | `age` 0.046 ± 0.008 | `age` 0.062 |
| 3 | `age_cat` 0.018 ± 0.013 | `age_cat` 0.055 |

**Same order, different gaps.** Both methods put the number of prior offences far ahead, then age. The difference is
`age_cat`: SHAP gives it almost as much as `age` (0.055 vs 0.062), permutation importance less than half (0.018).
`age` and `age_cat` carry almost the same information. When `age_cat` is shuffled, the model still has `age`, so the
score barely drops; SHAP instead splits the credit for "young" between the two features. The two rankings also measure
different things: permutation importance is how much a feature helps the model **be right** on unseen rows, SHAP is how
much it **moves the predictions**. That is also why `sex` and `juv_other_count` move predictions a little (mean |SHAP|
about 0.015) while helping the score almost nothing (about 0.003).

### Two people
**Person 9783: probability 0.85 (high).**

![Person 9783](results/explain_20261212_182731/person_9783.png)

- **SHAP:** from the average probability of 0.49, more than 4 prior offences add +0.19, and being under 25 adds
  +0.15 (`age_cat` +0.10 and `age` +0.04 together, since the two share the credit). The charge degree and sex add
  very little (+0.02 and +0.01).
- **LIME:** the same story: `priors_count > 4` (+0.37), `age <= 25` (+0.14) and `age_cat = Less than 25` (+0.13).
  The weights are larger because LIME compares with fake people who do *not* have more than 4 priors or are not
  young, while SHAP compares with the average person.
- **Do they agree?** Yes on the two main reasons and their direction. LIME also gives `juv_fel_count <= 0` −0.09,
  which SHAP gives about 0 (the average person has no juvenile felonies either). Fidelity R² 0.68: the local linear
  model describes the pipeline reasonably well around this person.

**Person 2656: probability 0.17 (low).**

![Person 2656](results/explain_20261212_182731/person_2656.png)

- **SHAP:** from 0.49, being older lowers the probability by 0.20 (`age` −0.15 and `age_cat` −0.05), and few prior
  offences lower it by another 0.11. Nothing pushes it up.
- **LIME:** 1–2 prior offences (−0.17), `age > 42` (−0.14), `juv_fel_count <= 0` (−0.12) and `age_cat = Greater than 45`
  (−0.07); being male raises it a little (+0.05).
- **Do they agree?** On the main reasons (older, few priors) and their direction, yes, but not on the order: SHAP puts
  age first, LIME priors. **LIME's fidelity R² is only 0.23**, so its linear model does not describe the pipeline well
  around this person: its weights are a rough sketch, and we rely on SHAP (exact for trees, additive) for this person.

**In plain words:** the model mainly asks two questions, *how many prior offences?* and *how young?*. Many priors and
being under 25 push the probability up; being older and having few priors push it down. Both methods agree on this.
LIME should only be trusted when its fidelity is high.

# Dataset -- COMPAS Recidivism (ProPublica)

## The problem

In 2016, ProPublica investigated COMPAS, a risk-assessment algorithm
actually used by courts in Broward County, Florida, to help inform
bail and sentencing decisions. COMPAS scores a defendant's likelihood
of reoffending on a 1-10 scale; judges could see that score when
deciding, among other things, whether someone should be released
before trial. ProPublica obtained COMPAS's scores for thousands of
defendants and matched them against what actually happened over the
following two years, then published the data.

This dataset is that data: each row is one defendant, with their
demographics and criminal history at the time of screening, COMPAS's
own risk score for them, and whether they were actually rearrested
within two years.

**Your task:** predict `two_year_recid` -- will this person be
rearrested within two years? -- from the case facts. Once you have a
model, the more interesting question is the one ProPublica actually
asked: is it equally accurate for everyone, or does it get things
wrong more often, in a particular direction, for some groups than
others? `race` is deliberately excluded from the model's own inputs
(see `config.yaml` and `src/preprocessing.py`) so it can be used
afterward purely to check this, in `src/evaluate.py`.

Before any of that: look at the data first. It comes from a real
system with real data-entry and record-keeping quirks -- don't assume
every column is clean or consistent just because it loads without
error.

## Data dictionary

| column | type | description | notable values |
|--------|------|--------------|------------------|
| `id` | identifier | internal record id | not a model feature |
| `sex` | categorical | defendant's sex | `Male`, `Female` |
| `age` | numeric | defendant's age (years) at screening | |
| `age_cat` | categorical | age bucket | `Less than 25`, `25 - 45`, `Greater than 45` |
| `race` | categorical | defendant's race, as recorded | `African-American`, `Caucasian`, `Hispanic`, `Asian`, `Native American`, `Other`; excluded from model features, used only to audit fairness |
| `juv_fel_count` | numeric | number of prior juvenile felony offenses | |
| `juv_misd_count` | numeric | number of prior juvenile misdemeanor offenses | |
| `juv_other_count` | numeric | number of other prior juvenile offenses | |
| `juvenile_total` | numeric | total juvenile offenses | |
| `priors_count` | numeric | number of prior adult offenses | |
| `prior_offenses` | numeric | number of prior offenses | |
| `age_in_months` | numeric | age expressed in months | |
| `c_charge_degree` | categorical | degree of the current charge | `F` (felony), `M` (misdemeanor) |
| `decile_score` | numeric | COMPAS's own risk score | 1 (lowest risk) to 10 (highest risk); excluded from model features, used only for comparison |
| `score_text` | categorical | COMPAS's own risk category | `Low`, `Medium`, `High`; excluded from model features, used only for comparison |
| `two_year_recid` | binary | **target** -- was this person rearrested within two years? | `0` = no, `1` = yes |

Source: derived from [propublica/compas-analysis](https://github.com/propublica/compas-analysis) (the data behind the "Machine Bias" investigation). Personally-identifying columns (name, date of birth, case numbers, charge descriptions) were removed.

