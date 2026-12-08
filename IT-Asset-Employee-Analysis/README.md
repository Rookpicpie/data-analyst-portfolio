# IT Asset & Employee Management Analysis

## Business Objective
Analyze employee records, IT asset allocation, and IT support tickets to identify data-quality issues, understand asset utilization, and evaluate support demand.

## Dataset Overview
| File | Records | Description |
|---|---:|---|
| employees.csv | 100 | Employee details and department information |
| assets.csv | 120 | IT inventory, assignment, status, and purchase cost |
| tickets.csv | 200 | IT support requests, priority, status, and resolution time |

## Tools
- Microsoft Excel: data profiling, cleaning, PivotTables, charts
- SQL: joins, aggregations, data-quality checks, business questions
- Python: Pandas-based cleaning and exploratory data analysis
- Power BI: interactive reporting dashboard

## Data Quality Challenges Intentionally Included
- Duplicate asset IDs
- Missing employee department values
- Invalid employee IDs in asset and ticket records
- Blank asset statuses and ticket priority
- Inconsistent ticket category labels
- Missing employee ID in a ticket record

## Important
These are synthetic practice datasets created for portfolio and learning purposes. They do not contain real employee or company data. Keep the original files in `Dataset/` unchanged and perform cleaning on working copies.

## Planned Analysis
1. Employee headcount by department and location
2. Asset inventory by type, status, and department
3. Unassigned assets and invalid employee references
4. Ticket volume by category, priority, and status
5. Average resolution time for closed tickets
6. Recommendations for IT operations management

## Repository Structure
- `Dataset/`: original raw CSV files
- `Excel/`: Excel analysis and cleaned workbooks
- `SQL/`: SQL scripts
- `Python/`: notebooks and Python analysis
- `PowerBI/`: dashboard files and screenshots
- `Documentation/`: data dictionary and project notes
