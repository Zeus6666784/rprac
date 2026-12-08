# Statistical Testing in R

![R](https://img.shields.io/badge/R-305B86?style=flat-square) ![Statistical inference](https://img.shields.io/badge/Statistical%20inference-67518A?style=flat-square)

Three worked practicals on choosing a test, specifying a hypothesis, and interpreting its result.

| Practical | Question | R function |
| --- | --- | --- |
| VII | Does mean sepal length differ across Iris species? | `aov()` |
| VIII | How does a response vary with two factors? | `aov()` |
| IX | Are two categorical variables independent? | `chisq.test()` |

## Work through the examples

[Open the practical workbook (PDF)](R%20Programming%20M2%20practical%20-%20VII%20-%20IX%20%281%29.pdf). Use R or RStudio to run the code from each section. Practical VII uses the built-in `iris` dataset:

```r
model <- aov(Sepal.Length ~ Species, data = iris)
summary(model)
```
