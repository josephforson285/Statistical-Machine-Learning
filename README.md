# Statistical machine learning in R

Two coursework reports in **statistical machine learning**, combining theory with experiments: predicting credit card default, recognising handwritten digits, and studying what happens when a dataset has far more variables than observations.

| Report | Topics |
|---|---|
| [1. Credit default, digits and dimensionality](reports/01_credit_default_and_dimensionality.Rmd) | Full modelling workflow on 30,000 credit card clients, MNIST digits, six datasets compared by dimensionality, regression simulation |
| [2. High-dimensional data and kNN theory](reports/02_high_dimensional_knn_theory.Rmd) | Prostate cancer gene expression, overfitting, repeated holdout testing, k-nearest neighbours (kNN) theory, proof about training and test error |

Video summaries: [report 1](https://youtu.be/7jR8PZ4wd2g) · [report 2](https://youtu.be/rsSzXyZlePY)

## Results

### Predicting credit card default

Will a client miss their next payment? Based on the [UCI Taiwan credit card dataset](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients), tested on clients the models had not seen:

| Model | AUC | Accuracy | Defaulters caught | Non-defaulters correctly cleared |
|---|---:|---:|---:|---:|
| **Random forest** | **0.769** | 81.6% | 36.2% | 95.1% |
| k-nearest neighbours | 0.748 | 81.2% | 35.3% | 95.0% |
| Ridge logistic regression | 0.727 | 79.9% | 18.8% | 98.1% |

The most recent repayment status was the strongest predictor. Accuracy looks better than it is, because predicting "no default" for everyone would already score about 77%. Even the best model misses nearly two thirds of defaulters at the standard 50% threshold, so it would need a lower threshold before real use.

### Telling handwritten 1s from 7s

On 2,163 MNIST test images, using 1 neighbour gave 99.3% accuracy and using 27 gave 98.5%. All errors were 7s mistaken for 1s.

### More variables than observations

The prostate cancer data has 500 gene measurements for only 79 patients. Six models (three kNN, three decision trees) looked very different when tested on their own training data. Over 100 random train/test splits, their average errors were not significantly different (ANOVA, p = 0.148). Performance on training data says little about performance on new data.

### How close can a model get to the best possible error?

On simulated data, the lowest achievable mean squared error is known exactly: 9/π² ≈ 0.91. Approximate test errors over 100 splits:

| kNN | Regression tree | Cubic polynomial | Linear regression |
|---:|---:|---:|---:|
| 1.4 | 1.8–2.0 | 3 | 4–4.5 |

The true relationship is curved and wavy, so flexible methods came closest.

## Limitations

- **The kNN credit model was tuned on the test data.** The report calls the k = 17–25 comparison cross-validation, but the code scores each option on the test set. The table above uses the report's final figures, which match k = 21, not the selected k = 25 (0.750). The difference is small and does not change the ranking.
- **Data was prepared before splitting.** Scaling, removing correlated variables and removing about 3,300 clients with extreme values used the whole credit dataset, so results may be slightly optimistic and may not hold for unusual clients.
- **Sensitivity is not consistent in report 1.** In the cross-validation tables for kNN and random forest, "Sens" refers to non-defaulters. In the test results it refers to defaulters, as above.
- **The credit model is not ready for production**, despite the report's conclusion. It would first need fairness checks, since it uses sex, education and marital status.

## Running the reports

You need [R](https://www.r-project.org/) and, ideally, RStudio. PDF output also needs LaTeX, for example through the `tinytex` package.

```r
install.packages(c(
  "rmarkdown", "knitr", "readxl", "dplyr", "caret", "pROC", "glmnet",
  "randomForest", "corrplot", "ggplot2", "reshape2", "class", "FNN",
  "rpart", "rpart.plot", "ROCR", "dslabs", "mlbench"
))

rmarkdown::render("reports/02_high_dimensional_knn_theory.Rmd", output_format = "html_document")
```

Report 1 trains several random forests with cross-validation, so it takes much longer.

Create a `data/` folder for the datasets, which are not included:

| File | Source |
|---|---|
| `default_of_credit_card_clients.xls` | [UCI repository](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients); rename the download to match |
| `prostate-cancer-1.csv`, `leukemia-data-1.csv`, `colon-cancer-1.csv`, `spam-classification-1.csv` | Provided with the course |

The MNIST, DNA and breast cancer data come from R packages.

## Author

Joseph Forson
