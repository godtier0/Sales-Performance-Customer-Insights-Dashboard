# DAX Measures
This document lists the DAX measures used in the Power BI model.

# Measure Table

## % of All Orders

```DAX
% of All Orders =
				
				DIVIDE(
				    [Total Orders],
				    [All Orders]
				)
```
**Description:** TODO - Describe the business purpose of **% of All Orders**.

## % of All Returns

```DAX
% of All Returns =
				
				DIVIDE(
				    [Total Returns],
				    [All Returns]
				)
```
**Description:** TODO - Describe the business purpose of **% of All Returns**.

## 10-Day Rolling Revenue

```DAX
10-Day Rolling Revenue =
				
				CALCULATE(
				    [Total Revenue],
				    DATESINPERIOD(
				        'Calendar Lookup'[Date],
				        MAX(
				            'Calendar Lookup'[Date]
				        ),
				        -10,
				        DAY
				    )
				)
```
**Description:** TODO - Describe the business purpose of **10-Day Rolling Revenue**.

## 90-Day Rolling Profit

```DAX
90-Day Rolling Profit =
				
				CALCULATE(
				    [Total Profit],
				    DATESINPERIOD(
				        'Calendar Lookup'[Date],
				        MAX(
				            'Calendar Lookup'[Date]
				        ),
				        -90,
				        DAY
				    )
				)
```
**Description:** TODO - Describe the business purpose of **90-Day Rolling Profit**.

## Adjusted Price

```DAX
Adjusted Price =
[Average Retail Price] * 1 + 'Price Adjustment'[Price Adjustment Value]
```
**Description:** TODO - Describe the business purpose of **Adjusted Price**.

## Adjusted Profit

```DAX
Adjusted Profit =
[Adjusted Revenue] - [Total Cost]
```
**Description:** TODO - Describe the business purpose of **Adjusted Profit**.

## Adjusted Revenue

```DAX
Adjusted Revenue =
				
				SUMX(
				    'Sales Data',
				    'Sales Data'[OrderQuantity] * 
				    [Adjusted Price])
```
**Description:** TODO - Describe the business purpose of **Adjusted Revenue**.

## All Orders

```DAX
All Orders =
				
				CALCULATE(
				    [Total Orders],
				    ALL(
				        'Sales Data'
				    )
				)
```
**Description:** TODO - Describe the business purpose of **All Orders**.

## All Returns

```DAX
All Returns =
				
				CALCULATE(
				    [Total Returns],
				    ALL(
				        'Returns Data'
				    )
				)
```
**Description:** TODO - Describe the business purpose of **All Returns**.

## Average Retail Price

```DAX
Average Retail Price =
				
				AVERAGE(
				    'Product Lookup'[ProductPrice]
				)
```
**Description:** TODO - Describe the business purpose of **Average Retail Price**.

## Average Revenue Per Customer

```DAX
Average Revenue Per Customer =
				
				DIVIDE(
				    [Total Revenue],
				    DISTINCTCOUNT('Sales Data'[CustomerKey]
				))
```
**Description:** TODO - Describe the business purpose of **Average Revenue Per Customer**.

## Bike Return Rate

```DAX
Bike Return Rate =
				
				CALCULATE(
				    [Return Rate],
				    'Product Categories Lookup'[CategoryName] = "Bikes"
				)
```
**Description:** TODO - Describe the business purpose of **Bike Return Rate**.

## Bike Returns

```DAX
Bike Returns =
				
				CALCULATE(
				    [Total Returns],
				    'Product Categories Lookup'[CategoryName] = "Bikes"
				    )
```
**Description:** TODO - Describe the business purpose of **Bike Returns**.

## Bike Sales

```DAX
Bike Sales =
				
				CALCULATE(
				    [Quantity Sold],
				    'Product Categories Lookup'[CategoryName] = "Bikes"
				    )
```
**Description:** TODO - Describe the business purpose of **Bike Sales**.

## Bulk Orders

```DAX
Bulk Orders =
				
				CALCULATE(
				    [Total Orders],
				    'Sales Data'[OrderQuantity] > 1
				)
```
**Description:** TODO - Describe the business purpose of **Bulk Orders**.

## High Ticket Orders

```DAX
High Ticket Orders =
				
				CALCULATE(
				    [Total Orders],
				    FILTER(
				        'Product Lookup',
				        'Product Lookup'[ProductPrice] > [Overall Average Price]
				    )
				)
```
**Description:** TODO - Describe the business purpose of **High Ticket Orders**.

## Order Target

```DAX
Order Target =
				
				[Previous Month Orders] * 1.1
```
**Description:** TODO - Describe the business purpose of **Order Target**.

## Order Target Gap

```DAX
Order Target Gap =
[Total Orders] - [Order Target]
```
**Description:** TODO - Describe the business purpose of **Order Target Gap**.

## Overall Average Price

```DAX
Overall Average Price =
				
				CALCULATE(
				    [Average Retail Price],
				    ALL(
				        'Product Lookup'
				    )
				)
```
**Description:** TODO - Describe the business purpose of **Overall Average Price**.

## Previous Month Orders

```DAX
Previous Month Orders =
				
				CALCULATE(
				    [Total Orders],
				    DATEADD(
				        'Calendar Lookup'[Date],
				        -1,
				        MONTH
				    )
				)
```
**Description:** TODO - Describe the business purpose of **Previous Month Orders**.

## Previous Month Profit

```DAX
Previous Month Profit =
				
				CALCULATE(
				    [Total Profit],
				    DATEADD(
				        'Calendar Lookup'[Date],
				        -1,
				        MONTH
				    )
				)
```
**Description:** TODO - Describe the business purpose of **Previous Month Profit**.

## Previous Month Returns

```DAX
Previous Month Returns =
				
				CALCULATE(
				    [Total Returns],
				    DATEADD(
				        'Calendar Lookup'[Date],
				        -1,
				        MONTH
				    )
				)
```
**Description:** TODO - Describe the business purpose of **Previous Month Returns**.

## Previous Month Revenue

```DAX
Previous Month Revenue =
				
				CALCULATE(
				    [Total Revenue],
				    DATEADD(
				        'Calendar Lookup'[Date],
				        -1,
				        MONTH
				    )
				)
```
**Description:** TODO - Describe the business purpose of **Previous Month Revenue**.

## Profit Margin

```DAX
Profit Margin =
DIVIDE([Total Profit], [Total Revenue]) * 100
```
**Description:** TODO - Describe the business purpose of **Profit Margin**.

## Profit Target

```DAX
Profit Target =
				
				[Previous Month Profit] * 1.1
```
**Description:** TODO - Describe the business purpose of **Profit Target**.

## Profit Target Gap

```DAX
Profit Target Gap =
[Total Profit] - [Profit Target]
```
**Description:** TODO - Describe the business purpose of **Profit Target Gap**.

## Quantity Returned

```DAX
Quantity Returned =
				
				SUM(
				    'Returns Data'[ReturnQuantity]
				)
```
**Description:** TODO - Describe the business purpose of **Quantity Returned**.

## Quantity Sold

```DAX
Quantity Sold =
				
				SUM(
				    'Sales Data'[OrderQuantity]
				)
```
**Description:** TODO - Describe the business purpose of **Quantity Sold**.

## Return Rate

```DAX
Return Rate =
				
				DIVIDE(
				    [Quantity Returned],[Quantity Sold],"No Sales"
				)
```
**Description:** TODO - Describe the business purpose of **Return Rate**.

## Revenue Target

```DAX
Revenue Target =
				
				[Previous Month Revenue] * 1.1
```
**Description:** TODO - Describe the business purpose of **Revenue Target**.

## Revenue Target Gap

```DAX
Revenue Target Gap =
[Total Revenue] - [Revenue Target]
```
**Description:** TODO - Describe the business purpose of **Revenue Target Gap**.

## Total Cost

```DAX
Total Cost =
				
				SUMX(
				    'Sales Data',
				    'Sales Data'[OrderQuantity] *
				    RELATED(
				        'Product Lookup'[ProductCost]
				    )
				)
```
**Description:** TODO - Describe the business purpose of **Total Cost**.

## Total Customers

```DAX
Total Customers =
				
				DISTINCTCOUNT(
				    'Sales Data'[CustomerKey]
				)
```
**Description:** TODO - Describe the business purpose of **Total Customers**.

## Total Orders

```DAX
Total Orders =
				
				DISTINCTCOUNT(
				    'Sales Data'[OrderNumber]
				)
```
**Description:** TODO - Describe the business purpose of **Total Orders**.

## Total Orders (Customer Detail)

```DAX
Total Orders (Customer Detail) =
				
				IF(
				    HASONEVALUE(
				        'Customer Lookup'[CustomerKey]
				    ),
				    [Total Orders],
				    "-"
				)
```
**Description:** TODO - Describe the business purpose of **Total Orders (Customer Detail)**.

## Total Profit

```DAX
Total Profit =
				
				[Total Revenue] - [Total Cost]
```
**Description:** TODO - Describe the business purpose of **Total Profit**.

## Total Returns

```DAX
Total Returns =
				
				COUNT(
				    'Returns Data'[ReturnQuantity]
				)
```
**Description:** TODO - Describe the business purpose of **Total Returns**.

## Total Revenue

```DAX
Total Revenue =
				
				SUMX(
				    'Sales Data',
				    'Sales Data'[OrderQuantity] * 
				    RELATED(
				        'Product Lookup'[ProductPrice]
				    )
				)
```
**Description:** TODO - Describe the business purpose of **Total Revenue**.

## Total Revenue (Customer Detail)

```DAX
Total Revenue (Customer Detail) =
				
				IF(
				    HASONEVALUE(
				        'Customer Lookup'[CustomerKey]
				    ),
				    [Total Revenue],
				    "-"
				)
```
**Description:** TODO - Describe the business purpose of **Total Revenue (Customer Detail)**.

## Weekend Orders

```DAX
Weekend Orders =
				
				CALCULATE(
				    [Total Orders],
				    'Calendar Lookup'[Weekend] = "Weekend"
				)
```
**Description:** TODO - Describe the business purpose of **Weekend Orders**.

## YTD Revenue

```DAX
YTD Revenue =
				
				CALCULATE(
				    [Total Revenue],
				    DATESYTD(
				        'Calendar Lookup'[Date]
				    )
				)
```
**Description:** TODO - Describe the business purpose of **YTD Revenue**.

# Customer Lookup

## Full Name (Customer Detail)

```DAX
Full Name (Customer Detail) =
				
				IF(
				    HASONEVALUE(
				        'Customer Lookup'[CustomerKey]
				    ),
				    MAX(
				        'Customer Lookup'[Full Name]
				    ),
				    "Multiple Customers"
				)
```
**Description:** TODO - Describe the business purpose of **Full Name (Customer Detail)**.

# Price Adjustment

## Price Adjustment Value

```DAX
Price Adjustment Value =
SELECTEDVALUE('Price Adjustment'[Price Adjustment], 0)
```
**Description:** TODO - Describe the business purpose of **Price Adjustment Value**.
