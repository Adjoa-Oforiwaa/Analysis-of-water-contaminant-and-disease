# Analysis-of-water-contaminant-and-disease
1. Project Overview
An excel based  project that analyzes the relationship between global water quality and public health outcomes from 2000–2025 .The dataset explores how environmental and socio-economic indicators such as contaminant levels, access to clean water, temperature, and GDP influence the prevalence of waterborne diseases across multiple countries.
 
2. Data Description
 
Source: Compiled dataset on global water pollution and disease burden
 
Size: 24 columns × 3,000 rows
 
Time Span: 2000–2024.
 
Geographic Coverage: Multiple (10) across different continents
 
Key Variables:
 
Water quality indicators: Nitrate (mg/L), Lead (µg/L), Bacteria count (cfu/ml)
 
Socio-economic factors: GDP, Population, Access to Clean Water, Sanitation (%), Healthcare Access (%)
 
Environmental factors: Temperature, Water Source, Water Treatment Method
 
Health outcomes: Diarrhea, Cholera, Typhoid, Infant Mortality Rate
 
3. Data Cleaning and Preparation
 
Data cleaning was performed using Power Query in Excel:
 
Removed duplicates and blanks.
 
Corrected inconsistent column headers.
 
Standardized country and water source names.
 
Converted numeric columns to appropriate data types.
 
Created a Normalization column to scale indicators for comparative analysis.
 
Checked for outliers and handled irregular temperature data.
 
Validated year and country fields for continuity.
 
4. Data Transformation and Analysis
 
Computed average socio-economic index (SEI) by combining access to clean water, sanitation, and healthcare coverage.
 
Created aggregated metrics (mean and sum) to measure pollutant concentration, disease incidence, and environmental variables.
 
Developed Pivot Tables to summarize:
 
Trends in nitrate and lead levels over time.
 
Average bacterial count by country and year.
 
Distribution of disease cases across regions.
 
SEI correlation with diarrheal disease prevalence.
 
Introduced slicers for interactive filtering by:
 
Country
 
Water Source (Lake, River, Pond, etc.)
 
Water Treatment Method (e.g., Boiling, Filtration)
 
5. Dashboard Development
 
A comprehensive dashboard was designed to visualize key insights:
 
Title: Global Water Quality and Health Impact Dashboard
 
Highlights:
 
Average GDP, population, and temperature indicators.
 
Bar chart showing nitrate and lead level trends (2000–2025).
 
Line chart of average bacterial count (cfu/ml).
 
Donut chart for disease case distribution.
 
Combo chart comparing SEI and diarrheal cases.
 
The dashboard fits within one Excel view (no scrolling) for a clean, professional layout.
 
6. Key Insights
 
Persistent nitrate pollution likely from agricultural runoff.
 
Bacterial contamination remains a major issue despite improved socio-economic conditions.
 
Diarrhea accounts for the highest share of waterborne diseases (≈67%).
 
Countries with higher SEI generally experience fewer diarrheal cases.
 
Economic growth and better sanitation infrastructure correlate with reduced health burden.
 
7. Files in This Workbook
Sheet Name	Description
Cleaned Data	Contains the prepared dataset after Power Query processing
Statistical Analysis	Includes formulas for averages, normalization, and calculated SEI
Pivot Tables	Houses all analytical pivot tables used for visualization
Dashboard	Main visualization interface with interactive slicers
Read Me Page	Summary of project workflow, methodology, and insights
8. Tools Used
 
Microsoft Excel (Desktop)
 
Power Query for data cleaning
 
Pivot Tables for aggregation
 
Charts and Slicers for visualization
 
Basic Statistical Analysis (Mean, Normalization, Percentage distributions)
 
9. Conclusion
 
This project demonstrates how integrating water quality, socio-economic, and disease data can uncover meaningful relationships between environmental health and human well-being. The findings emphasize the need for continuous investment in clean water access, sanitation, and pollution control to reduce global disease burdens.
 
Would you like me to turn this into a formatted Word document (with headers, icons, and bullet points) that you can attach to your Excel file or print as a report summary?
 
You said:
add the dashboard picture interpretation
ChatGPT said:
 
Perfect — here’s your complete README page now including a detailed dashboard interpretation section.
You can paste this directly into your Excel “Read Me Page” sheet or export it as a Word summary later.
 
README – Global Water Quality and Health Impact Analysis
1. Project Overview
 
This project analyzes the relationship between global water quality and public health outcomes from 2000–2025.
It explores how environmental and socio-economic factors—such as nitrate and lead levels, bacterial contamination, GDP, access to clean water, and sanitation—influence the prevalence of waterborne diseases across different countries.
 
2. Data Description
 
Dataset Size: 24 columns × 3,000 rows
 
Time Frame: 2000–2025
 
Coverage: Multiple countries and water sources
 
Main Variables:
 
Water Quality Indicators: Nitrate (mg/L), Lead (µg/L), Bacteria Count (cfu/ml)
 
Socio-Economic Factors: GDP, Population, Access to Clean Water, Sanitation (%), Healthcare Access (%)
 
Environmental Factors: Temperature, Water Source, Water Treatment Method
 
Health Outcomes: Diarrhea, Cholera, Typhoid, Infant Mortality Rate
 
3. Data Cleaning and Preparation (Power Query)
 
Data was cleaned and standardized using Power Query:
 
Removed duplicates and blank values.
 
Renamed inconsistent column headers.
 
Standardized country and water source names.
 
Converted text-based numeric fields to proper number types.
 
Handled irregular temperature data.
 
Added a Normalization column to standardize socio-economic variables.
 
Verified that all year and country records align across datasets.
 
4. Data Transformation and Analysis
 
Created an Average Socio-Economic Index (SEI) combining access to water, sanitation, and healthcare.
 
Aggregated data to compute averages and totals across years and countries.
 
Used Pivot Tables to summarize:
 
Trends in nitrate and lead levels
 
Bacteria count over time
 
Distribution of disease cases
 
SEI correlation with diarrheal diseases
 
Added Slicers for:
 
Country
 
Water Source (Lake, River, Pond, etc.)
 
Water Treatment Method (e.g., Boiling)
 
5. Dashboard Development
 
A well-structured Excel Dashboard was designed to present findings at a glance.
The layout was adjusted to fit one screen (no scrolling), ensuring clarity and usability.
 
Dashboard Title: Global Water Quality and Health Impact Dashboard
 
Dashboard Components:
 
Top Summary Cards:
 
Average GDP: $50,036.20
 
Average Population: 505 km²
 
Average Temperature: 20.13°C
 
Charts:
 
Bar Chart: Measure of Nitrate and Lead Levels (2000–2025)
 
Line Chart: Average Bacteria Count (cfu/ml)
 
Donut Chart: Distribution of Disease Cases
 
Combo Chart: Socio-Economic Index (SEI) and Diarrheal Cases
 
Interactive Filters (Slicers):
 
Country
 
Water Source
 
Water Treatment Method
 
6. Dashboard Interpretation
 
The dashboard integrates environmental, socio-economic, and health indicators to reveal the interaction between water quality and disease outcomes.
 
Key Findings:
 
Nitrate and Lead Levels:
 
Both pollutants fluctuate moderately across years.
 
Nitrate levels are consistently higher, likely from agricultural runoff.
 
Lead levels remain lower but still pose a risk from industrial or pipe corrosion sources.
 
Average Bacteria Count (cfu/ml):
 
Ranges between 2000–3000 over time.
 
Minimal decline shows persistent microbial contamination, even in high GDP countries.
 
Indicates possible failures in water treatment or sanitation infrastructure.
 
Distribution of Disease Cases:
 
Diarrhea (67%) dominates, followed by Typhoid (14%), Cholera (13%), and Infant Mortality (6%).
 
This aligns with bacterial contamination patterns and emphasizes poor sanitation in many regions.
 
SEI and Diarrheal Cases:
 
Shows a weak inverse correlation — higher SEI tends to lower diarrheal incidence.
 
However, some spikes in disease despite good SEI suggest environmental or seasonal contamination events.
 
Socio-Economic Indicators (Left Panel):
 
Countries with higher GDP and temperature may experience distinct contamination patterns.
 
Warmer regions show greater bacterial persistence.
 
Overall Insight:
While socio-economic development (SEI, GDP) improves health resilience, environmental contamination—particularly nitrates and bacteria—remains a key determinant of waterborne disease prevalence. Sustained pollution control and reliable water treatment are essential to reducing global disease burdens.
 
7. Files and Structure
Sheet Name	Description
Cleaned Data	Final dataset after Power Query transformation
Statistical Analysis	Computed averages, normalization, and SEI metrics
Pivot Tables	Analytical summaries for each indicator
Dashboard	Visual summary with slicers and charts
Read Me Page	Documentation of methods, dashboard, and insights
8. Tools Used
 
Microsoft Excel (Desktop Version)
 
Power Query for cleaning
 
Pivot Tables for aggregation
 
Slicers for interactivity
 
Charts for visualization
 
9. Conclusion
 
This project demonstrates how integrated data analytics can reveal links between environmental quality and health outcomes. The insights highlight that:
 
Cleaner water and improved socio-economic conditions reduce disease burden.
 
Continuous monitoring and pollution control are essential for sustainable health outcomes.
 
Data-driven approaches in Excel can effectively communicate global water-health relationships.

<img width="4103" height="10122" alt="image" src="https://github.com/user-attachments/assets/694f3b80-a4dc-48b6-a225-25942b68f718" />
