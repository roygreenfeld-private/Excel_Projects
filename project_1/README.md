# Project 1 – Excel Bike Buyers Dataset

Excel project based on a bike-buyers dataset (~1,000 customers).

## File

`Excel_Project1_Dataset.xlsx` contains these sheets:

| Sheet | Contents |
|---|---|
| `bike_buyers` | Raw data: ID, marital status, gender, income, children, education, occupation, home owner, cars, commute distance, region, age, purchased bike (1,026 rows) |
| `working_sheet` | Cleaned working copy with an added `Age Brackets` formula column (Adolescent < 31, Middle Age 31–54, Old > 54) |
| `piivot_tables` | Pivot table of average income by purchase decision (Yes/No) and gender |
| `dashboard` | Bike sales dashboard sheet |

## Known data issues (to fix in `working_sheet`)

- Typos in categorical values: `Marriedarried` → `Married`, `Feamale` → `Female`, `Martial Status` header → `Marital Status`.
- Gender values are coded as `F`/`M` in `bike_buyers` but spelled out in `working_sheet`; keep one convention.

## Goal

Clean the data, build pivot tables and a dashboard with 5 KPIs, and summarize which customer segments buy bikes.
