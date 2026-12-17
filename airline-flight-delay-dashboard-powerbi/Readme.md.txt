# Airline Flight Delay Dashboard – Power BI

Interactive 4-page Power BI dashboard for analyzing airline flight delays (2023–2024).

## Project Overview
This dashboard provides a complete analysis of flight performance, including:
- Overall delay & cancellation metrics
- Airline performance ranking
- Airport & route analysis
- Root cause of delays

## Pages
1. **Executive Overview** – High-level KPIs and trends
2. **Airline Performance** – Ranking, scorecards, and comparisons
3. **Airport & Route Analysis** – Origin/destination insights and busiest delayed routes
4. **Delay Causes & Insights** – Root cause breakdown and strategic recommendations

## Key Metrics
| Metric                    | Value      |
|---------------------------|------------|
| Total Flights             | 60,000     |
| Delayed Flights           | 15,499     |
| Delay Rate                | 26.5%      |
| On-Time %                 | 73.5%      |
| Cancellation Rate         | 2.55%      |
| Avg Arrival Delay         | 13.8 min   |
| Best Airline (On-Time)    | Delta (79.6%) |
| Worst Airline (On-Time)   | JetBlue (65.2%) |

## Data Sources
- `Flights.csv`
- `Airlines.csv`
- `Airports.csv`

## Features
- Custom Calendar table
- Delay Causes disconnected table
- Calculated columns (`Flight Status`, `Delay Bucket`)
- Advanced DAX measures (OTP vs Industry, Rank, YoY, etc.)
- Conditional formatting based on delay severity
- Page navigation buttons
- Synced slicers across pages

## How to Use
1. Download the `.pbix` file
2. Open in **Power BI Desktop**
3. Refresh data if needed (source files should be in the same folder or update data source paths)


## Author
Abhishek Jagtap