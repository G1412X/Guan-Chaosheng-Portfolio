# Guan Chaosheng — Data Science Portfolio

## About Me
I am a data science student at the University of Macau, developing skills in spatial-temporal data analysis, environmental modeling, and interactive data visualization. My projects focus on turning complex research questions into clear, reproducible analyses. In team settings, I excel at bridging the gap between raw data processing, advanced statistical modeling, and effective project management.

## Technical Skills
- **Data Analysis:** R (dplyr, ggplot2, mgcv), Python, Panel Data Regression, Time Series Analysis
- **Visualization:** HTML, CSS, JavaScript (Plotly)
- **Other:** Project Coordination, Reproducible Research, GitHub Documentation

## Featured Project: Meteorological Drivers of Daily Air Quality in the Pearl River Delta

### Research Question
Do daily mean temperature, precipitation, and wind speed show a statistically significant association with the urban Air Quality Index (AQI) in the Pearl River Delta, and how large is the contribution of each factor to the variation in AQI?

### Approach
Our team assembled a balanced panel of 19,728 city-days from 2020 to 2025. We recomputed the AQI from six criteria pollutants following HJ 633-2012 and extracted meteorological data from ERA5. We estimated city-specific Ordinary Least Squares (OLS) models with Newey-West HAC standard errors to control for seasonality and autocorrelation. As the Team Coordinator, I managed the project timeline, organized weekly meetings, and integrated the final deliverables.

### Visualization
Explore the dynamic data and findings through our interactive dashboard:
👉 **[View the Interactive AQI Dashboard](./dashboard/PRD_AQI_dashboard.html)**

### Findings
- A 1 m/s increase in daily mean wind speed is associated with a 7.1-point lower AQI.
- A doubling of precipitation is associated with a 6.1-point lower AQI.
- Temperature effects are highly heterogeneous; they are positive in inland cities like Dongguan (+1.42) but negative in coastal cities like Zhuhai (-0.85).
- 94.9% of all polluted days are ozone-dominated, shifting the focus from particulate matter to photochemical ozone management.

### Limitation
The study uses ERA5 reanalysis data, where precipitation is the weakest validated variable. The models estimate conditional associations rather than causal effects, and the effective sample size is constrained by strong serial correlation, requiring HAC standard errors. 

### Project Repository
View the complete code, data pipeline, and final report:
👉 **[GitHub Repository](https://github.com/G1412X/Guan-Chaosheng-Portfolio)**
👉 **[Read the Final Report (PDF)](./report/cisc7204-Class_E-Team_05-FinalReport.pdf)**

### Status
Completed
