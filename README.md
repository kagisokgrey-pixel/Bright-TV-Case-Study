
# Bright TV | Viewership & Audience Analytics

**End-to-End Data Analytics & Business Intelligence Case Study**  
**Author:** Kagiso Matenchi  
**Analysis Period:** January – March 2016

---

## 1. Project Overview

Bright TV, a subscription-based television provider, sought to grow its subscriber base and improve customer engagement. The objective of this project was to provide the Customer Value Management (CVM) team with actionable, data-driven insights into audience behaviour, content performance, consumption patterns and opportunities for customer acquisition and retention.

The analysis involved two datasets:

- **User Profiles:** Customer demographics, including age, gender, race and geographic location.
- **Viewership Transactions:** 10,000 viewing sessions across 18 television channel categories between January and March 2016.

This project demonstrates an end-to-end analytics workflow, from business problem formulation and data preparation to dashboard development, analytical validation and strategic business recommendations.

---

## 2. Business Objectives

The project aimed to answer the following business questions:

- Who are Bright TV's viewers?
- Which television channels drive the highest consumption and engagement?
- When are viewers most active?
- Which demographic and geographical segments generate the most viewing activity?
- What content could Bright TV introduce to improve consumption during low-performing periods?
- What strategies could improve customer acquisition, retention and audience engagement?

---

## 3. Key Performance Indicators (KPIs)

| Metric | Result |
|---|---:|
| Total Viewing Sessions | 10,000 |
| Unique Active Viewers | 4,386 |
| Total Viewing Minutes | 91,380.05 |
| Average Session Duration | 9.14 minutes |
| Channel Categories | 18 |
| January–March Session Growth | 119% |
| January–March Viewing Minutes Growth | 188% |

These metrics represent the original dashboard dataset. Unique active viewers should not be interpreted as confirmed paying subscribers.

---

## 4. Project Methodology

### Phase 1 — Project Planning

- Developed an analytical framework using Miro.
- Defined business objectives, performance indicators and analytical questions.
- Created a four-week project timeline and Gantt chart using Canva.
- Established project milestones and deliverables.

### Phase 2 — Data Cleaning and Transformation

Used Databricks SQL to prepare and transform the raw datasets.

Key activities included:

- Data profiling and quality assessment.
- Handling missing and inconsistent demographic information.
- Standardising television channel names.
- Investigating duplicate records and identifiers.
- Joining user profiles and viewership transactions using UserID.
- Converting session duration into decimal minutes.
- Validating UTC timestamps and recalculating viewing patterns in South African Standard Time (SAST).

### Phase 3 — Feature Engineering

Created additional analytical variables, including:

- Month of viewing
- Day of week
- Weekday and weekend classification
- Hour of day
- Time of day
- Viewing duration in minutes
- Age-group classification
- Screen-time classification

### Phase 4 — Exploratory Data Analysis

Conducted exploratory analysis using Databricks SQL and Microsoft Excel to identify:

- Monthly consumption trends
- Channel performance
- Audience demographics
- Geographical consumption patterns
- Peak viewing periods
- Session-level engagement patterns
- Data quality issues

### Phase 5 — Dashboard Development

Developed interactive dashboards across multiple business intelligence platforms to communicate findings and support stakeholder decision-making.

### Phase 6 — Insights and Recommendations

Translated analytical findings into actionable business recommendations, supported by measurable performance indicators and a proposed implementation roadmap.

---

## 5. Dashboard Development

The project incorporates five dashboard platforms, demonstrating versatility across modern business intelligence and visualisation tools.

| Platform | Application |
|---|---|
| Microsoft Excel | Pivot tables, pivot charts and interactive slicers |
| Power BI | Interactive business intelligence reporting |
| Google Looker Studio | Cloud-based dashboard development |
| Databricks | SQL-driven analytics and dashboards |
| Lovable AI | Interactive web-based analytics dashboard |

The analytical dashboards focus on four core areas:

### 01 — Executive Viewership Overview

- Total viewing sessions
- Unique viewers
- Total viewing minutes
- Average session duration
- Monthly viewing trends
- Top-performing television channels

### 02 — Channel Performance & Viewing Behaviour

- Top 10 channels by unique viewers
- Monthly viewing sessions
- Viewing minutes by day of week
- Weekday versus weekend consumption

### 03 — Audience Demographics

- Viewing consumption by age group
- Regional viewing performance
- Gender distribution
- Racial demographic distribution

### 04 — Viewing Patterns & Audience Engagement

- Hourly viewing consumption
- Viewing minutes by time of day
- Screen-time classification
- Channel performance by day of week

---

## 6. Key Analytical Findings

### 6.1 Viewership Growth

Bright TV experienced significant growth in recorded viewing activity throughout the quarter.

| Month | Viewing Sessions | Viewing Minutes |
|---|---:|---:|
| January | 2,203 | 17,483.75 |
| February | 2,976 | 23,560.97 |
| March | 4,821 | 50,335.33 |

- Viewing sessions increased by approximately 119% between January and March.
- Total viewing minutes increased by approximately 188%.
- March accounted for 55.1% of quarterly viewing minutes.
- Average session duration increased from 7.94 minutes in January to 10.44 minutes in March.

These results indicate growth in both viewing activity and session duration, although they do not independently establish paid subscription growth.

### 6.2 Sports Content Dominates Consumption

Sports programming emerged as a major driver of viewing activity.

- ICC Cricket World Cup 2011 generated the highest viewing consumption, with 24,727.53 viewing minutes.
- SuperSport Live Events attracted the highest number of unique viewers, reaching 1,164 individuals.
- Together, these two channels accounted for approximately 47.6% of total viewing minutes and 31% of viewing sessions.
- ICC Cricket World Cup 2011 achieved an average viewing duration of approximately 16.88 minutes per session.

This highlights the strategic importance of sports content in audience acquisition and engagement.

### 6.3 Viewing Patterns and Scheduling

- Peak viewing consumption occurred at 15:00 UTC, corresponding to 17:00 South African Standard Time.
- Saturday recorded the highest total viewing consumption.
- Monday was identified as the lowest-consumption day.
- Although weekdays generated more aggregate viewing minutes, weekends recorded higher average consumption per calendar day.
- Channel O and Trace TV were among the strongest-performing channels on Mondays.

These findings present opportunities to optimise programming schedules and introduce targeted content during low-consumption periods.

### 6.4 Audience Demographics

- Young adults represented the largest audience segment by viewing consumption.
- Young and mature adults collectively accounted for approximately 89.2% of viewing minutes.
- Gauteng was the highest-performing region, followed by the Western Cape.
- Together, Gauteng and the Western Cape accounted for approximately 56.1% of total viewing consumption.
- Male-coded records contributed approximately 88.5% of viewing minutes.

These patterns identify potential audience segments and geographical markets for controlled acquisition and engagement initiatives.

### 6.5 Audience Engagement and Retention

- Approximately 51.2% of observed viewers recorded only one viewing session during the analysis period.
- Low-usage sessions accounted for approximately 92.4% of viewing records.
- High-usage sessions represented only 3.3% of viewing records but generated approximately 38.6% of total viewing minutes.

This suggests an opportunity to encourage repeat viewing and develop strategies that convert occasional viewers into more engaged audiences.

---

## 7. Business Recommendations

### 7.1 Strengthen Sports Programming

- Prioritise high-performing sports content.
- Introduce complementary sports highlights, analysis and replay programming.
- Test sports-focused subscription packages.
- Evaluate content performance relative to acquisition and programming costs.

### 7.2 Improve Low-Consumption Periods

- Introduce targeted Monday programming initiatives.
- Test music and entertainment blocks featuring Channel O and Trace TV.
- Schedule promotional content ahead of peak viewing hours.
- Evaluate programming changes through controlled experiments.

### 7.3 Improve Customer Retention

- Develop personalised content recommendations.
- Encourage single-session viewers to return.
- Introduce targeted re-engagement campaigns, subject to verified marketing consent.
- Develop viewer-level segmentation based on recency, frequency and viewing duration.

### 7.4 Expand Customer Acquisition

- Prioritise acquisition experiments in Gauteng and the Western Cape.
- Develop campaigns targeting young and mature adult audiences.
- Test sports and entertainment subscription bundles.
- Explore underrepresented demographic and geographical segments through inclusive marketing initiatives.

### 7.5 Improve Data Quality

- Investigate missing demographic classifications.
- Validate email and social media marketing flags.
- Standardise timestamp conversion across all dashboard platforms.
- Integrate subscription, revenue, churn and campaign performance data into future analyses.

---

## 8. Proposed Business Success Measures

| Business Objective | Performance Indicator |
|---|---|
| Increase customer acquisition | Incremental paid subscriptions |
| Improve customer retention | 30-day and 90-day retention rates |
| Increase repeat engagement | Seven-day second-session rate |
| Improve Monday consumption | Monday viewing minutes per eligible viewer |
| Optimise content investment | Content cost per engaged viewing minute |
| Improve marketing efficiency | Customer acquisition cost |
| Improve data quality | Profile completeness and verified consent rates |

Recommendations should be evaluated through controlled business experiments rather than assumed to produce guaranteed results.

---

## 9. Data Quality and Analytical Limitations

The analysis identified several limitations that should be considered when interpreting the results:

- Unique viewer IDs represent observed active viewers rather than confirmed paying subscribers.
- Subscription revenue, acquisition dates, cancellations and campaign exposure were not available.
- The recorded audience was heavily concentrated among male-coded profiles, which may not represent the broader television market.
- Approximately 11.7% of viewing records had missing or unspecified race classifications.
- Email and social media flags were uniformly set to 1, limiting their usefulness for marketing segmentation and preventing verification of marketing consent.
- The dataset provides observational evidence and does not establish causal relationships.

A timestamp validation exercise also identified that the original dashboard uses UTC-based timestamps. Converting these timestamps to SAST shifts five sessions into April.

The strict South African calendar-quarter dataset contains:

- 9,995 viewing sessions
- 4,383 unique active viewers
- 91,370.47 viewing minutes

The final insights report distinguishes these local-time calculations from the original dashboard benchmarks.

---

## 10. Tools and Technologies

| Tool | Purpose |
|---|---|
| Databricks SQL | Data cleaning, transformation and analysis |
| Microsoft Excel | Exploratory analysis, pivot tables and dashboards |
| Power BI | Interactive business intelligence reports |
| Google Looker Studio | Cloud-based dashboard development |
| Databricks Dashboards | SQL-driven data visualisation |
| Lovable AI | Interactive web dashboard development |
| Miro | Analytical framework and project planning |
| Canva | Gantt chart and project timeline |
| Microsoft PowerPoint | Stakeholder presentation |

---

## 11. Project Deliverables

- Business problem and analytical framework
- Project timeline and Gantt chart
- Data cleaning and transformation SQL scripts
- Exploratory data analysis
- Microsoft Excel dashboard
- Power BI dashboard
- Google Looker Studio dashboard
- Databricks dashboard
- Lovable interactive web dashboard
- Final insights and recommendations report
- Executive stakeholder presentation

---

## 12. Live Dashboards

- [Databricks Dashboard](https://dbc-d70d822f-cc71.cloud.databricks.com/dashboardsv3/01f183677aa21510934354dbdb1bb36a/published?o=7474653181647319)
- [Lovable Interactive Dashboard](https://brightview-spotlight.lovable.app/)

Additional dashboards, SQL scripts, project planning documents and presentation materials are available in the repository.

---

## 13. Skills Demonstrated

- SQL querying and data transformation
- Data cleaning and quality assessment
- Feature engineering
- Exploratory data analysis
- Statistical interpretation
- KPI development
- Business intelligence
- Interactive dashboard development
- Data visualisation
- Data storytelling
- Customer segmentation
- Business strategy and recommendations
- Stakeholder communication
- Project management

---

## 14. Conclusion

The Bright TV Viewership Analytics project demonstrates how raw customer and transactional data can be transformed into meaningful business intelligence.

The analysis identified significant growth in recorded viewing activity, the importance of sports programming, opportunities to improve repeat engagement, and potential strategies for customer acquisition and retention.

By combining SQL, exploratory data analysis, interactive dashboards and business-focused recommendations, the project provides a structured foundation for supporting Bright TV's Customer Value Management strategy.

---

## Author

**Kagiso Matenchi**

BSc Mathematical Sciences — Mathematical Statistics with Economics and Financial Orientation

University of Johannesburg

Areas of interest: Data Analytics | Data Science | Business Intelligence | Mathematical Statistics | Quantitative Finance
