# Exploratory Data Analysis & Linear Modeling: Brushtail Possum Morphology

**Tools:** R (`tidyverse`, `ggplot2`, `reshape2`, `forcats`) | **Methods:** EDA, Hypothesis Testing, Correlation Matrix, Multiple Linear Regression

## 📌 Project Overview
An end-to-end statistical and exploratory analysis of **104 Brushtail Possum records** across 15 biometric and geographic variables. Because Brushtail Possums serve as key ecological indicators in Australian habitats, understanding how morphology varies by sex, age, and region provides insight into sexual dimorphism and environmental adaptation.

* **Dataset:** [OpenIntro Brushtail Possum Dataset (Kaggle)](https://www.kaggle.com/datasets/abrambeyer/openintro-possum) (104 observations, 15 variables)

---

## 🔍 Analytical Workflow
1. **Data Wrangling & Feature Engineering:** Cleaned missing observations (`drop_na()`), standardized categorical factors (`Male`/`Female`, `Victoria`/`Other`), and engineered developmental brackets (`Young < 3 yrs`, `Adult 3–6 yrs`, `Old > 6 yrs`).
2. **Distribution & Normality Assessment:** Evaluated histograms across cranial and body measurements (`skullw`, `hdlngth`, `totlngth`) to verify approximate normality prior to parametric modeling.
3. **Multivariate & Group Visualizations:** Built dodged histograms, grouped boxplots, and regional scatterplots in `ggplot2` to isolate differences across sex, region, and life stage.
4. **Correlation & Predictive Modeling:** Computed a 8-variable Pearson correlation heatmap and trained a multiple linear regression model (`lm()`) predicting head length from overall body dimensions.

---

## 📊 Key Findings
* **Sexual Dimorphism:** Male possums consistently exhibited larger cranial measurements (`hdlngth` and `skullw`) with upward-shifted medians and distributions compared to females.
* **Regional Adaptation:** Possums from **Victoria** displayed shorter average tail lengths (`taill`) and distinct body-to-tail clustering compared to populations in other regions.
* **Developmental Plateau:** Total body length (`totlngth`) increased sharply between `Young` and `Adult` stages before plateauing in older age groups.
* **Multicollinearity & Predictive Power:** `totlngth`, `taill`, and `hdlngth` showed strong positive pairwise correlations, and multiple linear regression confirmed that `totlngth`, `taill`, `skullw`, and `footlgth` serve as statistically significant predictors of head length.

---

## 📈 Featured Visualizations

### Regional Body Proportions (`Total Length vs. Tail Length`)
![Total Length vs Tail Length by Population](population_scatter.png)

### Multivariate Morphological Correlation Heatmap
![Correlation Heatmap of Morphological Traits](correlation_heatmap.png)

---

## 🚀 How to Reproduce
1. Clone this repository or download the `.Rmd`/`.R` script.
2. Install required R packages:
   ```r
   install.packages(c("tidyverse", "forcats", "reshape2"))
3. Update the read_csv() path to point to possum.csv and run all chunks in RStudio.
