# From Rows to Rhythm: Summaries, Time Series, and Trustworthy Plots

A spreadsheet has 240 temperature readings, one every hour, from several monitoring stations. Which station had the highest daily average? Did the readings cover every hour? Does a scatter plot show a relationship, or merely a few unusual points? These questions sound related, but each asks for a different transformation of the data. A reliable analysis keeps those transformations visible rather than treating a tidy table as proof that everything is understood.

This article connects three useful ideas: reshaping and counting observations, respecting time order, and plotting numeric data for inspection. The ideas are practical extensions of a pandas-focused discussion of pivot tables, cross-tabulations, and time-series manipulation. The source section describes those tools and common operations such as resampling, rolling calculations, and filling missing values. The workflow here adds explicit checks so a summary can be traced back to the rows that produced it.

## Summaries answer specific questions

A pivot table arranges observations by one or more grouping dimensions and applies an aggregation to a measured value. For example, a table might put stations in rows, days in columns, and the mean temperature in each cell. It is not just a rearranged copy of the source data: each cell represents a calculation over a group of records.

A cross-tabulation, often called a contingency table, instead counts combinations of categorical variables. A table of station by alert status can show how many readings at each station were marked normal, elevated, or missing a classification. Counts are not rates. If one station logged twice as many readings as another, raw counts alone may mislead. Row-normalizing the table divides each count by its row total, making each row a distribution that sums to one when the row total is positive.

The choice of aggregation is part of the question. A sum of hourly precipitation measures accumulated precipitation, while a mean describes average hourly precipitation. A count describes how many records exist, not how many distinct hours were observed. The number of records can exceed the number of time points if duplicate timestamps are present.

### A worked example: hourly sensor readings

Suppose a monitoring team records temperature by station and hour. Consider these six valid rows, in degrees Celsius:

| Station | Hour | Temperature | Status |
|---|---:|---:|---|
| A | 00 | 10 | Normal |
| A | 01 | 12 | Elevated |
| A | 02 | 14 | Elevated |
| B | 00 | 8 | Normal |
| B | 01 | 10 | Normal |
| B | 02 | 12 | Elevated |

First calculate mean temperature by station. For A, $(10+12+14)/3=36/3=12$. For B, $(8+10+12)/3=30/3=10$. The grand mean is $(36+30)/6=66/6=11$. The station means are not the same as the grand mean in every possible dataset; here they average to 11 because both stations have three observations.

A pivot table with station as rows, hour as columns, and mean temperature as the aggregation would reproduce the individual temperatures in this tiny dataset because there is only one reading per station-hour cell. If a station-hour had multiple readings, the cell would average them. That detail matters: a pivot table can conceal replication unless the analyst also inspects counts.

Now cross-tabulate station and status. Station A has one Normal and two Elevated readings. Station B has two Normal and one Elevated reading. Each station has three observations, so row-normalized proportions are A: $1/3$ Normal and $2/3$ Elevated; B: $2/3$ Normal and $1/3$ Elevated. Each row sums to one. These proportions describe the recorded rows in this example. They do not establish that a station is more likely to produce elevated readings in a wider population, nor do they explain why readings differ.

The arithmetic also provides a simple verification. The two station totals, 36 and 30, sum to 66, which equals the total of all six readings. Their counts, 3 and 3, sum to 6. If a grouped calculation does not reconcile with the source total and count, investigate missing values, filtering, duplicate rows, or grouping rules before interpreting it.

## Missing cells are not automatically zeros

A pivot table often displays combinations for which no records exist. That blank cell means the data contain no observed value for that group under the chosen operation. It does not automatically mean the measurement was zero. Replacing blanks with zero can be appropriate for some quantities, such as a verified absence of recorded transactions in a complete accounting extract. It can be wrong for sensor data where a blank means a device stopped reporting.

Keep three states distinct where possible: a measured zero, a missing measurement, and a group with no rows. They have different meanings. Record the number of observations behind each summary, and document whether missing values are excluded, imputed, or treated as a category. The source discussion recommends handling missing values and checking consistency; the exact policy depends on the measurement process and the question.

A merge or join can create similar surprises. Keys with different types or spellings may fail to match, while repeated keys can multiply rows. Before joining tables, check key uniqueness when one-to-one matching is expected, and compare row counts before and after the operation. A successful software call only tells you the operation ran, not that its result reflects the intended relationships.

## Time series need a calendar, not just a column

A time series has observations associated with timestamps, and its ordering is analytically meaningful. Before calculating a rolling average or aggregating by week, check that timestamps parse correctly, that the timezone convention is known, and that duplicate times are understood. If the expected sampling interval is hourly, inspect gaps as well as records. Six rows do not necessarily represent six consecutive hours.

Resampling groups observations into time intervals and applies an aggregation. Summing hourly rainfall by day is sensible when the readings represent incremental amounts. Averaging hourly temperatures may be useful for a daily mean, but it answers a different question. Interval boundaries and labels matter: a weekly bin may be anchored to a particular weekday, and values near midnight can fall into different days depending on timezone handling.

A rolling calculation applies a function to a moving window. A three-observation rolling mean is not necessarily a three-hour mean. It is a three-hour mean only when the observations are appropriately spaced and the window definition matches the sampling schedule. With a full-window rule, the first two values in a three-point rolling mean are undefined because there are not yet three observations. A time-based window and a fixed-count window can behave differently when timestamps are irregular.

Forward filling copies the last observed value into later missing positions. That may be defensible for a slowly changing state that remains valid until updated. It may be inappropriate for a temperature sensor or a rapidly changing signal, where copying an old reading invents apparent stability. Filling is an assumption about the process, not a neutral cleanup step. Preserve an indicator of which values were filled and report the rule.

Forecasting is another step beyond summarization. A forecast depends on a model, its assumptions, and evaluation on data not used to fit it. A plotted trend or rolling mean does not itself validate a forecast. Likewise, a decomposition into trend, seasonal, and residual components is model-based, and its usefulness depends on having a suitable series and period. Treat these as analysis choices, not automatic properties revealed by a chart.

## Make plots serve the analysis

A scatter plot places paired numeric observations on horizontal and vertical axes. It can expose curvature, clusters, outliers, and changing spread that a single correlation number may hide. A histogram groups one numeric variable into bins to show its distribution. Its appearance depends on the binning rule, so a different bin width can reveal or obscure detail.

Label axes with units, state the observation period where relevant, and explain whether points represent individual measurements or aggregated values. A chart is descriptive: a visible association does not establish causation, and a histogram does not show how observations are ordered in time. For a time series, a line plot with a time axis may be more suitable than a scatter plot if the goal is to show sequence. Choose the display to match the question.

A reproducible plotting workflow should preserve the input file, the exact command or script, the software environment, and the resulting image. It should also make omissions visible. If rows with missing or infinite numeric values are excluded, report how many were omitted and examine whether those omissions are patterned. A plot based on complete cases can describe a different subset from the one the researcher intended to study.

## A compact analysis checklist

1. Define the observation unit and the question before grouping.
2. Validate column names, data types, units, keys, timestamps, and expected sampling frequency.
3. Check duplicate records and missingness before aggregating or joining.
4. Choose an aggregation that matches the measurement meaning, then retain counts alongside summary values.
5. Reconcile grouped totals and counts against the input where such checks are meaningful.
6. Label figures clearly, record omitted observations, and avoid causal or inferential claims that the analysis did not test.

These steps are useful in environmental monitoring, laboratory quality control, operations reporting, and exploratory research. A daily mean can summarize noisy readings, a cross-tab can show category composition, and a scatter plot can help locate unexpected structure. None replaces understanding how the data were collected.

## Exercises with short answers

**1.** A day has three valid temperature readings of 5, 7, and 12 degrees. What is the mean? **Answer:** $(5+7+12)/3=24/3=8$ degrees.

**2.** A station has zero rows for a particular day. Should its daily mean be recorded as zero? **Answer:** No. There is no observed group value to average. A zero would be a separate, substantive measurement.

**3.** Readings arrive at 00:00, 01:00, and 04:00. Does a three-observation rolling mean necessarily describe a three-hour period? **Answer:** No. It spans observations at uneven time gaps. Check timestamps and choose a window definition that matches the analysis.

**4.** A row-normalized cross-tab has proportions 0.25 and 0.75. What does that say? **Answer:** Within that row, the observed counts divide in those proportions. It does not establish causation or population-level uncertainty.

The useful habit is to treat every table cell and plotted mark as the result of a documented decision. Grouping, time handling, missing-data rules, and display choices are part of the analysis itself. Make them explicit, check their arithmetic, and your summaries become easier to reproduce and much harder to misread.

---

Published 2026-12-01.

**Source:** Python in Excel Advanced- Mastering Data Analysis, section **2 Bob 30 103 Tablet**.

This is an original explanatory note; the source book is not redistributed.
