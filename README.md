# 📊 Facebook Ad Performance Dashboard (Power BI)
# 📘 Project Overview

This Facebook Ad Performance Dashboard provides a comprehensive view of campaign effectiveness across multiple demographics, ad types, and geographic regions. Designed in Microsoft Power BI, it empowers marketing analysts and decision-makers to monitor key KPIs such as Impressions, Engagements, CTR, and Engagement Rate, enabling data-driven optimization of advertising strategies.

# 🧠 Objective

To analyze Facebook ad performance metrics and identify patterns across:

Gender

Age Group

Ad Type (Carousel, Image, Stories, Video)

Countries

Platforms (e.g., Instagram, Facebook)

This dashboard helps stakeholders quickly understand which audiences, creatives, and geographies drive the most engagement and return on investment (ROI).

# ⚙️ Tools & Technologies
Tool	Purpose
Microsoft Power BI	Dashboard design, data modeling, visualization
DAX (Data Analysis Expressions)	KPI & measure creation
Excel / CSV Data Source	Data preparation & transformation
Map Visual & Donut Charts	Regional & demographic representation
# 📈 Key Metrics & KPIs
Metric	Description
Total Impressions	Number of times ads were displayed
Total Engagements	Likes, comments, shares, clicks combined
Engagement Rate (%)	(Total Engagements / Total Impressions) × 100
CTR (Click-Through Rate)	Percentage of viewers who clicked on the ad
Total Budget	Campaign expenditure by ad type
# 📊 Dashboard Components

<img width="1270" height="660" alt="Screenshot 2025-10-06 211307" src="https://github.com/user-attachments/assets/d6da2828-7e21-40c0-8ad1-0efcc55800c0" />

🔹 KPI Cards

340K Total Impressions

18K Total Engagements

5.32% Engagement Rate

These top-level KPIs offer a snapshot of campaign performance.

🔹 Total Engagements by Gender

A donut chart shows the share of engagements among:

🧍‍♂️ Male – 55.82%

🧍‍♀️ Female – 33.57%

⚧ Other – 10.61%

🔹 Engagement Rate by Age Group

A bar chart compares engagement effectiveness across six demographic segments (16–65 years).
Insights help optimize targeting for the most responsive age groups.

🔹 Total Impressions by Country

A world map highlights geographic performance — identifying top-performing countries for ad delivery and reach.

🔹 Total Engagements by Week Number & Ad Type

Tracks temporal engagement trends for different ad formats:

Carousel

Image

Stories

Video

This view supports A/B testing and campaign iteration analysis.

🔹 CTR and Engagement Rate by Ad Type

A matrix visual compares:

CTR (%)

Engagement Rate (%)

Total Budget

with conditional icons (↑/↓) for quick performance interpretation.

# 🎯 Insights & Findings

✅ Carousel ads generated the highest engagement rate (5.43%), suggesting visual storytelling resonates well.
✅ Engagement is evenly distributed across age groups, with minor variance between younger (18–24) and older (55–65) demographics.
✅ Male users contributed to the majority of engagements (≈56%).
✅ Consistent CTR performance (3.5–3.7%) across ad types indicates balanced creative effectiveness.
✅ Certain regions (e.g., India, Australia) show strong impression density, implying effective audience targeting.

🧩 Filters & Interactivity

Ad Platform (e.g., Facebook, Instagram)

Country

Date Range

Campaign Name

These filters enable granular exploration of campaign segments.

# 💡 Business Impact

This dashboard allows marketing teams to:

Identify high-performing ad types and demographics

Allocate budget efficiently across regions and formats

Measure return on engagement and optimize future ad strategies

# 🚀 Future Enhancements

Integration of cost-per-click (CPC) and conversion metrics

Time-series forecasting for engagement trends

Inclusion of cross-platform comparisons (Facebook vs. Instagram vs. YouTube)

Advanced tooltips and drillthrough pages for deeper insights

# 📂 Dataset Overview
Column	Description
ad_platform	Platform name (Facebook, Instagram)
ad_type	Type of ad (Image, Carousel, Video, etc.)
country	Target country
age_group	Audience segment
gender	Demographic gender
impressions	Total views
engagements	Clicks, reactions, comments
budget	Total campaign spend
week_number	Week of campaign
# 🧮 DAX Measures Used
Total Impressions = SUM('Facebook_Ads'[impressions])
Total Engagements = SUM('Facebook_Ads'[engagements])
Engagement Rate (%) = DIVIDE([Total Engagements], [Total Impressions], 0) * 100
CTR (%) = AVERAGE('Facebook_Ads'[CTR])

# 🧑‍💼 Author

# ->Abu Humza Khan

🎓 Data Analyst | Power BI | SQL | Python | Excel

📧 [ abuhumzakhan87@gmail.com ]

🌐 Portfolio - [ https://abuhumzakhan.github.io/AHK-Portfolio.github.io/ ]

🔎 LinkedIn - [ https://www.linkedin.com/in/abu-humza-khan/ ]

🧰 GitHub links - [ https://github.com/AbuHumzaKhan ]
