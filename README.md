# Sales-Customer-Profitability-Insights-Dashboard-Power-BI
Interactive Power BI dashboard analyzing sales performance, customer behavior, and product profitability using Power Query, DAX, and data modeling.

A data analysis and visualization project built using Power BI to understand sales performance, customer purchasing behavior, and product profitability.
This project focuses on data cleaning, transformation, data modeling, DAX calculations, and interactive dashboard creation.
The final output is an interactive Power BI dashboard that helps analyze products, customers, states, and purchase trends over time.

Project Objective

• Clean and prepare raw sales data for analysis
• Analyze product-wise and customer-wise sales performance
• Understand profitability by comparing price and production cost
• Build an interactive Power BI dashboard for business insights

Data Cleaning Process

Before creating the dashboard, the dataset was reviewed and cleaned using Power Query.
• Removed unnecessary rows and blank values
• Fixed column headers and data types (date, currency, numeric fields)
• Filtered out irrelevant products not suitable for long-term analysis
• Unpivoted date columns to make the data visualization-ready
• Renamed columns for better clarity and understanding
All transformations were tracked using Applied Steps in Power Query.

Data Modeling & Relationships

Multiple tables were used in this project and connected using proper relationships.
• Created relationships using Customer ID and Product ID
• Used bi-directional cross filtering for accurate analysis
• Verified relationships in the Model view before building visuals
This helped ensure consistent and reliable results across the dashboard.

DAX Calculations

Several DAX measures and calculated columns were created, including:
• Total Units Sold
• Total Purchased
• Profit calculation
• Order Size (Big Order / Small Order) using IF conditions
• Understanding and applying SUM vs SUMX for correct profit calculations
These measures were used across multiple visuals in the dashboard.

Dashboard Creation

Created multiple visualizations to analyze different business aspects:
• Bar charts for product and customer performance
• Line chart to analyze purchases over time
• Donut chart to show state-wise purchase distribution
• Scatter plot to compare price vs production cost
• Cards to highlight key KPIs
Interactive features like drill-down and filters were added to improve exploration.

Key Dashboard Insights

• Certain products contribute significantly more to total sales
• A small group of customers account for a large portion of purchases
• Some high-selling products have lower profitability due to cost
• Sales patterns vary across states and specific days

Tools & Techniques Used

• Power BI Desktop
• Power Query (ETL)
• DAX (Measures & Calculated Columns)
• Data Modeling & Relationships
• Interactive Visualizations & Drill Down

#Dashboard Preview
• Dashboard screenshot is included in the project files.

How to Use

• Download the Power BI (.pbix) file from this repository
• Open it in Power BI Desktop
• Use filters and drill-down options to explore insights
• Interact with visuals to understand trends and performance

#Note
This project was created as part of my data analytics learning journey to strengthen my skills in Power BI, DAX, and data visualization.
