# NYC CHS: Asthma Risk Factors — Final Year Project

This project analyses the **NYC Community Health Survey (2020)** to identify socio-demographic and lifestyle factors associated with **asthma**. Models include **logistic regression**, **decision trees**, and **random forests** in **R**.

---

## 📊 Dataset
- NYC **Community Health Survey (CHS) 2020**; ~8,781 adult respondents, ~142 variables. Data dictionary used for coding and missing-value handling.  (Import from SAS → R) 【CHS overview: sample/columns】 
- Target: self-reported **current asthma** (binary).  
- Features (examples): age group, sex, race/ethnicity, employment, poverty status, BMI/weight category, insurance, smoking, diabetes, hypertension.



Sources: CHS design & codebook details; variable selection & cleaning steps. 

---

## 🎯 Objectives
- Estimate asthma prevalence across subgroups and **identify key risk/protective factors**.  
- Compare **statistical (logit)** and **ML (tree/forest)** models for prediction & interpretation.

---

## 🧮 Methods
- **Logistic regression** with ORs, 95% CIs, AIC/ROC for evaluation.  
- **Decision tree (rpart)** with pruning (`cp`), class-imbalance handling; variable importance.  
- **Random forest** with aggregated importance (MDA / Gini).  
- Metrics: **Accuracy, Precision, Recall, Specificity, F1**.

---

## 📈 Key Results (headline)
- **Logistic regression (test):** Acc ≈ **60.1%**, Prec **60.1%**, Rec **58.2%**, Spec **62.0%**, F1 **59.1%**. 【Logit metrics】  
- **Decision tree (test):** Acc ≈ **59.5%**, Prec **60.2%**, Rec **57.2%**, F1 **58.7%**; top splits highlight **race/ethnicity**, **weight**, **insurance**. 【Tree metrics & top predictors】  
- **Random forest (test):** Acc ≈ **57.0%**, Prec **56.7%**, Rec **58.4%**, Spec **55.5%**, F1 **57.6%**; most important: **age group**, **race/ethnicity**, **weight**, **insurance**. 【RF metrics & importance】

---

## 🔎 Interpretable Insights
- **Age:** odds of asthma lower in older groups vs 18–24 reference. 【Logit age result】  
- **Sex:** females show higher odds than males. 【Logit sex result】  
- **Race/Ethnicity:** **Black** and **Hispanic** groups have higher odds than White; **Asian/PI** not significantly different. 【Logit race results】  
- **Socioeconomic:** **Below-poverty** associated with higher prevalence; **near-poverty** lower odds than below-poverty. **Not in labour force** shows higher odds. 【EDA poverty/employment; logit】  
- **Smoking:** strong positive association. 【Logit smoking】  
- **Insurance:** lower reported prevalence among **uninsured** likely reflects **under-diagnosis**/access, not true lower risk. 【EDA insurance; tree insight】  
- **BMI/Weight:** obesity emerges as an important splitter in trees; signal is weaker in logit. 【Tree importance; EDA BMI】

---

## 🧰 Tools
- **R**: tidyverse, janitor, broom, ggplot2, rpart, randomForest, pROC, caret.

---

## 📂 Structure

