
<img width="1709" height="530" alt="Walmart_Sales_Performance_Dashboard" src="https://github.com/user-attachments/assets/90323d64-dae8-4fcb-ad37-7adb81fc06ae" />





Introduction


Objective of the Project: To evaluate the sales performance of the Walmart store for the year 2020, identifying high-growth product categories, regional strengths, and customer segment contributions.

Problem Being Addressed: Identifying which operational areas (categories, shipping modes, and regions) drove the most value and where optimizations are needed to increase profitability.

Key Datasets and Methodologies: The analysis utilizes the Analytical_Report.xlsx and "train.csv" datasets. Methodologies include data cleaning, Pivot Table aggregation, and dashboard visualization.  





Story of Data


Data Source: Internal retail transaction records and sales datasets provided in Analytical_Report.xlsx.  

Data Structure: The data is organized by transaction, including variables such as Order Date, Product Category, Sub-Category, Region, Shipping Mode, Customer Segment, and Sales Value.

Important Features:

Sales: The primary dependent variable for measuring success.

Region/State: Geographic indicators for localized performance.

Segment: Classification of customers (Consumer, Corporate, Home Office).





Data Splitting and Preprocessing


Data Cleaning: Removal of duplicates and ensuring date formats were consistent for 2020 filtering.

Industry Context: This analysis falls under the Retail industry, specifically focusing on big-box e-commerce and physical store fulfillment.

Stakeholders: Senior Management, Supply Chain Logistics, and the Marketing Department.

Value to the Industry: Provides a blueprint for resource allocation based on shipping efficiency and category demand.





Pre-Analysis


Identify Key Trends: Initial review indicated that the West region and the Consumer segment were consistently outperforming others.

Potential Correlations: A high correlation was observed between the use of Standard Class shipping and high-volume sales, suggesting customers prioritize cost over speed for larger orders.





In-Analysis

Analysis Techniques: Advanced Excel formulas and Pivot Tables were used to isolate the 2020 fiscal year data.

Unconfirmed Insights: There is a hypothesis that while Technology generates the highest total sales, Office Supplies may have a higher transaction frequency.

Recommendations: Adjust inventory levels in the West to meet higher demand and investigate the low performance in the South.





Post-Analysis and Insights


Key Findings:

Total Sales were dominated by the Technology category ($825,856).  

California is the top-performing state, contributing $446,306 to total revenue.  

Standard Class is the preferred shipping method by a wide margin, totaling $1,332,617 in sales.  

Comparison: Results confirmed the expectation that California would lead sales, but the significant lead of Phones ($326,488) over other sub-categories was higher than anticipated.  





Data Visualizations & Charts


Top Performing States: A donut chart highlighting California’s dominance at nearly 38% of the top 5 states' total.  

Best Customer Segment: A bar chart showing the Consumer segment leading with $1,146,708 in sales.  

Shipping Mode: A bar chart demonstrating that Standard Class generates nearly 3x the revenue of the next closest mode (Second Class).  







Recommendations and Observations


Actionable Insights:

Expand Technology Marketing: Since Technology is the leading category ($825,856), marketing spend should be doubled in this area.  

Standardize Logistics: Optimize the "Standard Class" supply chain further, as it handles the bulk of the store's revenue.  

Unexpected Outcomes: Same Day shipping accounts for the lowest revenue ($125,219), suggesting the premium cost may be a barrier for most segments. 


 


Conclusion


Key Learnings: The 2020 sales year was driven primarily by California-based Consumers purchasing Technology products.

Limitations: The data does not include profit margins, only gross sales; therefore, high sales in "Tables" (a top sub-category) may not reflect high profitability.

Future Research: A deep dive into the "South" region is required to understand the 17.28% regional performance lag.  





References & Appendices


References: Analytical_Report.xlsx; Sales Dashboard for Walmart Store 2020.  
Appendices: Detailed SQL queries and Excel Pivot tables used to derive sub-category totals.


