# NYC CHS: Asthma Risk Factors — Final Year Project

This project analyses the **NYC Community Health Survey (2020)** to identify socio-demographic and lifestyle factors associated with **asthma**.  
Statistical modelling and machine learning methods were used to explore the relationship between asthma prevalence and predictors such as age, sex, race, income, insurance, BMI, and smoking status.

---

## 📊 Dataset
- **Source:** NYC Community Health Survey (CHS) 2020 (`chs2020_public.sas7bdat`)
- **Sample:** 8,781 adult respondents and approximately 142 variables.  
- **Target Variable:** Self-reported *current asthma* (binary).  
- **Predictors:** Age, sex, race/ethnicity, BMI, income/poverty status, borough, employment, insurance coverage, smoking status, diabetes, hypertension, and more.  
- **Note:** Raw microdata is not redistributed here. Data was imported from **SAS** format into **R** for cleaning and analysis.

---

## 🎯 Objectives
- Estimate asthma prevalence across demographic and lifestyle subgroups.  
- Identify **key risk and protective factors** influencing asthma likelihood.  
- Compare logistic regression, decision tree, and random forest models for predictive accuracy and interpretability.  

---

## 🧮 Methods
- **Logistic Regression:** baseline model for interpretability (odds ratios and significance testing).  
- **Decision Tree:** classification model with pruning based on complexity parameter (`cp`).  
- **Random Forest:** ensemble model assessing variable importance and non-linear effects.  
- **Metrics:** Accuracy, Precision, Recall, Specificity, F1-score.  

---

## 📈 Key Results
- **Logistic Regression (Test):** Accuracy ≈ 60.1%, Precision 60.1%, Recall 58.2%, Specificity 62.0%, F1 59.1%.  
- **Decision Tree (Test):** Accuracy ≈ 59.5%, Precision 60.2%, Recall 57.2%, F1 58.7%.  
  - Top predictors: **Race/Ethnicity**, **Weight**, **Insurance**.  
- **Random Forest (Test):** Accuracy ≈ 57.0%, Precision 56.7%, Recall 58.4%, Specificity 55.5%, F1 57.6%.  
  - Most important variables: **Age Group**, **Race/Ethnicity**, **Weight**, **Insurance**.

---

## 🔍 Interpretable Insights
- **Age:** Lower odds of asthma in older adults compared to 18–24 group.  
- **Sex:** Females showed higher asthma prevalence than males.  
- **Race/Ethnicity:** Higher odds for **Black** and **Hispanic** groups relative to White; **Asian/PI** showed no significant difference.  
- **Socioeconomic:** Below-poverty households had higher prevalence; near-poverty had slightly lower odds.  
- **Smoking:** Strong positive association with asthma risk.  
- **Insurance:** Lower reported asthma among uninsured likely reflects under-diagnosis rather than true lower risk.  
- **BMI/Weight:** Obesity was a significant splitter in tree models but weaker in logistic regression.

---

## 🧰 Tools
- **Software:** R  
- **Packages:** tidyverse, janitor, broom, ggplot2, rpart, randomForest, pROC, caret  

---

## 📂 Repository Structure 
nyc-health-asthma-analysis/
├── data/ # CHS dataset (excluded from repo)
├── visuals/ # exported plots/figures
├── report/ # Final Year Project PDF
└── README.md


---

## ▶️ Data & Method Notes
This analysis used the **NYC Community Health Survey 2020** dataset  
(`chs2020_public.sas7bdat`), imported into **R** for cleaning, exploration,  
and modelling.  

Due to the scope of my Final Year Project submission and university policy,  
the full R scripts are **not included** here. However, all data preparation steps,  
variable coding, and model development processes are fully documented  
in the accompanying report.

---

## ⚖️ Ethics & Limitations
- The CHS data is **self-reported** and **cross-sectional**, limiting causal inference.  
- Potential **recall** and **sampling bias** may affect results.  
- Some categorical variables were grouped or recoded for modelling stability.  
- No personally identifiable information (PII) is shared.  
- Analyses were performed for **academic research purposes** only.

---

## 📄 Report
📄 [View Full Final Year Project Report (PDF)](Statistical_Modeling_of_Socio_Demographic_and_Lifestyle_Factors_Associated_with_Asthma.pdf)

---

## 👤 Author
**Cian Thornberry** — BSc Mathematical Sciences, University of Limerick  
📧 thornberry02@gmail.com • 🔗 [LinkedIn](https://www.linkedin.com/in/cian-thornberry-6a01422b5)


