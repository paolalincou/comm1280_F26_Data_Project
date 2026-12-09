# Data Files for COMM1280 Final Data Project

This folder contains the datasets and data preparation notebooks used to examine the relationship between campus size, housing capacity, weather and reported COVID-19 cases across universities in the United States.

## Raw Data

- **colleges.txt:** Original college COVID-19 data from The New York Times, containing reported cases across universities, geographic information and university identification numbers.
- **hd2020.csv:** University location data from IPEDS, containing institution names, identification numbers, cities, states, latitudes and longitudes. This dataset was used to match universities with historical weather data.

## Cleaned Data

- **college_covid_cleaned.csv:** Cleaned version of the original COVID-19 dataset used to compare reported cases across universities and states.
- **college_weather.csv:** Combined university COVID-19 and historical temperature dataset using weather data from Open-Meteo. After excluding missing values, 1,595 universities were included in the final temperature analysis.

## Jupyter Notebooks

- **DATA SET 1.ipynb:** Initial exploration and analysis of reported COVID-19 cases across universities.
- **UpdatedCode.ipynb:** Updated data analysis notebook used to explore university COVID-19 cases, housing capacity and enrollment.

## Data Sources

- [The New York Times College COVID-19 Dataset](https://github.com/nytimes/covid-19-data/tree/master/colleges)
- [IPEDS University Data](https://nces.ed.gov/ipeds/)
- [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api)

Together, these datasets help us explore how university characteristics and environmental conditions relate to reported COVID-19 cases.


