# 📊 Amazon India Fashion Sales Dashboard

An interactive Power BI dashboard developed to analyse Amazon India’s fashion sales performance, customer purchasing patterns, product categories, order status, geographical distribution, and fulfilment efficiency.

This project was created as part of a university Data Visualisation assignment using an Amazon Sales Report dataset obtained from Kaggle.

## 🖼️ Dashboard Preview

### Introduction Page

![Amazon India Fashion Sales Dashboard Introduction](screenshots/IntroPage.png)

The introduction page presents the project scope, dataset information, analysis objectives, and navigation buttons to access the dashboard pages.

### Sales Overview

![Amazon India Fashion Sales Overview](screenshots/Dashboard1.png)

The overview dashboard provides a summary of overall sales performance, including:

* Total revenue
* Total number of orders
* Cancellation rate
* Average order value
* Monthly revenue trend
* Order distribution by status
* Revenue by product category
* Revenue by clothing size

### Geographic and Fulfilment Analysis

![Amazon India Geographic and Fulfilment Analysis](screenshots/Dashboard2.png)

The second dashboard focuses on geographical sales distribution and fulfilment performance, including:

* Revenue distribution by Indian state
* Orders by B2C and B2B order type
* Expedited and standard service-level comparison
* Revenue by fulfilment provider
* Order fulfilment status

## 📖 Project Story

This dashboard explores three main business questions:

1. Which product categories drive Amazon India’s fashion sales?
2. Where are the customers and sales geographically distributed?
3. How reliable and efficient is the order fulfilment pipeline?

## 📂 Dataset Information

| Item    | Description                      |
| ------- | -------------------------------- |
| Source  | Amazon Sales Report from Kaggle  |
| Subject | Indian fashion e-commerce orders |
| Period  | April to June 2022               |
| Records | 128,975 rows                     |
| Fields  | 19 columns                       |
| Tool    | Microsoft Power BI Desktop       |

## 📈 Key Performance Indicators

The dashboard highlights the following overall results:

| KPI                 |               Result |
| ------------------- | -------------------: |
| Total Revenue       |        39.15 million |
| Total Orders        | Approximately 46,000 |
| Cancellation Rate   |                9.13% |
| Average Order Value |               851.81 |

## 🔍 Key Insights

### Monthly Revenue

Revenue decreased throughout the analysed period:

* April: approximately 15.5 million
* May: approximately 12.6 million
* June: approximately 11.0 million

This shows a downward sales trend from April to June 2022.

### Product Category Performance

The **Set** category generated the highest total revenue among the fashion categories displayed in the dashboard.

The dashboard also allows users to filter and compare categories such as:

* Blouse
* Bottom
* Dupatta
* Ethnic Dress
* Kurta
* Saree
* Set
* Top
* Western Dress

### Product Size Performance

The dashboard compares revenue across clothing sizes. Size **M** generated the highest displayed revenue, followed by sizes such as L, XL, S, XXL, and 3XL.

### Order Status

Most orders were successfully shipped, while a smaller proportion were cancelled, pending, returned, damaged, rejected, or still progressing through the delivery process.

### Order Type

The majority of orders were B2C transactions, while B2B orders represented a very small proportion of the dataset.

### Service Level

Expedited orders were considerably more common than standard orders:

* Expedited: approximately 82,000 orders
* Standard: approximately 37,000 orders

### Geographic Distribution

Sales were distributed across multiple Indian states. The interactive map helps users identify locations with greater sales activity and compare state-level revenue.

### Fulfilment Performance

The dashboard compares Amazon and merchant fulfilment based on order status. This allows users to evaluate the percentage of shipped, cancelled, pending, and other fulfilment outcomes.

## 🎛️ Interactive Features

The dashboard includes interactive controls that allow users to explore the data by:

* Date range
* Indian state
* Product category
* Order status
* Product size
* Order type
* Service level
* Fulfilment provider

Navigation buttons are also included to move between the introduction, overview, and detailed analysis pages.

## 🧹 Data Preparation

The dataset was prepared and transformed before visualisation. The data-preparation process included:

* Reviewing column names and data types
* Handling unnecessary or incomplete fields
* Preparing date fields for time-based analysis
* Organising product categories and sizes
* Preparing order status information
* Creating fields required for revenue and order analysis
* Structuring the data for interactive Power BI visuals

## 🛠️ Tools and Skills Demonstrated

* Microsoft Power BI Desktop
* Power Query
* Data cleaning and transformation
* Data modelling
* Interactive dashboard design
* KPI development
* Business data analysis
* Data storytelling
* Chart and visual selection
* Slicers and filters
* Dashboard navigation
* E-commerce sales analysis

## 📁 Repository Structure

```text
power-bi-visual-dashboard/
├── PowerBI_Visual_Dashboard.pbix/
│   └── Visual_Dashboard.pbix
├── screenshots/
│   ├── IntroPage.png
│   ├── Dashboard1.png
│   └── Dashboard2.png
└── README.md
```

## 📥 Download the Dashboard

The complete Power BI dashboard file is available here:

[Download the Power BI Dashboard](PowerBI_Visual_Dashboard.pbix/Visual_Dashboard.pbix)

To open the dashboard:

1. Download the `.pbix` file.
2. Install Microsoft Power BI Desktop.
3. Open the downloaded file using Power BI Desktop.
4. Use the available slicers, filters, and navigation buttons to explore the dashboard.

## 📚 What I Learned

Through this project, I gained practical experience in:

* Cleaning and preparing a large dataset
* Transforming data using Power Query
* Selecting suitable charts for different types of information
* Creating meaningful KPIs
* Designing interactive dashboard pages
* Applying filters and slicers
* Analysing sales and order patterns
* Presenting findings through data storytelling
* Improving dashboard consistency and readability
* Converting raw e-commerce data into understandable business insights

## 📌 Project Information

* **Project Type:** University Data Visualisation assignment
* **Dashboard Tool:** Microsoft Power BI Desktop
* **Dataset:** Amazon India Fashion Sales
* **Analysis Period:** April to June 2022
* **Dataset Size:** 128,975 records
* **Purpose:** Academic learning and portfolio demonstration

## 📄 Disclaimer

This project was developed for educational and portfolio purposes. The dataset was obtained from a publicly available Kaggle source. All analysis and visualisations presented in this repository were created as part of the project.
