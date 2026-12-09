# Data Analysis for COMM1280 Final Data Project

- `UpdatedCode.ipynb`: COVID-19 distributions, state comparisons, and campus housing capacity versus reported cases per 1,000 enrolled students.
- `Weather_Analysis.ipynb`: IPEDS location matching, Open-Meteo historical temperatures, correlation and scatterplot.

## Findings
The weather analysis matched 1,908 colleges; 1,595 had complete analysis values. Average temperature from January 1 to May 26, 2021 had an extremely weak positive correlation with reported 2021 cases (r = 0.0456). Housing capacity also showed no clear strong pattern in the original scatterplot. Neither analysis establishes causation. Weather comparisons use raw counts, and enrollment, reporting practices and missing values are limitations.

## Running the notebooks
Keep the notebooks in `analysis/` and the datasets in `../data/`. The housing input is expected at `../data/raw/campus-beds (1).csv`; adjust if your actual filename differs. The weather notebook uses `../data/clean/college_weather.csv`, saved during the original weather collection. The redundant third-source merge in the original notebook was removed because it reused COVID data.
