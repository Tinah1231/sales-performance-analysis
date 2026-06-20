# sales-performance-analysis
Excel-based sales data analysis project using pivot tables and dashboards.
# Sales Performance Analysis (Excel Project)

## Project Overview
This project demonstrates beginner‑friendly data analysis using **Microsoft Excel**.  
I cleaned a raw dataset, created pivot tables, and built an interactive dashboard with slicers to explore sales performance.

## Dataset Details
The dataset contains customer and sales attributes such as:
- Marital Status, Gender, Income, Children
- Education, Occupation, Home Ownership
- Cars, Commute Distance, Region, Age
- Purchased Bike (Yes/No)

## Data Cleaning Steps
1. **Formatted as Table** → ensured headers and structured layout.  
2. **Replaced categorical codes** →  
   - `M` → Married, `S` → Single  
   - `F` → Female, `M` → Male  
3. **Adjusted column data types** → e.g., Income set to *Accounting*.  
4. **Created Age Groups** → using formula:
   =IF([@Age]<31,"Adolescent",IF([@Age]<=54,"Middle Age","Old Age"))  
This grouped customers into clear age categories.

## Pivot Tables & Dashboard
- Built pivot tables to summarize bike purchases by **Income, Age Group, Region, and Occupation**.  
- Designed a dashboard with charts and **three slicers** (Marital Status, Gender, Region) for interactive filtering.  

## How to Use
1. Download the Excel file.  
2. Explore the **Raw Data**, **Cleaned Data**, and **Dashboard** sheets.  
3. Use slicers on the dashboard to filter and analyze trends.

## Insights (Examples)
- Higher income groups show stronger bike purchase rates.  
- Middle‑aged customers are more likely to purchase compared to adolescents.  
- Regional differences highlight Pacific vs Europe trends.

## Future Improvements
- Automate cleaning with Power Query or Python.  
- Expand dashboard with trend analysis.  
- Integrate into Power BI for advanced interactivity.
