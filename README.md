# Explainable Machine Learning Framework for Phishing URL Detection

This repository is the companion page for our research project on phishing URL detection using machine learning and explainable AI.

The project focuses on detecting phishing URLs using a large-scale feature-based dataset and explaining model decisions using XAI methods such as SHAP, permutation importance, and LIME.

The implementation code is not included in this initial public version. This repository currently serves as a companion page for the dataset and research paper.
## Project Overview

Phishing attacks are one of the most common cybersecurity threats. Traditional blacklist-based detection methods can fail when attackers create new and previously unseen URLs. This project explores machine learning-based phishing URL detection using lexical, DNS-based, and WHOIS-based URL features.

The main goals of the project are:

* Build machine learning models for phishing URL detection.
* Compare multiple ML models and ensemble methods.
* Use explainable AI to understand which features influence model decisions.
* Analyze whether explanation results remain stable across different sample sizes.
* Provide a realistic large-scale dataset for cybersecurity research.

## Dataset

The dataset is built from different resources and now it is publicly available on Kaggle:

**Phishing URL Features Dataset**

The dataset contains:

* 579,920 total URL samples
* 339,074 legitimate URLs
* 240,846 phishing URLs
* 74 engineered numerical features
* Binary labels:

  * `0` = Legitimate
  * `1` = Phishing

The features are grouped into three categories:

1. Lexical URL features
2. DNS-based features
3. WHOIS-based features

Dataset DOI:

```text
10.34740/KAGGLE/DSV/15339081
```

## Research Paper

The paper related to this project is included in the `paper/` folder.

Title:

```text
Explainable Machine Learning Framework for Phishing URL Detection with a Realistic Large-Scale Dataset
```

## Models Studied

The research evaluates several machine learning models:

* Logistic Regression
* Decision Tree
* Random Forest
* XGBoost
* LightGBM
* CatBoost

The project also studies ensemble learning methods:

* Hard Voting
* Soft Voting
* Stacking

## Explainable AI Methods

The project uses explainable AI methods to understand the model predictions:

* SHAP
* Permutation Importance
* LIME
* SHAP stability analysis using Spearman rank correlation

These methods help identify important features such as hostname length, domain age, URL entropy, DNS TTL values, and other structural or infrastructure-related URL properties.

## Main Results

The best base model was LightGBM, which achieved strong phishing detection performance while maintaining reasonable computational efficiency.

The stacking ensemble achieved the highest overall performance, but with higher computational cost.

## Current Repository Status

This repository currently includes:

* Project description
* Dataset information
* Research paper
* Result figures from the paper
* Citation information

The full implementation code and reproducibility notebooks are not included in this version and may be added in a future release.



## Citation

If you use the dataset, please cite:

```text
Elif Ozcelik, Farah ElSilk, and Murat Osmanoglu. (2026). Phishing URL Features Dataset [Data set]. Kaggle. https://doi.org/10.34740/kaggle/dsv/15339081
```

## Keywords

Phishing Detection, Cybersecurity, Machine Learning, Explainable AI, SHAP, LIME, URL Classification, LightGBM, Kaggle Dataset
