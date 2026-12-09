# Campus life during COVID-19: Did housing make a difference?

When COVID-19 disrupted college life, universities had to rethink how students lived, learned and interacted. Dorms became a particular concern because students shared bedrooms, bathrooms and common spaces. But did universities with more on-campus housing actually report higher COVID-19 case rates?

Our hypothesis was that universities with greater housing capacity relative to enrollment would report more cases per 1,000 students.

## What the data tells us

We used the [New York Times college COVID-19 dataset](https://github.com/nytimes/covid-19-data/tree/master/colleges), containing 1,948 college records dated May 26, 2021, and a campus housing dataset containing 693 records. We cleaned the COVID-19 data by removing duplicates, missing essential values and negative case counts. We matched colleges by name; the notebook's final merged table contains 472 records.

Across the original COVID-19 dataset, there were 708,173 reported cases. The average was approximately 364 cases per record, but the median was only 114.5. This suggests that a relatively small number of colleges with very high case counts pulled the average upward.

![Distribution of cases](case_distribution.png)

## Why bigger numbers do not always mean greater risk

![Colleges with the most reported cases](top_colleges.png)

Some universities reported substantially more cases than others. However, larger universities may naturally report more cases simply because they have more people. State totals can also reflect how many colleges are included in each state.

![State totals](top_states.png)

![State averages](state_averages.png)

## Does campus housing explain the difference?

To make colleges more comparable, we calculated housing capacity as a percentage of total enrollment and reported COVID-19 cases per 1,000 enrolled students.

![Housing capacity versus reported cases](housing_vs_cases.png)

The scatterplot does not show a strong, clear relationship. As housing capacity increases, reported case rates remain widely scattered. This does not provide strong visual support for our hypothesis. The notebook does not calculate a numerical correlation coefficient or a significance test.

## What else could explain the spread?

Housing capacity measures available beds, not actual occupancy or how crowded individual dorms were. Other possible explanations include class attendance, testing availability, student health services, university policies and local infection levels. These factors were not tested in our analysis. Reported cases may also include people other than students, so cases per 1,000 enrolled students should not be interpreted as an individual student's infection probability.

## The takeaway

Campus housing alone does not appear to explain the variation in reported COVID-19 case rates. Universities should be understood as complex environments where housing, health resources and student behavior may interact. Future research could incorporate actual dorm occupancy, pandemic-era instruction formats and testing data to better understand these differences.

**Data note:** The notebook labels a third dataset as instruction format, but actually reloads the cleaned COVID-19 dataset. It therefore does not provide independent evidence about teaching formats. The housing dataset's original publisher and year are not specified in the notebook.
