# Traffic Fatalities Condition Analysis System

A database systems and geospatial analysis project querying the **NHTSA Traffic Fatalities** public dataset on **Google BigQuery**, with 3NF relational schema design and QGIS geographic visualization.

## Background

The National Highway Traffic Safety Administration (NHTSA) publishes detailed crash records for every fatal traffic accident in the US. This project builds a normalized relational database schema, writes analytical SQL queries against BigQuery's public dataset, and produces geographic visualizations to reveal patterns in California traffic fatalities.

## System Architecture

```
NHTSA Public BigQuery Dataset
bigquery-public-data.nhtsa_traffic_fatalities.accident_2016
              │
              ▼
┌─────────────────────────────────────────────┐
│          3NF Schema Design                  │
│                                             │
│  Crash ──► County, City                     │
│  Crash ──► Location (lat/lng, highway)      │
│  Crash ──► Crash_Details (weather, light)   │
│  Crash ──► Notification (time)              │
│  Crash ──► Arrival (EMS response time)      │
│  Crash ──► Vehicles                         │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
        Analytical SQL Queries
        (BigQuery Standard SQL)
                   │
          ┌────────┴────────┐
          ▼                 ▼
   Statistical          QGIS GIS
   Insights             Mapping
```

## 3NF Schema

The raw NHTSA data is denormalized. The redesign achieves **Third Normal Form (3NF)**:

```sql
CREATE TABLE Crash (
  consecutive_number VARCHAR(255) PRIMARY KEY,
  state_name VARCHAR(255),
  day_of_crash INT, month_of_crash INT, year_of_crash INT,
  number_of_fatalities INT,
  number_of_drunk_drivers INT
);

CREATE TABLE Location (
  crash_id INT PRIMARY KEY,
  latitude DECIMAL(10,8), longitude DECIMAL(11,8),
  national_highway_system VARCHAR(255),
  FOREIGN KEY (crash_id) REFERENCES Crash(consecutive_number)
);

CREATE TABLE Crash_Details (
  crash_id INT PRIMARY KEY,
  light_condition VARCHAR(255),
  atmospheric_conditions_1 VARCHAR(255),
  type_of_intersection VARCHAR(255),
  FOREIGN KEY (crash_id) REFERENCES Crash(consecutive_number)
);
-- + County, City, Notification, Arrival, Vehicles tables
```

## Key SQL Queries

### Danger Signal Classification by Day/County
```sql
SELECT
  month_of_crash_name, day_of_crash, county_name,
  100 * (COUNT(*) * 1.0 / TC_month) AS percent_of_monthly,
  CASE
    WHEN 100 * (COUNT(*) * 1.0 / TC_month) >= 1    THEN 'HIGH DANGER'
    WHEN 100 * (COUNT(*) * 1.0 / TC_month) > 0.5   THEN 'MEDIUM DANGER'
    ELSE 'LOW DANGER'
  END AS danger_signal
FROM `bigquery-public-data.nhtsa_traffic_fatalities.accident_2016`
JOIN (
  SELECT month_of_crash_name, COUNT(*) AS TC_month
  FROM ... WHERE state_name = "California"
  GROUP BY month_of_crash_name
) AS month_t USING (month_of_crash_name)
WHERE state_name = "California"
GROUP BY month_of_crash_name, day_of_crash, county_name, TC_month
ORDER BY CASE month_of_crash_name WHEN 'January' THEN 1 ... END
```

### Average EMS Arrival Time by Condition
```sql
-- Query2_avg_arrival_time.txt
-- Calculates mean EMS response time segmented by crash severity and conditions
```

### Weather Conditions vs. Fatality Ranking
```sql
-- Rank_Weather Conditions vs Fatalities.txt
-- Ranks atmospheric conditions by total fatality count
```

## GIS Visualization

![California Assembly District GIS Animation](gis_visualization.gif)

*Animated choropleth over California State Assembly Districts (2021 boundaries) — each frame reveals the spatial distribution of traffic fatality density shifting across districts. High-fatality clusters concentrate in the greater Los Angeles basin and Central Valley corridors, while coastal and northern districts show lower but persistent risk.*

![California Traffic Crash Map](2.12.png)

*Static snapshot: fatality counts mapped by Assembly District, color-coded by danger tier (HIGH / MEDIUM / LOW) derived from the BigQuery danger signal query.*

## Key Findings

- Danger signals concentrate in specific county/day combinations — actionable for resource allocation
- Weather conditions (rain, fog, clear) show statistically distinct fatality distributions
- EMS response time varies significantly by jurisdiction and rural vs. urban classification
- Summer weekends show elevated HIGH DANGER scores in coastal counties

## Tech Stack

| Component | Technology |
|---|---|
| Query Engine | Google BigQuery (Standard SQL) |
| Dataset | `bigquery-public-data.nhtsa_traffic_fatalities` |
| DB Design | 3NF normalization |
| GIS | QGIS + KML district boundaries |
| Data Export | CSV (aggregated results) |

## How to Run

```sql
-- Run in Google BigQuery console
-- Dataset: bigquery-public-data.nhtsa_traffic_fatalities.accident_2016

-- 1. Run table creation (local DB)
-- See: GitHubCode/3NFTableCreation.txt

-- 2. Analytical queries
-- See: GitHubCode/Q_180B.txt
-- See: GitHubCode/Query2_avg_arrival_time.txt
-- See: GitHubCode/Rank_ Weather Conditions vs Fatalities.txt
```

## Repository Structure

```
Traffic_Fatalities_System_SQL/
├── README.md
├── CHANGELOG.md
├── final_project_report.pdf           ← Full analysis report
├── traffic_fatalities_presentation.pptx
├── gis_visualization.gif              ← Animated district-level choropleth (from presentation)
├── 2.12.png                           ← Static QGIS map snapshot
├── QGIS.qgz                           ← QGIS project
├── State_Assembly_Districts_(2021).kml ← GIS boundary data
├── all.csv                            ← Aggregated crash data
├── 1.csv – 7.csv                      ← Query output samples
└── GitHubCode/
    ├── 3NFTableCreation.txt           ← Full 3NF DDL
    ├── Q_180B.txt                     ← Danger signal query
    ├── Query2_avg_arrival_time.txt    ← EMS response analysis
    └── Rank_ Weather Conditions vs Fatalities.txt
```

---

*Academic Project · Google BigQuery · SQL · QGIS · Database Design · Geospatial Analysis*
