# 📊 Social Media Influencer Analytics Dashboard

> **An interactive Business Intelligence dashboard built using Microsoft Power BI to analyze influencer performance, engagement metrics, platform trends, and audience insights across Instagram, YouTube, and TikTok.**

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi)
![Excel](https://img.shields.io/badge/Data-Excel-217346?logo=microsoftexcel)
![DAX](https://img.shields.io/badge/DAX-Measures-blue)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-success)

---

# 📖 Overview

Social media marketing has become one of the most influential strategies for businesses to reach their target audience. However, evaluating influencer performance across multiple platforms requires analyzing large volumes of engagement data, follower metrics, revenue trends, and audience behavior.

This project presents an interactive Power BI dashboard that transforms raw influencer data into meaningful business insights through Power Query, DAX, and dimensional data modeling.

The dashboard enables marketers and analysts to compare influencer performance, identify engagement trends, analyze revenue generation, and support data-driven marketing decisions.

---

# 🎯 Business Problem

Marketing agencies and brands collaborate with influencers across multiple platforms including Instagram, YouTube, and TikTok.

Traditional spreadsheet-based reporting makes it difficult to:

- Compare influencer performance
- Track engagement rates
- Analyze revenue contribution
- Monitor category performance
- Identify high-performing influencers
- Generate business insights

This project solves these challenges through an interactive Business Intelligence dashboard.

---

# 💡 Solution

The dashboard integrates influencer performance metrics into a centralized reporting system capable of:

- Monitoring engagement metrics
- Comparing platform performance
- Visualizing revenue trends
- Evaluating influencer categories
- Supporting marketing decision-making
- Providing interactive dashboard filtering

---

# ✨ Features

- 📊 Interactive KPI Dashboard
- 📈 Revenue Analysis
- 👥 Influencer Performance Tracking
- 📱 Platform Comparison
- 🍩 Category Distribution Analysis
- 🎯 Engagement Rate Analysis
- 🔍 Dynamic Filters & Slicers
- ⭐ Star Schema Data Model
- ⚡ Power Query Data Cleaning
- 📐 DAX Calculated Measures

---

# 🛠️ Tech Stack

### Business Intelligence

- Microsoft Power BI

### Data Processing

- Microsoft Excel
- Power Query

### Analytics

- DAX (Data Analysis Expressions)

### Data Modeling

- Star Schema
- Fact & Dimension Tables

---

# 📸 Dashboard Preview

## 🏠 Executive Dashboard

Provides an overview of influencer engagement, platform performance, and key marketing metrics.

![Dashboard](screenshots/dashboard-overview.png)

---

## 📈 Revenue Analysis

Compares revenue generated across different social media platforms and highlights high-performing channels.

![Revenue](screenshots/revenue-analysis.png)

---

## 🍩 Influencer Category Distribution

Visualizes influencer distribution across categories using a donut chart for quick comparison.

![Donut Chart](screenshots/donut-chart.png)

---

## 📊 Category Performance Analysis

Analyzes influencer performance by content category to identify engagement trends.

![Category Analysis](screenshots/category-analysis.png)

---

## 🏗️ Star Schema Data Model

Illustrates the dimensional data model used for efficient analytics and dashboard performance.

![Star Schema](screenshots/star-schema.png)

---

# ⚙️ Technical Implementation

## Data Preparation

- Imported Excel datasets into Power BI
- Cleaned data using Power Query
- Removed duplicates and inconsistencies
- Standardized categorical values
- Created relationships between tables

---

## Data Modeling

Implemented a Star Schema consisting of:

### Fact Table

- Influencer_Metrics

### Dimension Tables

- Dim_Influencer
- Dim_Platform
- Dim_Date

This dimensional model enables efficient filtering, aggregation, and drill-down analysis.

---

## DAX Measures

Implemented analytical measures including:

- Total Engagement
- Engagement Rate
- Average Engagement by Influencer
- Date Functions
- KPI Calculations

---

# 📊 Key Business Insights

The dashboard enables users to:

- Compare influencer performance across platforms
- Measure audience engagement
- Analyze revenue contribution
- Identify top-performing categories
- Monitor engagement trends
- Support data-driven influencer selection

---

# 📂 Dataset

The project uses structured Excel datasets containing influencer performance metrics including:

- Followers
- Likes
- Comments
- Posts
- Engagement Rate
- Platform
- Category
- Date

The dataset was cleaned and transformed using Power Query before visualization.

---

# 📈 Business Value

This dashboard demonstrates how Business Intelligence can transform raw social media data into actionable insights.

Potential stakeholders include:

- Marketing Agencies
- Digital Marketing Teams
- Brand Managers
- Social Media Analysts
- Influencer Marketing Platforms

---

# 📂 Project Structure

```text
Social-Media-Influencer-Analytics
│
├── assets/
├── dataset/
│   └── Influencer_Data.xlsx
│
├── report/
│   └── Project_Report.pdf
│
├── screenshots/
│   ├── dashboard-overview.png
│   ├── revenue-analysis.png
│   ├── donut-chart.png
│   ├── category-analysis.png
│   └── star-schema.png
│
├── README.md
├── LICENSE
└── .gitignore
```

---

# 🚀 Future Enhancements

- Live Social Media API Integration
- Real-time Dashboard Refresh
- Sentiment Analysis using NLP
- Predictive Influencer Performance
- Geographic Audience Analysis
- Power BI Service Deployment

---

# 📄 Project Documentation

A detailed project report explaining the data model, dashboard design, DAX calculations, and implementation is available in:

```text
report/Project_Report.pdf
```

---

# ⚠️ Note

The original Power BI (`.pbix`) development file is unavailable due to a system migration.

This repository includes:

- Source dataset
- Dashboard previews
- Project documentation
- Data model
- Technical implementation

which fully demonstrate the analytical workflow and project outcomes.

---

# 📜 License
This project is shared for educational and portfolio purposes.

---

## © Copyright

© 2026 Krishita K K. All Rights Reserved.

This repository is shared solely for portfolio and evaluation purposes.

No part of this source code may be copied, modified, redistributed, or used in other projects without prior written permission from the author.
