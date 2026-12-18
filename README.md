
# Formula 1 Historical Performance Analysis (1950–2024)

### Data Analytics Essentials — Final Portfolio

## Project Overview

This project presents an end-to-end data analytics workflow investigating historical Formula 1 performance between 1950 and 2024.

Using 26,759 race results and six relational data tables, the project examines starting grid positions, constructor competitiveness, vehicle reliability and circuit-level retirement rates.

The analysis demonstrates practical competencies in data preparation, transformation, descriptive statistics, relational database querying, interactive data visualization and ethical data interpretation.

## Tools and Technologies

| Technology | Application |
|---|---|
| Google Sheets and Microsoft Excel | Data cleaning, transformation and descriptive statistics |
| Oracle APEX | Relational database implementation |
| SQL | Analytical querying and data validation |
| Tableau Public | Interactive dashboard and data storytelling |
| GitHub | Portfolio documentation and publication |

## Table of Contents

- [Part A — Problem Definition and Data Dictionary](#part-a--problem-definition-and-data-dictionary)
- [Part B — Data Cleaning, Transformation and Statistics](#part-b--data-cleaning-transformation-and-statistics)
- [Part C — Relational Querying in SQL](#part-c--relational-querying-in-sql)
- [Part D — Interactive Dashboard and Executive Storytelling](#part-d--interactive-dashboard-and-executive-storytelling)
- [Part E — Data Ethics and Bias Audit](#part-e--data-ethics-and-bias-audit)
- [Conclusion](#conclusion)
- [References](#references)

---




## Part A — Problem Definition and Data Dictionary

### A1. Problem Definition

Formula 1 is a competitive motorsport where race outcomes are influenced by starting grid positions, driver performance, constructor competitiveness, vehicle reliability and circuit characteristics.

The goal of this project is to investigate historical Formula 1 race data to identify patterns, relationships and trends that influence race outcomes and constructor performance.

The project uses Google Sheets for data cleaning, transformation and descriptive statistics, Oracle SQL for relational querying, and Tableau Public for interactive data visualization.

The objective is to transform raw racing data into meaningful insights that support evidence-based decision-making and a better understanding of competitive performance in Formula 1.

### A2. Research Questions

1. What is the relationship between starting grid position and final finishing position in Formula 1 races?
2. Which constructors achieve the highest race win rates, and how does their performance vary across seasons?
3. What are the most frequently recorded causes of race retirement, and how have retirement rates changed over time?
4. Which racing circuits have the highest rate of race retirements, and how do these rates vary across locations?

### A3. Dataset Description

| Attribute | Description |
|---|---|
| Dataset | Formula 1 World Championship (1950–2024) |
| Publisher | Vopani |
| Platform | Kaggle |
| Original Data Source | Ergast Motor Racing Database |
| Coverage | 1950–2024 |
| Collection Method | Secondary data collection |
| File Format | CSV |
| Selected Relational Tables | 6 |
| Total Source Variables | 61 |

The dataset contains historical Formula 1 racing information compiled from the Ergast Motor Racing Database. It organizes race results, constructor performance, driver information, circuit characteristics and race statuses into structured relational CSV files.

### A4. Data Dictionary
**Supporting File:** [Download the Complete Data Dictionary](Formula%201%20data%20analytics%20portfolio.xlsx)

The complete 61-variable data dictionary is available in the Data Dictionary worksheet of the accompanying Excel workbook.
The dictionary includes field names, intended data types, primary and foreign key classifications, and variable descriptions.

#### Relational Table Overview

| Table | Primary Key | Foreign Keys | Description |
|---|---|---|---|
| Results | resultId | raceId, driverId, constructorId, statusId | Individual race results and performance statistics |
| Races | raceId | circuitId | Race information, dates and championship seasons |
| Drivers | driverId | None | Driver information |
| Constructors | constructorId | None | Constructor information |
| Circuits | circuitId | None | Racing circuit information and geographical locations |
| Status | statusId | None | Race completion and retirement classifications |

### A5. Initial Data Quality Assessment

An initial data quality audit was conducted using Google Sheets to evaluate data completeness, primary key uniqueness and referential integrity before performing cleaning and transformation.

#### Missing Value Assessment

| Table | Missing Values | Missing Data (%) |
|---|---:|---:|
| Results | 122,887 | 25.51% |
| Races | 11,349 | 56.04% |
| Drivers | 1,559 | 20.12% |
| Constructors | 0 | 0.00% |
| Circuits | 0 | 0.00% |
| Status | 0 | 0.00% |
| **Total** | **135,795** | — |

The audit identified 135,795 missing-value placeholders represented by the notation `\N`. No empty cells were detected within the audited data ranges.

The Races table had the highest proportion of missing data at 56.04%, followed by the Results table at 25.51% and the Drivers table at 20.12%.

Potential explanations include differences in historical data collection practices, unavailable timing information and racing sessions that were not applicable during certain championship seasons.

#### Primary Key and Referential Integrity Assessment

- No duplicate primary keys were detected.
- No missing primary keys were detected.
- Five foreign key relationships were evaluated.
- Zero invalid foreign key references were identified.

These findings support the uniqueness of the primary keys and the referential integrity of the selected relational tables.

#### Data Quality Treatment

Missing values were evaluated according to their analytical significance rather than indiscriminately removing affected records.

Missing-value placeholders were standardized, relevant numerical and date fields were converted into appropriate data types, and legitimate race outcomes were maintained.



## Part B — Data Cleaning, Transformation and Statistics

### B1. Data Cleaning Methodology

Data cleaning and transformation were performed using Google Sheets, with the completed workbook exported in Microsoft Excel (.xlsx) format.

The original Results dataset contained 26,759 records and 18 variables. A separate Cleaned Data worksheet was created to preserve the integrity of the original dataset and support reproducibility.

The cleaning process included:

- Assessment of missing values across the original variables.
- Validation of primary key uniqueness.
- Verification of foreign key relationships.
- Replacement of 122,887 missing-value placeholders with blank cells in the Results dataset.
- Conversion of relevant fields into appropriate numerical data types.
- Preservation of legitimate historical race outcomes.

No duplicate primary keys were identified, and no race records were removed during the documented cleaning process.

A reproducible Cleaning Log was maintained to document the identified issues, cleaning actions, methods, affected values and justifications.

### B2. Data Transformation and Calculated Columns

Three calculated columns were introduced to support further analysis.

| Calculated Column | Purpose |
|---|---|
| Race Year | Retrieves the championship season associated with each race result |
| Positions Gained | Calculates the difference between starting grid position and final finishing position |
| Race Outcome | Classifies race results according to their recorded outcomes |

These transformations expanded the Results dataset from 18 original variables to 21 analytical variables.

### B3. Descriptive Statistics

Descriptive statistics were calculated for Points, Laps Completed, Fastest Lap Speed and Positions Gained.

| Statistic | Points | Laps Completed | Fastest Lap Speed | Positions Gained |
|---|---:|---:|---:|---:|
| Count | 26,759 | 26,759 | 8,252 | 15,746 |
| Mean | 1.99 | 46.30 | 204.12 | 3.02 |
| Median | 0 | 53 | 204.89 | 2 |
| Mode | 0 | 0 | 207.07 | 0 |
| Standard Deviation | 4.35 | 29.50 | 21.38 | 5.10 |
| Minimum | 0 | 0 | 89.54 | -27 |
| Maximum | 50 | 200 | 257.32 | 30 |

The differences in observation counts reflect the availability of valid data for each analytical variable.

### B4. Outlier Detection and Verification

The Interquartile Range (IQR) method was applied to the Laps Completed variable to identify potential statistical outliers.

| Outlier Assessment | Value |
|---|---:|
| First Quartile (Q1) | 23 |
| Third Quartile (Q3) | 66 |
| Interquartile Range | 43 |
| Lower Boundary | -41.5 |
| Upper Boundary | 130.5 |
| Maximum Observed Value | 200 |
| Outlier Status | Outlier Detected |
| Race | Indianapolis 500 |
| Year | 1960 |

The maximum observed value of 200 laps exceeded the upper outlier boundary of 130.5 laps.

The observation was traced to the 1960 Indianapolis 500. Rather than treating this observation as a data entry error, it was retained because it represents a historical race with a different race distance and format.

This demonstrates the importance of contextual verification before removing statistical outliers.

### B5. Exploratory Data Visualization

Two histograms were developed to examine the distributions of selected numerical variables.

**Distribution of Laps Completed**

The histogram illustrates the distribution of completed laps across historical race results. The presence of unusually high lap counts supports the findings of the IQR outlier assessment.

**Distribution of Points Scored**

The histogram demonstrates a strongly right-skewed distribution, with most observations recording relatively low points and a smaller proportion recording substantially higher values.

Historical changes in Formula 1 scoring systems should be considered when interpreting this distribution.

Both exploratory charts are available within the accompanying Excel workbook.

### B6. Supporting Workbook

[Download the Formula 1 Data Analytics Portfolio Workbook](Formula%201%20data%20analytics%20portfolio.xlsx)


The workbook contains the original data, cleaned data, calculated columns, descriptive statistics, exploratory charts, cleaning log, missing-value analysis, data dictionary and data quality assessment.



## Part C — Relational Querying in SQL

### C1. Relational Database Design

Oracle APEX was used to implement a relational database consisting of six interconnected tables.

The Results table serves as the central analytical table, while the Races, Drivers, Constructors, Circuits and Status tables provide supporting contextual information.

| Database Table | Records | Primary Key |
|---|---:|---|
| F1_RESULTS | 26,759 | resultId |
| F1_RACES | 1,125 | raceId |
| F1_DRIVERS | 861 | driverId |
| F1_CONSTRUCTORS | 212 | constructorId |
| F1_CIRCUITS | 77 | circuitId |
| F1_STATUS | 139 | statusId |

### C2. Database Relationships

The relational database schema diagram is included in the [SQL submission archive](F1_SQL_Submission.zip), illustrating the six selected tables and five one-to-many relationships.
Five one-to-many relationships were identified using primary and foreign keys.

| Parent Table | Child Table | Relationship Key |
|---|---|---|
| Circuits | Races | circuitId |
| Races | Results | raceId |
| Drivers | Results | driverId |
| Constructors | Results | constructorId |
| Status | Results | statusId |

The relational structure supports efficient data retrieval, minimizes unnecessary duplication and enables multitable analytical queries.

### C3. Database Implementation and Validation

The six source CSV files were imported into Oracle APEX.

The accompanying SQL script documents table creation, data import procedures, record count validation, primary key validation and foreign key integrity checks.

Initial referential integrity checks identified no invalid foreign key references across the five relationships.

### C4. Analytical SQL Queries

Six analytical queries were developed to address the four research questions.

| Query | Analytical Objective | Research Question |
|---|---|---|
| Q1 | Relationship between starting grid and finishing position | RQ1 |
| Q2 | Historical constructor win rates | RQ2 |
| Q3 | Constructor performance across seasons | RQ2 |
| Q4 | Most frequently recorded causes of retirement | RQ3 |
| Q5 | Historical retirement rates by season | RQ3 |
| Q6 | Retirement rates by circuit and geographical location | RQ4 |

The analytical queries demonstrate the application of:

- SELECT and WHERE clauses
- ORDER BY
- COUNT, SUM and AVG aggregate functions
- GROUP BY and HAVING clauses
- CASE expressions
- INNER JOIN operations
- Multitable relational querying
- Percentage and rate calculations

### C5. Key SQL Findings

#### Starting Grid and Finishing Position

Drivers starting from pole position achieved an average finishing position of 2.36, compared with an average finishing position of 7.92 for drivers starting tenth.

This indicates a positive relationship between starting grid position and final finishing position.

#### Constructor Performance

Among constructors participating in at least 20 races, Mercedes achieved the highest historical win rate.

| Constructor | Win Rate |
|---|---:|
| Mercedes | 40.69% |
| Lotus-Climax | 39.29% |
| Matra-Ford | 39.13% |

Seasonal analysis also revealed changes in constructor dominance across different championship periods.

#### Causes of Race Retirement

| Retirement Cause | Recorded Retirements |
|---|---:|
| Engine | 2,026 |
| Accident | 1,062 |
| Collision | 854 |
| Gearbox | 810 |
| Spun off | 795 |

Engine failure was the most frequently recorded cause of retirement.

Historical retirement rates also declined substantially over the period studied.

#### Circuit-Level Retirement Rates

| Circuit | Retirement Rate |
|---|---:|
| Fair Park | 68.00% |
| Sebring International Raceway | 66.67% |
| Phoenix Street Circuit | 60.76% |
| Le Mans | 60.00% |
| Donington Park | 60.00% |

Circuit-level retirement rates should be interpreted alongside participation counts, historical racing conditions and differences in racing eras.

### C6. Supporting SQL Files

- [View the Complete SQL Script](F1_Analysis.sql)
- [Download SQL Script and Query Outputs](F1_SQL_Submission.zip)

The submission archive contains six exported analytical query results and an additional race status validation file.



## Part D — Interactive Dashboard and Executive Storytelling

### D1. Dashboard Overview

An interactive dashboard was developed using Tableau Public to explore historical Formula 1 performance between 1950 and 2024.

The dashboard integrates multiple analytical perspectives to address the four research questions and communicate the findings through interactive data visualization.

**[View the Live Interactive Tableau Dashboard](https://public.tableau.com/views/Formula1HistoricalPerformanceAnalysis1950-2024/Formula1HistoricalPerformanceDashboard)**

### D2. Dashboard Preview

![Formula 1 Historical Performance Dashboard](Formula_1_Dashboard.png)

*Figure 2. Formula 1 Historical Performance Analysis Dashboard (1950–2024).*

### D3. Dashboard Visualizations

The dashboard consists of six visualizations across four distinct chart types.

| Visualization | Chart Type | Analytical Purpose |
|---|---|---|
| Starting Grid vs Finishing Position | Scatter Plot | Examine the relationship between starting and finishing positions |
| Historical Constructor Win Rates | Bar Chart | Compare historical constructor competitiveness |
| Constructor Performance Across Seasons | Line Chart | Identify changes in constructor dominance between 2010 and 2024 |
| Most Common Retirement Causes | Bar Chart | Identify the leading causes of race retirement |
| Historical Retirement Rates | Line Chart | Examine changes in race retirement rates over time |
| Retirement Rates by Circuit | Geographical Map | Explore geographical variations in race retirement rates |

### D4. Interactive Dashboard Features

Two interactive filters were incorporated to support user-driven exploration.

- **Season Range:** Allows users to examine retirement trends across selected championship seasons.
- **Select Constructors:** Allows users to compare selected constructors across seasons.

Interactive tooltips provide additional contextual information for individual data points.

### D5. Executive Summary

This project investigates historical Formula 1 performance between 1950 and 2024, focusing on starting grid positions, constructor performance, race retirements and circuit-level retirement rates.

Oracle SQL was used to query and analyse the dataset, while Tableau Public was used to communicate the findings through six interactive visualizations.

#### Finding 1 — Starting grid position is a significant predictor of finishing position.

The regression analysis of 15,746 race results revealed a statistically significant positive relationship between starting grid position and final finishing position (R² = 0.4234, p < 0.0001).

Starting grid position explains approximately 42.34% of the observed variation in finishing position. However, other factors also contribute substantially to race outcomes.

#### Finding 2 — Constructor dominance varies significantly across historical periods.

Mercedes recorded the highest historical win rate of 40.69% among constructors with at least 20 races entered, followed by Lotus-Climax at 39.29% and Matra-Ford at 39.13%.

The analysis of constructor performance between 2010 and 2024 also demonstrates shifts in competitive dominance, particularly between Mercedes and Red Bull.

#### Finding 3 — Race retirement rates have declined substantially over time.

Historical retirement rates frequently ranged between 40% and 50% during the earlier decades of Formula 1, declining to approximately 10% by 2024.

Engine failure was the most frequently recorded retirement cause, accounting for 2,026 retirements, followed by accidents (1,062) and collisions (854).

Circuit-level analysis identified Fair Park as having the highest historical retirement rate of 68.00%, although its relatively small sample of 25 participations should be considered when interpreting this result.

### D6. Actionable Recommendations

#### 1. Prioritize Qualifying Performance

Constructors should invest in qualifying strategies, vehicle setup and driver preparation to improve starting grid positions and increase the likelihood of favourable race outcomes.

#### 2. Benchmark Successful Constructors

Teams should evaluate the performance patterns of historically successful constructors to identify potential opportunities for improving technical development, operational efficiency and competitive strategy.

#### 3. Strengthen Reliability and Circuit-Specific Risk Management

Constructors should prioritize engine reliability, preventive maintenance and circuit-specific preparation.

Historical retirement rates should be evaluated alongside participation volumes and racing eras to avoid drawing misleading conclusions from small samples or outdated conditions.



## Part E — Data Ethics and Bias Audit

Although the Formula 1 dataset provides broad historical coverage, several limitations must be considered when interpreting the findings. Changes in technical regulations, safety standards, race calendars, classification rules and vehicle reliability between 1950 and 2024 limit the comparability of results across different racing eras. Historical records may also contain missing or inconsistent information. The exclusion of race results without classified finishing positions from the regression analysis introduces potential selection bias, while circuits with relatively few participations may produce misleadingly high retirement rates. Additionally, the dataset does not sufficiently capture socioeconomic barriers, gender representation or unequal access to professional motorsport. Therefore, historical performance statistics should not be interpreted as definitive measures of individual driver ability, constructor quality or current circuit safety. Responsible interpretation requires transparent documentation of exclusions, consideration of sample sizes and recognition that statistical associations do not establish causation.




## Conclusion

This project demonstrates the application of an end-to-end data analytics workflow to historical Formula 1 racing data.

The findings identified a statistically significant relationship between starting grid position and finishing position, substantial variations in constructor competitiveness across racing eras, and a long-term decline in race retirement rates.

The integration of spreadsheet-based data preparation, relational SQL querying and interactive Tableau visualization enabled the transformation of raw historical racing data into meaningful analytical insights.

The project also emphasizes the importance of data quality validation, contextual interpretation of statistical outliers, responsible data analysis and recognition of historical limitations.

## References

- Vopani. (2024). [Formula 1 World Championship (1950–2024)](https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020). Kaggle.
- [Ergast Motor Racing Database](http://ergast.com/mrd/). Historical Formula 1 racing data.
- Cisco Networking Academy. Data Analytics Essentials.

**Dataset License:** CC0 — Public Domain, as listed on Kaggle.




## Project Deliverables

| Deliverable | Access |
|---|---|
| Data Dictionary and Excel Analysis || Data Dictionary and Excel Analysis | [Excel Workbook](Formula%201%20data%20analytics%20portfolio.xlsx) |
| SQL Analysis Script | [SQL Script](F1_Analysis.sql) |
| SQL Outputs and Implementation Evidence | [SQL Submission Archive](F1_SQL_Submission.zip) |
| Dashboard Screenshot | [Dashboard Image](Formula_1_Dashboard.png) |
| Interactive Tableau Dashboard | [Tableau Public](https://public.tableau.com/views/Formula1HistoricalPerformanceAnalysis1950-2024/Formula1HistoricalPerformanceDashboard) |
