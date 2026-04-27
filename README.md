# Social Media Analytics Dashboard Using Date Tables, Time Intelligence, and Bookmarks

## Objective

To analyze social media engagement performance and monitor key metrics such as views, likes, comments, shares, and engagement rate using Power BI.  
The dashboard leverages structured date tables, time intelligence functions, and interactive bookmarks to support trend analysis, forecasting, and data-driven decision-making.

---

## Dataset

**Social Media Engagement Dataset**

The dataset contains post-level social media performance data across multiple platforms.

### Key Attributes:
- Platform (Facebook, Instagram, Twitter)
- Post Type (Text, Image, Video)
- Post Length
- Views
- Likes
- Comments
- Shares
- Engagement Rate
- Generated Date (for time analysis)

---

## Why this dataset?

- Closely represents real-world social media analytics data
- Supports engagement and content performance analysis
- Enables platform-wise and content-type comparisons
- Suitable for time intelligence, forecasting, and dashboard storytelling

---

## Process Followed (Step by Step)

### 1. Data Loading

The dataset was imported into Power BI Desktop using the **Get Data (CSV)** option.

**Why?**  
To load raw social media performance data into Power BI for transformation and visualization.

---

### 2. Column Selection and Cleaning

Only columns required for analytics and KPI calculation were retained.

#### Columns Kept:
- Platform
- Post Type
- Post Length
- Views
- Likes
- Comments
- Shares
- Engagement Rate
- Date (generated)

#### Columns Removed:
- Any unused or redundant fields

**Why this selection?**  
The retained columns directly support engagement metrics, trend analysis, and visualizations.  
Removing unnecessary columns improves dashboard performance and clarity.

---

### 3. Date Column Creation (Power Query)

A synthetic **Date** column was created using Power Query to simulate realistic posting timelines.

**Why?**  
The original dataset lacked a date field, which is mandatory for:
- Time intelligence
- Trend analysis
- Forecasting
- Date table relationships

---

### 4. Date Table Creation (DAX)

A centralized **Date Table** was created using DAX with:
- Date
- Year
- Month
- Month Number
- Quarter

**Why?**  
A dedicated date table ensures:
- Accurate time-based calculations
- Consistent filtering
- Proper use of time intelligence functions

---

### 5. Relationship Modeling

A one-to-many relationship was created between:
- `DateTable[Date]`
- `SocialMediaDataset[Date]`

**Why?**  
Relationships enable time intelligence measures and ensure correct aggregation across visuals.

---

### 6. Master DAX Measures (KPIs)

The following measures were created using DAX:

- Total Views
- Total Engagement (Likes + Comments + Shares)
- Average Engagement Rate
- Last 15 Days Engagement
- Trend and Forecast Measures

**Why?**  
Measures allow dynamic KPI calculation that automatically responds to filters, slicers, and bookmarks.

---

### 7. Dashboard Layout Design

The dashboard was designed using a clean and professional layout with:

- KPI cards at the top
- Comparison and distribution charts in the middle
- Advanced analytics and forecasting visuals at the bottom

**Why?**  
This layout improves readability and helps users focus on high-level insights first.

---

### 8. Visualizations

The following visuals were included:

- KPI Cards for key metrics
- Bar and column charts for platform and content comparison
- Pie and donut charts for engagement distribution
- Scatter plot for post length vs engagement
- Waterfall chart for engagement contribution
- Line chart with **Last 15 Days Trend & Forecast**
- Decomposition Tree for engagement drivers
- Heatmap (Matrix with conditional formatting)
- Slicers for platform and post type filtering

**Why?**  
Multiple visualization types highlight different patterns and support faster insights.

---

### 9. Time Intelligence & Forecasting

- Last 15 days engagement trends were analyzed
- Forecasting was applied using Power BI’s built-in time series forecasting

**Why?**  
Time intelligence enables performance monitoring, short-term prediction, and trend detection.

---

### 10. Interactive Bookmarks

Bookmarks were created to provide:
- Platform-focused views
- Content-type storytelling
- Quick navigation across dashboard insights

**Why?**  
Bookmarks enhance interactivity and support dynamic storytelling for decision-makers.

---

### 11. Final Formatting and Optimization

- Consistent color themes
- Aligned visuals
- Clear titles and labels
- Reduced clutter

**Why?**  
Professional formatting improves usability and presentation quality.

---

## Final Outcome

The dashboard provides:

- Clear visibility into social media engagement performance
- Platform-wise and content-type insights
- Trend analysis and short-term forecasting
- Interactive storytelling through bookmarks
- Data-driven support for campaign and content strategy decisions

---

## Tools Used

- Microsoft Power BI Desktop
- DAX (Data Analysis Expressions)
- Power Query Editor
- CSV-based Social Media Dataset

---

## Conclusion

This project demonstrates how structured data modeling, date tables, time intelligence functions, and interactive dashboards can transform raw social media data into actionable insights.  
The dashboard supports engagement analysis, trend detection, forecasting, and strategic decision-making using modern BI techniques.
