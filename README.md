## South Australia Crime Analysis Dashboard (2022–2023)
A complete Excel-based data cleaning, analytics, and dashboarding project

This project presents an analysis of South Australian crime data for the 2022–2023 reporting period. It demonstrates practical skills in data cleaning, exploratory analysis, pivot-based reporting, KPI creation, and interactive dashboard design using Microsoft Excel.

The goal of this project is to transform raw crime data into meaningful insights and a professional analytical dashboard suitable for reporting, operational monitoring, and portfolio presentation.

## Project Summary

Crime data for South Australia (2022–2023) was cleaned, standardised, and analysed to identify:

- Monthly crime trends  
- Highest-crime sububs  
- Most common offence categories  
- Year to year changes  
- Suburb hotspots and offence breakdowns  

The final output is a **fully interactive Excel dashboard** with slicers, charts, KPI cards, and pivot-driven insights.

## Dataset

The dataset includes:

- **Reported Date**  
- **Suburb of Incident**  
- **Postcode**  
- **Offence Level 1, 2, and 3 Descriptions**  
- **Offence Count**

- ### Data Cleaning Performed
- Proper date conversion using **Text to Columns > DMY**
- Standardised suburb names (corrections such as “Viriginia” > “Virginia”)
- Removed extra whitespace and normalised text fields
- Postcode **0000** replaced with **“UNKNOWN”**
- Suburb blanks replaced with **“UNKNOWN”**
- Converted offence counts to numeric format
- Removed duplicates and prepared a structured Excel Table

## Data Source & Usage

This project uses publicly available crime data relating to South Australia for the 2022–2023 reporting period.

### Source
The dataset was originally obtained from a Kaggle repository:

**South Australia Crime Data 2022–2023**  
https://www.kaggle.com/code/geraltgurusinghe/south-australia-crime/input  
Dataset creator: *Chasith Hordagoda*  

This dataset is based on publicly released South Australian crime statistics, which are also available from official SA Government open data portals.

### Licensing & Attribution
- The dataset is used under the terms provided by the original Kaggle contributor.  
- All analysis in this repository is for **educational, analytical, and portfolio purposes only**.
- No personally identifiable information (PII) is included in the dataset or in this analysis.
- The dataset contains **suburb-level, aggregated offence counts only**, and adheres to privacy and reporting guidelines.

### Data Handling
For this project:
- Raw data was **cleaned, standardised, and transformed** for analysis.  
- Suburb name inconsistencies were corrected (e.g., “Viriginia” → “Virginia”).  
- Missing suburbs and postcode `0000` were labelled as **"UNKNOWN"**.  
- Dates were converted to proper Excel date formats using **DMY** structuring.
- Cleaned data is provided as part of this repository.

### Disclaimer
All insights, analyses, charts, and interpretations are created solely for learning and demonstration purposes.

# Dashboard Overview

The dashboard provides a clear, interactive view of crime behaviour across South Australia, designed for reporting and quick decision making.

## KPI Cards

| KPI | Description |
|-----|-------------|
| **Total Offences** | Total crime count across SA for 2022–2023 |
| **Highest Crime Suburb** | Suburb with the highest number of offences + total offences |
| **Most Common Offence Type (L1)** | Highest occurring category + count |
| **Highest Crime Month** | Month/year with the most offences + count |

These KPIs update automatically when slicers or filters change.

# Charts & Visualisations

### **1. Crime Trend Over Time (Line Chart)**
Shows crime progression month to month during 2022–23.  
Grouped by Year + Month.

### **2. Top 10 Suburbs by Crime (Column Chart)**
Highlights crime hotspots using a **Top 10 filter** on suburbs.  
Useful for location-based analysis.

### **3. Offence Level 1 Breakdown (Bar/Column Chart)**
Shows crime distribution across major category groups.

### **4. Offence Level 2 Breakdown (Bar Chart)**
Provides deeper insight into second level classifications.

### **5. Year-to-Year Comparison Chart**
Displays shifts in total crime across reporting years.

### **6. Interactive Slicers**
Dashboard includes filters for:

- Suburb  
- Offence Level 1  
- Offence Level 2  
- Reported Date (Year/Month)

All visuals and KPIs update dynamically.

# Technical Skills Demonstrated

### Data Cleaning
- Date restructuring  
- Text normalisation  
- Suburb correction  
- Missing data handling  
- Data type correction  

### Data Analysis
- PivotTables  
- Top N filtering  
- Month/Year grouping  
- KPI creation  
- Trend analysis
  
### Data Visualisation
- PivotCharts (bar, column)  
- KPI card layout  
- Dashboard formatting  
- Slicer design  
- Consistent colour themes

# Key Insights
- **Adelaide** Recorded the highest crime volume.
- **Offences Against Property** was the most common offency Category in Level 1.
- Crime peaked in **January 2023**.
- Top 10 suburbs contributed a significant share of total offences. Could we also dive deeper to find which regions in South Australia?
- Year to year crime partners showed a dramatic increase from 2022 to 2023 over the new year.
