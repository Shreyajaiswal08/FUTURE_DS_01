🛒 E-Commerce Sales Dashboard | Data Science & Analytics Internship (Future Interns)

📘 Project Overview  
This Power BI project was developed as part of my Data Science & Analytics Internship at Future Interns.  
The goal of this task was to analyse e-commerce sales data and build an interactive dashboard that provides insights into **sales performance, best-selling products, and high-revenue categories.  

🎯 Objective  
To identify key sales trends, top-performing products, and high-revenue categories that drive business growth — enabling data-driven decision-making.  

📊 Dashboard Highlights  
Tools Used:Power BI  

Key Performance Indicators (KPIs):
- 💰 Total Revenue: 10.02M  
- 📦 Total Quantity Sold:5M  
- 🛒 Total Orders: 23K  
- 📈 Average Order Value: 427.57  

Interactive Filters:
- Invoice Date (timeline slicer)  
- Product Description  
- Country  
 📈 Visuals Included  
1.KPI Cards:Display overall sales performance metrics.  
2. Sales Trends Over Time:Line chart showing monthly sales trends.  
3. Best-Selling Products:Horizontal bar chart highlighting top products by sales volume.  
4. High-Revenue Categories:Comparison of categories generating the most revenue.  

 🧮 DAX Measures Used  
DAX
-Total Revenue
Total Revenue = SUM(Sales[TotalRevenue])

-Total Quantity Sold
Total Quantity Sold = SUM(Sales[Quantity])

-Total Orders
Total Orders = DISTINCTCOUNT(Sales[OrderID])

-Average Order Value
Average Order = DIVIDE([Total Revenue], [Total Orders])

-Sales Trend
Sales Over Time = SUM(Sales[TotalRevenue])

💡 Insights & Learnings  
- Sales showed steady growth with a noticeable peak during **holiday months (Nov 2010).  
- The Average Order Value (₹427.57) indicates a moderately priced customer purchase range.  
- Seasonal spikes in demand suggest a strong influence of gifting periods and festivals.  

🧠 Skills Gained  
- Data Cleaning & Transformation  
- DAX (Data Analysis Expressions)  
- Data Visualization and Storytelling  
- Business Sales Analysis  
- Power BI Dashboard Design

  
