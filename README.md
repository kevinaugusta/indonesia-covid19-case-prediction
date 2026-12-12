# Predicting Daily COVID-19 Cases in Indonesia Using Mobility Data

This project combines daily COVID-19 case records with mobility data from Indonesia in 2020–2021 to model the number of new cases per day. It explores the relationship between six mobility categories and daily new cases and compares four regression models.

## Data

| Source | Data used | Filename |
| --- | --- | --- |
| [COVID-19 Indonesia Dataset — Hendratno, Kaggle](https://www.kaggle.com/datasets/hendratno/covid19-indonesia) | Daily national counts of new cases, deaths, and recoveries | `covid_19_indonesia_time_series_all.csv` |
| [Google COVID-19 Community Mobility Reports](https://www.google.com/covid19/mobility/index.html) | Daily changes from baseline in Indonesia for retail and recreation, groceries and pharmacies, parks, transit stations, workplaces, and residential areas | `2020_ID_Region_Mobility_Report.csv`, `2021_ID_Region_Mobility_Report.csv` |

## Methodology

1. Standardize dates, select national observations, fill missing mobility values with zero, and join the sources on dates present in both. The notebook records 670 daily observations.
2. Visualize trends in new cases, deaths, and recoveries. Examine monthly patterns, the distribution of new cases, and Pearson correlations between mobility and new cases on the same day.
3. Create 1-, 3-, 7-, and 14-day lag features and 7-day moving averages for new cases and mobility. Include the month, year, an indicator for the PPKM restrictions period defined in the notebook, and same-day mobility.
4. Split the observations in their existing order without shuffling, using 536 for training and 134 for testing. Evaluate four regression models with RMSE, MAE, and R².

## Exploratory findings

- July had the highest average number of daily new cases when observations were grouped by calendar month.
- Same-day correlations between mobility and new cases ranged from −0.24 to +0.15. Transit-station mobility had the largest absolute correlation at around −0.24.

## Initial experiment results

| Model | RMSE | MAE | R² |
| --- | ---: | ---: | ---: |
| **Random Forest** | **1,975.46** | **859.93** | **0.77** |
| XGBoost | 2,069.73 | 1,067.56 | 0.75 |
| Gradient Boosting | 2,288.01 | 1,042.44 | 0.69 |
| Decision Tree | 2,333.16 | 960.16 | 0.68 |

Random Forest had the lowest RMSE and MAE and the highest R² in the notebook output. RMSE and MAE are measured in daily new cases.

### Evaluation limitations

The `New Cases_rolling_mean_7` feature includes the new-case count for the target day. This introduces data leakage because some of the target information is available to the model at test time. The scores document the initial experiment. Next-day forecasting performance still needs to be evaluated using only features available at prediction time.

For a follow-up evaluation, sort observations by date, shift the case series by one day before calculating the moving average, and use only mobility data available at prediction time. Compare the model with a previous-day baseline and a model that uses case history alone to measure the added value of mobility data.

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn, and XGBoost. The notebook was prepared in Google Colab and can also be opened in Jupyter.

## Running the notebook

1. Download the case CSV from Kaggle and the two Indonesian CSVs from Google's **Region CSVs** archive. Save them under `data/` in the notebook's working directory using the filenames listed above. The raw data is available from the original sources.
2. Open `covid19_mobility_analysis.ipynb` in Google Colab or Jupyter. To set up Jupyter locally, run the following command.

   ```bash
   python -m pip install notebook pandas numpy matplotlib seaborn scikit-learn xgboost
   ```

3. Run the cells from top to bottom. The `images/` folder contains six figures, including time series, a correlation heatmap, and monthly averages.
