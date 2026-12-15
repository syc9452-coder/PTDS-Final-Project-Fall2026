# Exploring Country Development Patterns Using the World Bank API

**CSCI-UA 381 – Programming Tools for the Data Scientist, Final Project**
Ariana Tacher & Shira Cahana Damari

## Project question

Which countries share similar development profiles, how have countries moved between these profiles since 2000, and which factors are associated with faster economic growth?

## Data

We used the World Bank's World Development Indicators, selected with the Data360 portal and downloaded through the World Bank API with Python `requests`. The data covers 2000–2024.

| Indicator | World Bank code |
|---|---|
| GDP growth (annual %) | NY.GDP.MKTP.KD.ZG |
| GDP per capita (current US$) | NY.GDP.PCAP.CD |
| Inflation, consumer prices (annual %) | FP.CPI.TOTL.ZG |
| Life expectancy at birth (years) | SP.DYN.LE00.IN |
| Trade (% of GDP) | NE.TRD.GNFS.ZS |
| Secondary school enrollment (% gross) | SE.SEC.ENRR |
| Unemployment (% of labor force) | SL.UEM.TOTL.ZS |
| Foreign direct investment, net inflows (% of GDP) | BX.KLT.DINV.WD.GD.ZS |
| Urban population (% of total) | SP.URB.TOTL.IN.ZS |
| Internet users (% of population) | IT.NET.USER.ZS |

After removing regional and income-group aggregates, the data has 217 economies. We averaged it into five-year periods (2000–04 to 2020–24) and kept the 192 economies with enough data, giving 960 country-period observations.

## What the notebook does

All the work is in `final_project.ipynb`:

1. **Data fetching:** download the 10 indicators and each country's region and income group.
2. **First look at the raw data:** summary statistics and missing values.
3. **Preprocessing:** remove aggregates, average into 5-year periods, fill missing values with period medians, cap extreme values, log-transform GDP per capita and standardise the indicators.
4. **Exploratory data analysis:** distributions, correlation heat map, trends by income group, growth by region.
5. **Clustering:** K-means (elbow method and silhouette scores), cluster stability, hierarchical clustering with a dendrogram, and a comparison with the World Bank income groups.
6. **Cluster transitions:** how countries moved between clusters from 2000 to 2024.
7. **Regression:** what is associated with faster GDP growth (VIF check, clustered standard errors, country fixed effects).
8. **Hypothesis tests:** correlation tests with a Bonferroni correction, t-tests and ANOVA.
9. **Moving between clusters:** the gaps between clusters, a decision tree, and how far each less developed country is from the more developed cluster.
10. **Prediction models:** a growth model with what-if scenarios, and a trajectory model that predicts which countries are likely to move up next.
11. **Conclusions and recommendations:** main findings, country-specific recommendations and limitations.

## Main findings

- Countries group into three profiles: more developed (Cluster 0), less developed (Cluster 1) and highly trade- and investment-connected economies (Cluster 2).
- Between 2000–04 and 2020–24, 71 economies moved from Cluster 1 to Cluster 0, and none moved the other way.
- Poorer countries grew faster (convergence): the poorer half grew 4.17% per year, compared with 2.35% for the richer half.
- Growth is hard to predict from these indicators alone: our best model explains about 23% of the differences in growth.
- Micronesia, Guatemala and Bangladesh have the highest estimated chance of moving to the more developed cluster in 2025–29.

## How to run it

1. Install Python 3 and Jupyter, then the packages:
   ```
   pip install requests numpy pandas matplotlib seaborn scikit-learn scipy
   ```
2. Open `final_project.ipynb` and run all cells (**Kernel → Restart & Run All**).

The raw data is saved in `world_bank_panel_2024.csv`. If that file is in the same folder, the notebook loads it instead of calling the API, so the results match ours. To download fresh data from the API, delete the file or set `REFRESH = True` in Part 1 (newer World Bank data may change the numbers slightly).

## Files

| File | What it is |
|---|---|
| `final_project.ipynb` | The full project: code, charts and written findings |
| `world_bank_panel_2024.csv` | Raw data downloaded from the World Bank API |
| `world_bank_clean.csv` | Cleaned data (5-year periods, no missing values) |
| `world_bank_scaled.csv` | Standardised data used for clustering |
| `README.md` | This file |

## Team contributions

- **Ariana Tacher:** data fetching, raw data and preprocessing, exploratory data analysis, regression, hypothesis tests and the growth model (Parts 1–4, 7, 8 and 10.1–10.3).
- **Shira Cahana Damari:** clustering, cluster transitions, moving between clusters and the trajectory model (Parts 5, 6, 9 and 10.4).
- **Both:** conclusions and recommendations (Part 11).
