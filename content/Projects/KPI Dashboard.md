tags: #powerbi #powerquery #excel  #kpi
# Problem
Raw e-commerce transaction data was spread across separate order and timestamp files without a unified, automated way to track monthly operational performance. Turning raw exports into clear indicators—such as daily order trends, peak hours, courier breakdown, and SLA KPI achievement (`TRUE` vs. `FALSE`)—required manual data preparation and consistent reporting logic.
# What I did

- **Data Extraction & Consolidation:** Exported raw transaction tables (`sales` and `timestamp`) to a local project directory and set up automated data loading so refreshes run smoothly without modifying raw source files.
- **Data Cleaning & Transformation (Power Query):** Standardized key columns (`order_item_id` and `order_id`) to `Text` across queries to prevent merge issues from number truncation, applied `Trim` and `Clean` to remove hidden characters and extra spaces, and created custom duration and status columns to evaluate Service Level Agreement (SLA) targets.
- **Data Modeling & Relationships:** Built a data model connecting `sales` and `timestamp` on `order_item_id` and hid redundant key columns to keep the field list clean.
- **Dashboard Design & Visualization (Power BI):** Created an interactive monthly KPI & operational dashboard featuring a daily order trend line chart, a 100% stacked bar chart for daily SLA achievement (`TRUE` vs. `FALSE`), a 24-hour (`order_hour`, `0–23`) peak-hour analysis, and a multi-row card for courier and logistics performance.

![[public/files/power_query_gui.png]]
# Tools

Power BI Desktop · Excel
# Result
Converted raw `sales` and `timestamp` exports into an interactive monthly KPI & operational dashboard for data-driven tracking of order volume, peak operational hours, logistics couriers, and SLA target achievement.

![[public/files/example_kpi_report.pdf]]
