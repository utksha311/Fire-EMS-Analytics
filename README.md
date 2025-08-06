Fire & EMS Response Time Analytics:

This repository contains a Python script for analyzing and reporting on fire and EMS response time data. The script cleans raw incident data, filters it by incident type, calculates key performance indicators (KPIs) like percentile response times, and generates statistical summaries and charts.

Features:  
   - Data Preprocessing: Handles missing values, converts string times to timedelta objects, and ensures correct data types.
   - First-Due Unit Identification: Accurately identifies the first-arriving unit for each incident.
   - Outlier Detection: Uses a dynamic outlier detection method based on percentile rank to ensure robust statistical analysis.
   - Statistical Analysis: Calculates percentile response times (e.g., 90th or 50th) and the percentage of incidents meeting defined benchmarks for various metrics (AH, ToT, TT, URT, TRT).
   - Visualization: Generates a bar chart to visualize the calculated percentile response times.

Prerequisites
To run this script, you need to have Python and the following libraries installed:
  - pandas
  - numpy
  - matplotlib
  - time

Terms:
  - AH: Alarm Handling (Dispatch Time - Receive Time)
  - ToT: Turnout Time (Enroute Time - Dispatch Time)
  - TT: Travel Time (Arrive Time - Enroute Time)
  - URT: Unit Response Time (Arrive Time - Dispatch Time)
  - TRT: Total Response Time (Arrive Time - Receive Time)





