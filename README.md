# WBE-Bench at IEEE BIBM 2026

*WBE-Bench: A Reproducible Multi-Pathogen Wastewater Forecasting Benchmark Across 191 U.S. Sites*

**Ezra Weng and Huanran Yu** · Main-track short paper B1653

## Abstract

WBE-Bench evaluates one-week-ahead forecasts of wastewater pathogen concentrations across 191 U.S. sites. The study compares nine statistical and neural approaches for five surveillance targets on a chronological holdout. Simple regression models recorded the lowest measured error for three targets, and the value of training jointly across targets varied.

## Introduction

Wastewater-based epidemiology uses measurements from pooled wastewater to track community-level signals of infectious disease. Repeated sampling can show how those signals change over time and complement clinical surveillance. A reliable short-term forecast could help monitoring teams anticipate changes before the next round of measurements arrives.

WBE-Bench asks whether training a model across several wastewater targets improves the next week's forecast enough to outperform simple baselines. The study compares the approaches on later observations held out from training.

## Data

WastewaterSCAN collected the historical wastewater-solids measurements used in the benchmark. The study covers 191 facilities across 40 U.S. states and the District of Columbia. The five primary targets are norovirus GII, rotavirus, respiratory syncytial virus (RSV), influenza A, and SARS-CoV-2. [WastewaterSCAN](https://www.wastewaterscan.org/)

The study used two archived releases from the Stanford Digital Repository. The dates below describe the inputs used in the benchmark.

| Source file | Dates used | Stanford Digital Repository |
| --- | --- | --- |
| `wwscan_data_descriptor_SDR_2024_Update.csv` | January 2022 to June 2024 | [2022–2024 data deposit](https://doi.org/10.25740/hj801ns5929) |
| `WWSCAN_AllPlants_SDR_2025.csv` | July 2024 to September 15, 2025 | [2024–2025 data deposit](https://doi.org/10.25740/jd535xb1898) |

## Methods

- **Forecast target.** The benchmark aggregates measurements into weekly averages for each site and target and evaluates forecasts on a log10 concentration scale. Missing weeks break the sequence of recent observations used for a forecast.
- **Models.** The comparison includes persistence, seasonal naive, lag-linear regression, ridge regression, random forest, and ARIMA alongside single-task and two multi-task long short-term memory (LSTM) models. The multi-task models train across all targets together or within target groups.
- **Evaluation.** The final 183 days form the test window. The study compares forecasts using mean absolute error (MAE) and checks ranking stability across earlier time windows, repeated training runs, and held-out sites.

## Results on the final holdout

**Lag-linear or ridge regression had the lowest measured error for three of the five primary targets.** The table reports the lowest numerical MAE for each target and the number of site-week forecasts behind it.

| Target | Model with lowest measured MAE | MAE | Site-week forecasts |
| --- | --- | ---: | ---: |
| Norovirus GII | Lag-linear regression | 0.192 | 3,887 |
| Rotavirus | Ridge regression | 0.352 | 2,009 |
| RSV | Single-task LSTM | 0.266 | 797 |
| Influenza A | Ridge regression | 0.269 | 1,045 |
| SARS-CoV-2 | Grouped multi-task LSTM | 0.247 | 3,813 |

![A grouped bar chart comparing the holdout mean absolute error of nine forecasting approaches across five wastewater targets.](figures/holdout-mae.png)

**Figure 2.** Mean absolute error (MAE) on the final holdout, measured in log10 concentration units. Shorter bars indicate smaller errors within each target. The hatched seasonal-naive bars use a smaller subset with sufficient seasonal history.

## Discussion and limitations

- Some model scores were close. For SARS-CoV-2, grouped multi-task learning lowered MAE relative to ridge by about 0.0028, and the 95% confidence interval for the difference crossed zero.
- The primary evaluation pooled eligible site-week errors. Sites with more forecasts contributed more to the score, and some rankings changed when sites were weighted equally or the final partial week was omitted.
- The benchmark evaluates wastewater concentrations for site-weeks with sufficient recent history and a positive observed concentration. Its results apply to that forecasting task and the studied network.

## Contribution

Ezra Weng, first author, led the computational analysis, including the comparison of statistical baselines with single-task and multi-task forecasting models.

## Availability

The analysis repository is private.
