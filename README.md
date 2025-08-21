# FAA Flight Delay & Cancellation Dashboard (Power BI)

The goal was to analyze over **2 million US flight records from 2015** to explore patterns in **flight delays and cancellations**. I played the role of a data analyst working for the FAA.

## Objective

Understand when, where, and why flights are being delayed or cancelled across major US airports, and build an interactive dashboard that helps surface those insights quickly.

## Tools Used

- **Power BI Desktop**
- Power Query Editor
- DAX (for calculated measures)
- CSV Files (Flight Data, Airlines, Airports, Cancellation Codes)


##  Dataset Overview

The dataset includes:
- **Flights**: Records of over 2 million flights (year, month, airline, origin airport, delay time, cancel flag, etc.)
- **Airlines**: Code and full airline name
- **Airports**: Airport code, city, state, lat/lon
- **Cancellation Codes**: Reason for flight cancellation

---

## Steps I Followed

### 1. **Data Loading and Cleaning**
- Loaded all 4 CSV files into Power BI.
- Removed unnecessary columns to simplify the model.
- Created a new column called `Status` using a conditional rule:
  - `Cancelled` if cancellation flag = 1
  - `Delayed` if departure delay > 0
  - `On Time` otherwise

### 2. **Data Modeling**
- Built a **star schema**:
  - Central Fact Table: `Flights`
  - Lookup Tables: `Airlines`, `Airports`, `Cancellation Codes`
- Linked tables using primary/foreign keys.

### 3. **DAX Measures Created**
- `Total Flights`
- `Delayed Flights`, `Cancelled Flights`, `On Time Flights`
- `% Delayed`, `% Cancelled`, `% On Time`

### 4. **Dashboard Design**
Built an interactive dashboard showing:
- KPI cards (Total, Delayed, Cancelled flights)
- Trends over time (line charts)
- Delay rate by airline (bar chart)
- Cancellation breakdown by type and weekday (donut + column chart)
- Flight volume by airport (bar chart)
- Flight status composition (stacked bar)

---

## Key Insights

- **Weather** was the top reason for cancellations.
- **JetBlue** had the highest delay rate.
- **Dallas-Fort Worth** had one of the highest total flight counts.
- **Cancellations peaked on Sundays and Mondays.**


## Lessons Learned

- Creating a clean data model makes analysis 10x easier.
- Even basic DAX can add a lot of value to your dashboard.
- Good visuals aren't just about design—they help uncover insights faster.

---

## Next Steps

- Add slicers to explore by airline, month, or origin city
- Try publishing the report to the Power BI Service
- Use bookmarks for dashboard navigation
