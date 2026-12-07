# Data Professional Survey Breakdown (Power BI)

An interactive Power BI dashboard analyzing survey responses from 630 data professionals across salary, preferred programming languages, career transition difficulty, and job satisfaction.

![Dashboard Preview](dashboard_screenshot.png)

## Overview
I built this project to practice end-to-end data cleaning in Power Query and dashboard design in Power BI Desktop. The dataset covers 630 respondents (average age 29.87) from the US, India, UK, Canada, and other regions.

## Data Cleaning (Power Query)
* **Job Titles:** Grouped custom write-in responses into standard categories (Data Analyst, Data Scientist, Data Engineer, Data Architect, Database Developer, Student/Looking, and Other).
* **Salary Ranges:** Split text brackets (e.g., `$41k-$65k`) into minimum and maximum columns to calculate an average midpoint salary in thousands (`$K`).
* **Countries & Languages:** Consolidated low-frequency entries into an "Other" bucket to keep the treemap and bar charts readable.
* **Column Cleanup:** Removed unused browser, timestamp, and survey metadata columns.

## Key Takeaways
* **Compensation:** Data Scientists reported the highest average salary at $94K, followed by Data Engineers ($65K), Data Architects ($64K), and Data Analysts ($55K).
* **Tools:** Python was the most popular language across every role, well ahead of R, C/C++, JavaScript, and Java.
* **Breaking In:** 42.7% of respondents rated breaking into the data field as "Neither easy nor difficult," while 24.76% rated it "Difficult" and 21.27% rated it "Easy."
* **Job Satisfaction:** Satisfaction with work-life balance (5.86/10) scored noticeably higher than satisfaction with salary (4.27/10).

## Files in This Repository
* `Data_Professional_Survey_Dashboard.pbix` - Power BI report file
* `Survey_Data_Raw.xlsx` - Original survey dataset
* `dashboard_screenshot.png` - Dashboard preview image

## How to Use
Download the `.pbix` file and open it in Power BI Desktop. Clicking on any bar, country tile, or donut slice filters the rest of the visuals dynamically.

*Dataset inspired by Alex The Analyst's Power BI Bootcamp.*
