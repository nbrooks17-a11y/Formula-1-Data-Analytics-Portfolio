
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
**Supporting File:** (Formula 1 Data Analytics Portfolio.xlsx)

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

---
