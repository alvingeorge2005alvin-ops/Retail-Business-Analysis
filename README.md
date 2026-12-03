📊 Retail Business Analytics Report

An interactive Power BI dashboard that analyzes retail sales, profitability, and customer demographics across categories, segments, countries, and time periods. It helps business users see what is selling, where, to whom, and how profitably.


🎯 Project Objectives

Track overall sales and profit performance with year-over-year (YoY) comparison

Identify the best-performing categories, segments, products, and countries

Understand customer behavior: most active buyers and most valuable customers

Reveal regional and state-level performance

Show how order priority affects profit

📑 Dashboard Pages

The report has three pages, switched with the navigation buttons on the left.

1. Sales

Visual	Description

KPI cards	Total Sales, Avg Sales per Order, Total Sales LY, YoY Sales %

Total Sales by Category	Bar chart: Technology, Furniture, Office Supplies

Total Sales by Segment	Donut chart: Consumer, Corporate, Home Office

Top 5 Selling Products by Year	Ribbon chart showing rank changes from 2011 to 2014

Sales Comparison	Monthly line chart: current year vs last year

Total Sales by Top 10 Country	Treemap of the leading markets

2. Profit

Visual	Description

KPI cards	Total Profit, Avg Profit per Order, Total Profit LY, YoY Profit %

Total Profit by Category	Bar chart

Total Profit by Segment	Donut chart

Top 5 Profitable Products	Column chart

Profit Comparison	Monthly area/line chart: current year vs last year

3. Demographics

Visual	Description

KPI cards	Total Customers, Total Products, Total Orders, Avg Sales per State

Top 10 Active Buyers	Customers ranked by number of orders

Top 10 Valuable Customers	Customers ranked by sales value

Sales and Profit by Region	Clustered column chart

Profit by Order Priority	Donut chart: Critical, High, Medium, Low

Top 10 Valuable States	Column chart

Slicers: Year-Month, Country, and Top N (Demographics page) filter the visuals.


🔑 Key Metrics

Metric	Value

Total Sales	$12.64M

Total Sales (Last Year)	$8.34M

YoY Sales Growth	51.54%

Total Profit	$1.47M

Total Profit (Last Year)	$963.29K

YoY Profit Growth	52.34%

Avg Sales per Order	$504.99

Avg Profit per Order	$58.62

Total Orders	25K

Total Customers	1,590

Total Products	3,797

Avg Sales per State	$11.56K


💡 Key Insights

Strong growth: sales and profit both grew by more than 50% compared with last year.

Technology leads in both sales ($4.74M) and profit ($0.66M).

Furniture is the weak spot: it is the second-largest category by sales ($4.11M) but the lowest in profit ($0.29M), which suggests a much lower margin (about 7%, versus about 14% for Technology and Office 
Supplies).

Consumer is the largest segment, at about 51% of sales and profit. Corporate follows at about 30%, and Home Office at about 18%.

United States is the top market by a wide margin ($2.30M), followed by Australia, France, China, and Germany.

Medium-priority orders drive the most profit (about 59% of the total, $864K).

Seasonality: sales and profit rise in the second half of the year, peaking from August to December.

Top states: England, California, and New York lead in profit.

Top profitable products include the Canon imageCLASS 2200 Advanced Copier, Cisco and Motorola smartphones, the Hoover stove, and the Sauder Classic bookcase.


🛠️ Tools & Technologies

Power BI Desktop: data modeling, DAX measures, and visualization

Power Query: data cleaning and transformation

DAX: KPI calculations, including YoY and last-year comparisons

Custom dark-themed background and page-navigation buttons


🧮 Example DAX Measures
DAX
Total_Sales = SUM(Orders[Sales])

Total_Profit = SUM(Orders[Profit])

Avg_Sales_Per_Order = DIVIDE([Total_Sales], DISTINCTCOUNT(Orders[Order ID]))

Total_Sales_LY = CALCULATE([Total_Sales], SAMEPERIODLASTYEAR('Date'[Date]))

YoY_Sales = DIVIDE([Total_Sales] - [Total_Sales_LY], [Total_Sales_LY])
