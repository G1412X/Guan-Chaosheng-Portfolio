# Meteorological Drivers of Daily Air Quality in the Pearl River Delta
**A Nine-City Panel Analysis, 2020–2025**

This repository contains the complete data pipeline, statistical analysis, and interactive visualization for the CISC7204 (Data Science and Data Visualization) final project, Class E, Team 05.

## 📖 Project Overview
This study investigates how daily mean temperature, precipitation, and wind speed are associated with the Air Quality Index (AQI) in the nine cities of the Pearl River Delta (PRD). We assembled a balanced panel of **19,728 city-days** from January 1, 2020, to December 31, 2025. 

**Key Findings:**
* **Wind and Rain Matter Most:** A 1 m/s increase in wind speed is associated with a 7.1-point lower AQI. Precipitation also shows a robust negative association.
* **The Ozone Problem:** 94.9% of all polluted days in the region are ozone-dominated. The meteorological relationships documented here are, in practice, largely relationships with photochemical ozone.
* **City Heterogeneity:** The effect of temperature is highly heterogeneous. It is positive in inland manufacturing cities (e.g., Dongguan) but negative in coastal cities (e.g., Zhuhai).

## 📂 Repository Structure
*   `index.md` (or `index.html`) — The main portfolio page (Front-end).
*   `CISC7204-Team05-AQI-Dashboard.html` — Interactive front-end dashboard.
*   `analysis.R` — The complete R script for data cleaning, panel regressions (Newey-West HAC), quantile regressions, and GAM models.
*   `PRD_AQI_weather_2020_2025.csv` — The processed daily panel dataset.
*   `CISC7204-Class_E-Team_05-FinalReport.pdf` — The final academic paper with full methodology and results.

## 🛠️ Data Sources & Methodology
*   **Air Quality:** China National Environmental Monitoring Centre (CNEMC) via Quotsoft. AQI was recomputed from six criteria pollutants following HJ 633-2012.
*   **Meteorology:** ERA5/ERA5-Land reanalysis via Open-Meteo (validated against GSOD station observations).
*   **Statistical Methods:** Ordinary Least Squares (OLS) with city fixed effects and Newey-West standard errors (lag 14), Quantile Regression, Generalized Additive Models (GAM), and Shapley value decomposition for variance attribution.

## 👥 Team Contributions (Class E, Team 05)
*   **Guan Chaosheng (MC65399):** Team Coordinator and Project Tracker. Organized weekly meetings, maintained the task board, kept the risk log, and ensured deliverables met the timeline.
*   **He Yang (MC65720):** Report integration and finalization.
*   **Wang Kawai (MC65312) & Liu Siying (MC65341):** Lead authors of the empirical strategy and statistical modeling.
*   **Wei Ziqin (MC66500) & Chen Binmo (MC65418):** Data collection, cleaning, and visualization development.

## 🚀 How to View
*   **Live Interactive Dashboard:** [Click here to explore the data](https://G1412X.github.io/prd-aqi-portfolio/CISC7204-Team05-AQI-Dashboard.html)
*   **Read the Final Report:** [Download the PDF](./CISC7204-Class_E-Team_05-FinalReport.pdf)
