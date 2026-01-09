# README.md

## Data Jobs Dashboard – Power BI

## Introduction
This Power BI report provides an interactive analysis of the data jobs market. It is designed to help users explore roles, skills, locations, experience levels, and compensation trends through clear visuals and filters.

**File:** `Data Jobs Dashboard.pbix`

![Dashboard Page 1](/images/p-img1.png)

## Purpose & Audience
- **Purpose:** Enable quick insights into data-related job trends and comparisons.
- **Audience:** Students, job seekers, analysts, recruiters, and hiring managers.

## Data Sources
- Primary dataset(s): Job postings / survey-based job market data  
- Refresh method: Manual refresh in Power BI Desktop  
- Data period covered: Based on the source dataset used in the report

## Data Model
- Fact table: Job postings / job records  
- Dimension tables: Role, Location, Experience Level, Skills (if applicable)  
- Relationships: One-to-many relationships from dimension tables to the fact table  
- Keys: Job ID and related lookup keys

## Calculations
The report includes built-in calculations to support analysis such as:
- **Total Jobs** – Number of job postings
- **Average Salary** – Average compensation by role, location, or experience
- **Salary Distribution** – Comparison across roles, locations, and seniority levels

These calculations are used to power visuals and interactive comparisons.

## Report Pages
### Page 1
![Dashboard Page 1](/images/p-img1.png)
### Page 2
![Dashboard Page 2](/images/p-img2.png)
### 1. Overview
- High-level KPIs (total jobs, average salary)
- Job distribution by role and location
- Overall trends

### 2. Roles & Skills
- Breakdown of common data roles (e.g., Data Analyst, Data Scientist, Data Engineer)
- In-demand skills by role
- Role comparison

### 3. Location Analysis
- Job distribution by country/region
- Salary comparison across locations

### 4. Experience & Seniority
- Entry, mid, and senior-level role distribution
- Salary comparison by experience level

## Filters & Interactions
- Slicers for role, location, experience level, and other attributes
- Cross-filtering enabled between visuals
- Tooltips provide additional context on hover

## How to Use the Dashboard
1. Open `Data Jobs Dashboard.pbix` in Power BI Desktop
2. Use slicers to filter the data
3. Hover over visuals to view detailed tooltips
4. Interact with charts to explore insights

## Refresh Instructions
1. Open the report in Power BI Desktop
2. Select **Home → Refresh**
3. Ensure data source connections are available

## Known Limitations
- Data accuracy depends on the original data source
- Salary values may be estimated or normalized
- Some roles or regions may be underrepresented


## Author
**Ozodbek Ozodov**

## Notes
This project can be used for learning, portfolio presentation, or general job market analysis.
