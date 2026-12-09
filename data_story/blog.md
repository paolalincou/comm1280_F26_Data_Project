# Campus Life During COVID-19: How Do Campus Size, Housing and Weather Relate to Reported Cases?

When COVID-19 disrupted college life, universities had to rethink how students lived, learned and interacted. Dorms became a particular concern because students shared bedrooms, bathrooms and common spaces. Climate may also influence how much time students spend indoors. But how do campus size, on-campus housing and local temperatures relate to reported COVID-19 cases?

We expected larger universities to report more cases in absolute numbers because they have more students. We also hypothesized that universities with greater housing capacity relative to enrollment would report more cases per 1,000 students, and that colder campuses would report more cases in 2021.

## What the data tells us

We used three main datasets: the [New York Times college COVID-19 dataset](https://github.com/nytimes/covid-19-data/tree/master/colleges), a campus housing dataset and [Open-Meteo historical weather data](https://open-meteo.com/en/docs/historical-weather-api). We also used 2020 IPEDS campus coordinates to connect universities to local weather observations.

The COVID-19 dataset contained 1,948 college records dated May 26, 2021. We cleaned the data by removing duplicates, missing essential values and negative case counts. The original dataset contained 708,173 reported cases, with an average of approximately 364 cases per record and a median of 114.5. This suggests that a relatively small number of colleges with high case counts pulled the average upward.

![Distribution of cases](../outputs/case_distribution.png)

## Campus size: Why bigger numbers do not always mean greater risk

![Colleges with the most reported cases](../outputs/top_colleges.png)

Some universities reported substantially more cases than others. However, larger universities may naturally report more cases simply because they have more people. State totals can also reflect how many colleges are included in each state. These charts describe differences in reported case counts, but we did not independently calculate a correlation between enrollment and case counts. Campus size is therefore a possible explanation, not a confirmed statistical finding.

![State totals](../outputs/top_states.png)

![State averages](../outputs/state_averages.png)

## Does campus housing explain the difference?

The housing dataset contained 693 records. Matching colleges by name produced a merged table of 472 records. To make colleges more comparable, we calculated housing capacity as a percentage of total enrollment and reported COVID-19 cases per 1,000 enrolled students.

![Housing capacity versus reported cases](../outputs/housing_vs_cases.png)

The scatterplot does not show a strong, clear relationship. As housing capacity increases, reported case rates remain widely scattered. This does not provide strong visual support for our hypothesis. We did not calculate a numerical correlation or significance test for this comparison.

## Did colder universities report more COVID-19 cases?

For our third dataset, we collected daily average temperatures in Fahrenheit from Open-Meteo between January 1 and May 26, 2021. We matched COVID-19 records to campus coordinates using IPEDS university identification numbers and calculated the average temperature for each campus over this period.

We initially matched 1,908 universities. After excluding 313 records without usable temperature or 2021 case values, our final weather analysis included 1,595 universities.

![Average temperature versus reported COVID-19 cases in 2021](../outputs/weather_vs_cases.png)

We calculated a Pearson correlation coefficient of **0.0456**, indicating an extremely weak positive linear relationship between average temperature and reported 2021 COVID-19 cases. The scatterplot shows no clear linear trend. Our hypothesis that colder universities would report more cases was therefore not supported by this analysis.

Unlike the housing analysis, the weather comparison uses raw case counts rather than cases adjusted for enrollment. University size may therefore influence this result.

## How the three datasets connect

Together, the three datasets help us explore why reported COVID-19 cases differed across universities. The first dataset shows that cases were unevenly distributed across colleges and states, highlighting why campus size matters when interpreting raw counts. The second examines whether housing capacity relative to enrollment helps explain differences in reported case rates. The third tests whether local average temperature is associated with reported case counts.

Neither housing capacity nor average temperature alone shows a clear relationship with the respective COVID-19 outcome. These findings suggest that looking at a single campus characteristic may not be enough to understand disease transmission. The two comparisons use different samples and outcome measures, so they should not be treated as a combined statistical model.

## What else could explain the spread?

Housing capacity measures available beds, not actual occupancy or how crowded individual dorms were. Other possible factors include dorm size, classroom density, attendance policies, testing availability, student health services, university policies and local infection levels. These factors were not tested in our analysis.

## Limitations

Reported cases depend on testing and reporting practices and may include people other than students. Cases per 1,000 enrolled students should not be interpreted as an individual student's infection probability. The weather analysis uses raw counts, excludes incomplete records and averages temperature over several months, potentially masking shorter seasonal patterns. Correlation does not establish causation, and a near-zero Pearson correlation does not rule out nonlinear relationships or effects involving other variables.

## The takeaway

Campus size is an important consideration when comparing raw case counts, although its independent relationship with cases was not tested. Our research did not find clear evidence that housing capacity or average temperature alone explains differences in reported college COVID-19 cases. Universities are complex environments where student behavior, residential conditions, health resources and campus policies may interact. Future research could incorporate actual dorm occupancy, enrollment-adjusted weather comparisons, instruction formats and testing data to better understand respiratory illness transmission on campus.

**Data note:** The housing dataset's original publisher and year are not specified in the notebook. Weather replaces the earlier proposed instruction-format dataset, which had reloaded the COVID-19 data rather than providing independent evidence about teaching formats.
