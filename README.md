# PySpark-Food-Sales-Analytics
Developed a PySpark-based analytics pipeline to integrate and analyze multi-channel food sales data from Swiggy, Zomato, and in-house orders. Cleaned and transformed datasets, computed KPIs, and visualized revenue, product performance, and sales trends using Matplotlib and Seaborn for actionable business insights.

# Problem Statement
A food service business receives large volumes of sales data from multiple channels such as Swiggy, Zomato, and in-house restaurant orders across different countries. The business menu and sales transactions are stored in separate datasets. However, there is no integrated analytics system to measure performance, identify top-selling products, monitor customer behavior, and track sales trends over time.

This lack of consolidated analysis makes it challenging for management to:

Understand revenue contribution by product, customer, and region.

Identify high-value customers and frequently ordered items.

Detect seasonal trends in monthly, quarterly, and yearly sales.

Compare performance across order sources and geographies.

To address this, a PySpark-based data analysis pipeline is required to:

Integrate the menu and sales datasets.

Clean and transform the data for analysis.

Calculate key performance indicators (KPIs) including revenue by product, customer, region, and channel, as well as order frequency and product popularity.

Visualize results using Matplotlib and Seaborn for actionable business insights.



# Description:
This project focuses on developing a big data analytics solution to evaluate and optimize sales performance for a multi-channel food service business. The organization receives a high volume of orders from various sources including Swiggy, Zomato, and in-house restaurant sales, across multiple countries. Sales records are stored separately from the menu dataset, making it challenging to derive integrated insights.

Using PySpark as the primary processing engine, the project ingests both datasets — menu.csv containing product details and prices, and sales.csv containing transaction records. The data is cleaned to remove formatting inconsistencies, empty columns, and invalid entries. Dates are standardized and decomposed into month, quarter, and year components to enable time-series analysis.

A join operation between the sales and menu datasets enriches transactional records with product names and prices, allowing for comprehensive revenue calculations. Key performance indicators (KPIs) are computed, including:

Total revenue by customer, product, country, and order source.

Order frequency per customer.

Monthly, quarterly, and yearly sales trends.

Identification of top-selling products by both order count and revenue.

The aggregated results are visualized using Matplotlib and Seaborn to produce clear, actionable charts. These visualizations enable stakeholders to quickly identify high-value customers, popular items, seasonal sales patterns, and performance differences across channels and geographies.

This end-to-end solution demonstrates the power of PySpark for scalable data processing, ensuring that the system can handle large datasets efficiently while producing business-ready insights. The project delivers a repeatable analytics workflow that can be integrated into regular reporting cycles, enabling data-driven decision-making for product strategy, marketing, and operations.

Technologies Used: PySpark, Python, Matplotlib, Seaborn, Pandas
