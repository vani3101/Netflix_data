# 🎬 Data Analysis & Visualization: A Case Study of Netflix

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)

> **Academic Research Project**  
> *Submitted in partial fulfillment of the requirements for the award of Master of Business Administration (Data Analytics), Amity University Online.*  
> **Author:** Vani Jain | **Guide:** Ms. Roshini Ganesh  

---

## 📌 Executive Summary
This research report presents an exhaustive analysis of the business intelligence (BI), data pipeline infrastructure, experimentation frameworks, and visualization methodologies adopted by Netflix. 

By analyzing **over 373B viewing hours**, catalog metadata (8,800+ titles), 100M+ ratings from the Netflix Prize dataset, and simulated A/B testing data ($N=100,000$), this project maps out how raw behavioral signals are converted into strategic content acquisition, personalized recommendations, and subscriber retention strategies.

---

## 📂 Repository Navigation & Notebook Workflow

| # | Notebook File | Focus Area & Key Analysis |
| :-: | :--- | :--- |
| **01** | `Netflix_research_notebook_1.ipynb` | Handling missing values, parsing release dates, feature engineering (runtimes, year added, target ratings). |
| **02** | `Netflix_research_notebook_2.ipynb` | Summary statistics, content distribution, and catalog composition (Movies vs. TV Shows). |
| **03** | `Netflix_research_notebook_3.ipynb` | Analyzing historical content addition velocity and shifting trends in Netflix's catalog expansion over time. |
| **04** | `Netflix_research_notebook_4.ipynb` | Uncovering top genres, target audience demographics, and rating distribution patterns. |
| **05** | `Netflix_research_notebook_5.ipynb` | Investigating regional content production, localization strategies, and country-level growth. |
| **06** | `Netflix_research_notebook_6.ipynb` | Synthesizing data findings into executive recommendations for content acquisition and retention. |

---

## 📊 Key Quantitative Insights

* **Library vs. Engagement Split:** While Movies constitute **69.7%** of the catalog, TV Shows generate **73%** of total platform viewing hours.
* **Format Optimization:** Approximately **70%** of TV Shows in the catalog are limited to a single season, reflecting a data-driven pivot toward limited series.
* **Genre-Hours Divergence:** Dramas and Thrillers significantly over-perform their library representation, whereas Documentaries and Stand-Up Comedies show an engagement deficit relative to catalog volume.
* **Collaborative Filtering Performance:** Implementation of Matrix Factorization via Singular Value Decomposition (SVD) achieved an **$RMSE \approx 0.94$** on 100M+ ratings.

---

## 🗃️ Datasets Used
1. **Netflix Engagement Reports (H2 2023 – H1 2025):** Official platform viewing hours across 63,000+ titles.
2. **Netflix Movies & TV Shows Catalog (Kaggle):** Metadata covering 8,800+ titles (genres, countries, release dates).
3. **Netflix Prize Dataset (Kaggle):** 100M+ anonymous ratings across 17,770 titles for collaborative filtering evaluation.
4. **Netflix User Behaviour Dataset (Kaggle):** 210,000+ synthetic records utilized for contextual device and retention modeling.

---

## 🚀 How to Run the Analysis
1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/vani3101/Netflix_data.git](https://github.com/vani3101/Netflix_data.git)
   cd Netflix_data
