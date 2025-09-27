# Marketing_Analytics


## Table of Contents
- [Project Overview](#project-overview)
- [Data Sources](#data-sources)
- [Marketing Analytics Presentation](#marketing-analytics-presentation-click-here-to-see-the-powerpoint-presentation)
### Project Overview
This project aims to conduct a comprehensive analysis of the company's recent marketing initiatives to diagnose the reasons for declining customer engagement and conversion rates. The final objective is to deliver a data-driven strategy to optimize future campaigns and drive growth.

### Data Sources
[Marketing Data](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver16&tabs=ssms): The primary datased used for this analysis is the ['AdventureWorksDW2022.bak'](https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorksDW2022.bak) file, containing detailed information about company's marketing performance.

### Tools

- SQL Server - Data Cleaning
- Python - Sentiment Analysis
- Power BI - Building [an Interactive Dashboard](https://github.com/fraeaenek/Marketing_Analytics/blob/main/project_MarketingAnalytics.pbix)


### Data Cleaning [click here to see SQL file](https://github.com/fraeaenek/Marketing_Analytics/blob/main/data_cleaning.sql)
In the initial data preparation phase, I performed the following tasks:
1. Data loading and inspection.
2. Handling missing values.
3. Data cleaning and formatting.

### Sentiment Analysis [click here to see .py file](https://github.com/fraeaenek/Marketing_Analytics/blob/main/customers_reviews_enrichment.py)
1. Data Extraction: It connects to a SQL database and fetches a table containing customer reviews, which include a text review and a numerical rating.
2. Sentiment Analysis with VADER: It uses the VADER tool from the NLTK library to analyze the text of each review. VADER provides a 'compound score' between -1 (very negative) and +1 (very positive).
3. Hybrid Categorization: This is the key feature. Instead of relying only on the text analysis, it creates a final sentiment category by combining the VADER score with the existing customer rating. This helps resolve contradictions (e.g., a positive text review with a low rating, or vice-versa). The categories are:
   - Positive
   - Negative
   - Neutral
   - Mixed Positive
   - Mixed Negative
4. Score Bucketing: It also groups the raw VADER scores into buckets (e.g., '0.5 to 1.0' for strongly positive) for easier analysis.
5. Output: Finally, it displays a sample of the results and saves the enriched data (with the new sentiment columns) to a new [CSV file](https://github.com/fraeaenek/Marketing_Analytics/blob/main/fact_customer_reviews_with_sentiment.csv).

### Marketing Analytics Presentation [click here to see the Powerpoint presentation](https://github.com/fraeaenek/Marketing_Analytics/blob/main/project_MarketingAnalytics.pptx)
The presentation provides an overview of key business performance insights. It highlights three main areas:
1. Conversion Rates
2. Customer Engagement
3. Customer Feedback

The presentation concludes with goals and recommended actions.
