# Data Architecture – Financial Performance & Controlling Dashboard

## 1. Overview

This document describes the planned data architecture for the Financial Performance & Controlling Dashboard of Nordlicht Components GmbH.

The solution follows a dimensional modeling approach based on a Star Schema.

All datasets are synthetic and intended exclusively for portfolio demonstration purposes.

## 2. Architecture Layers

The solution consists of four logical layers.

| Layer | Component | Responsibility |
|---|---|---|
| 01 | Data Sources | Synthetic financial source data |
| 02 | ETL | Data extraction, transformation and validation |
| 03 | Semantic Model | Dimensional data model and DAX |
| 04 | Reporting | Interactive Power BI dashboards |

### Data Flow

1. Financial data is generated in CSV and Excel format.
2. Power Query extracts and transforms the source data.
3. Cleaned data is loaded into the Power BI semantic model.
4. Dimension and fact tables are connected through relationships.
5. DAX measures calculate financial KPIs.
6. Power BI visualizes financial performance.

## 3. Data Sources

The initial solution uses the following synthetic datasets:

| Source | Description |
|---|---|
| Actuals.csv | Actual financial transactions |
| Budget.xlsx | Approved budget values |
| Forecast.xlsx | Forecast financial values |
| CostCenters.csv | Cost center master data |
| BusinessUnits.csv | Business division master data |
| Accounts.csv | Chart of accounts |
| Calendar | Generated reporting calendar |

## 4. Fact Tables

### 4.1 FactActuals

Contains actual financial values.

| Column | Data Type | Description |
|---|---|---|
| ActualID | Integer | Unique row identifier |
| PeriodStartDate | Date | Reporting month |
| CostCenterKey | Integer | Cost center reference |
| BusinessUnitKey | Integer | Business unit reference |
| AccountKey | Integer | Account reference |
| ActualAmount | Decimal | Actual financial amount |

### 4.2 FactBudget

Contains approved budget values.

| Column | Data Type | Description |
|---|---|---|
| BudgetID | Integer | Unique row identifier |
| PeriodStartDate | Date | Reporting month |
| CostCenterKey | Integer | Cost center reference |
| BusinessUnitKey | Integer | Business unit reference |
| AccountKey | Integer | Account reference |
| BudgetAmount | Decimal | Budget amount |

### 4.3 FactForecast

Contains forecast financial values.

| Column | Data Type | Description |
|---|---|---|
| ForecastID | Integer | Unique row identifier |
| PeriodStartDate | Date | Reporting month |
| CostCenterKey | Integer | Cost center reference |
| BusinessUnitKey | Integer | Business unit reference |
| AccountKey | Integer | Account reference |
| ForecastAmount | Decimal | Forecast amount |

## 5. Dimension Tables

### 5.1 DimDate

Contains calendar and reporting attributes.

- Date
- Year
- Quarter
- Month
- MonthName
- MonthNumber
- YearMonth

### 5.2 DimCostCenter

Contains cost center master data.

- CostCenterKey
- CostCenterCode
- CostCenterName
- CostCenterCategory

### 5.3 DimBusinessUnit

Contains business division information.

- BusinessUnitKey
- BusinessUnitCode
- BusinessUnitName

### 5.4 DimAccount

Contains financial account information.

- AccountKey
- AccountNumber
- AccountName
- AccountCategory
- PnLCategory
- ReportingSign

## 6. Data Granularity

The grain of each financial fact table is:

**One record per reporting month, cost center, business unit and account.**

The three fact tables use the same analytical dimensions.

This ensures consistent comparison of actual, budget and forecast values.

## 7. Relationships

The model uses one-to-many relationships between dimensions and fact tables.

| Dimension | Fact Table | Relationship |
|---|---|---|
| DimDate | FactActuals | 1:n |
| DimDate | FactBudget | 1:n |
| DimDate | FactForecast | 1:n |
| DimCostCenter | All fact tables | 1:n |
| DimBusinessUnit | All fact tables | 1:n |
| DimAccount | All fact tables | 1:n |

### Modeling Rules

- Primary keys must be unique in dimension tables.
- Foreign keys must reference valid dimension records.
- Relationships use single-direction filtering.
- No direct fact-to-fact relationships.
- Dimension tables must contain consistent business definitions.
- The reporting calendar is marked as a date table in Power BI.

## 8. Data Modeling Principles

The following principles guide the implementation:

1. Dimensional modeling using Star Schema principles.
2. Consistent financial data granularity.
3. Reusable dimensions across multiple fact tables.
4. Separation of transactional and master data.
5. Explicit KPI definitions.
6. Referential integrity and data quality validation.
7. Separation of data transformation and analytical calculations.

## 9. Technical Implementation

| Component | Technology |
|---|---|
| Data Sources | CSV / Excel |
| Data Transformation | Power Query / M |
| Data Modeling | Power BI |
| Analytical Calculations | DAX |
| Visualization | Power BI Desktop |
| Documentation | Markdown / GitHub |

## 10. Future Extensions

Potential future extensions include:

- SQL-based data storage.
- Incremental refresh.
- Power BI Service deployment.
- Automated data refresh.
- Additional financial scenarios.
- Forecast version management.

---

**Document:** Data Architecture

**Version:** 1.0

**Status:** Architecture Design

**Project:** Financial Performance & Controlling Dashboard
