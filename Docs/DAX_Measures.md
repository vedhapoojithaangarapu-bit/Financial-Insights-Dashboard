# DAX measures (also stored in the semantic model, table `_Measures`)

Status values used: `SUCCESS`, `FAILED`, `PENDING` (exact values in Transactions.csv).


## 1 Financial

**Total Transactions**  
Count of transaction rows in the current filter context (all statuses).
```dax
Total Transactions = COUNTROWS(Transactions)
```

**Total Transaction Amount**  
Sum of amount across ALL statuses (success + failed + pending). Gross attempted value, NOT money actually moved.
```dax
Total Transaction Amount = SUM(Transactions[amount])
```

**Successful Transactions**  
Rows with status SUCCESS only.
```dax
Successful Transactions = CALCULATE(COUNTROWS(Transactions), Transactions[status] = "SUCCESS")
```

**Failed Transactions**  
Rows with status FAILED.
```dax
Failed Transactions = CALCULATE(COUNTROWS(Transactions), Transactions[status] = "FAILED")
```

**Pending Transactions**  
Rows with status PENDING. Never counted as successful.
```dax
Pending Transactions = CALCULATE(COUNTROWS(Transactions), Transactions[status] = "PENDING")
```

**Successful Transaction Amount**  
Amount of SUCCESS rows only.
```dax
Successful Transaction Amount = CALCULATE(SUM(Transactions[amount]), Transactions[status] = "SUCCESS")
```

**Failed Transaction Amount**  
Amount of FAILED rows (value that did not go through).
```dax
Failed Transaction Amount = CALCULATE(SUM(Transactions[amount]), Transactions[status] = "FAILED")
```

**Pending Transaction Amount**  
Amount of PENDING rows (value still unresolved).
```dax
Pending Transaction Amount = CALCULATE(SUM(Transactions[amount]), Transactions[status] = "PENDING")
```

**Success Rate**  
Successful / all transactions. Pending counts in the denominator.
```dax
Success Rate = DIVIDE([Successful Transactions], [Total Transactions])
```

**Failure Rate**  
Failed / all transactions.
```dax
Failure Rate = DIVIDE([Failed Transactions], [Total Transactions])
```

**Pending Rate**  
Pending / all transactions.
```dax
Pending Rate = DIVIDE([Pending Transactions], [Total Transactions])
```

**Completed Transaction Failure Rate**  
Failed / (Failed + Successful). Excludes pending, because pending has no final outcome yet.
```dax
Completed Transaction Failure Rate = DIVIDE([Failed Transactions], [Failed Transactions] + [Successful Transactions])
```

**Average Transaction Amount**  
Mean amount per transaction (all statuses).
```dax
Average Transaction Amount = DIVIDE([Total Transaction Amount], [Total Transactions])
```

**Total Account Balance**  
Sum of the account balance snapshot. The file has one balance per account, no history, so it does not respond to date/merchant slicers.
```dax
Total Account Balance = SUM(Accounts[balance])
```


## 2 Customer & Account

**Total Customers**  
Distinct customers in the Customers table (filtered only by Customer slicer).
```dax
Total Customers = DISTINCTCOUNT(Customers[customer_id])
```

**Total Accounts**  
Distinct accounts.
```dax
Total Accounts = DISTINCTCOUNT(Accounts[account_id])
```

**Active Accounts**  
Accounts with account_status = ACTIVE.
```dax
Active Accounts = CALCULATE(DISTINCTCOUNT(Accounts[account_id]), Accounts[account_status] = "ACTIVE")
```

**Inactive Accounts**  
Accounts with account_status = INACTIVE.
```dax
Inactive Accounts = CALCULATE(DISTINCTCOUNT(Accounts[account_id]), Accounts[account_status] = "INACTIVE")
```

**Transacting Customers**  
Customers with at least one transaction in the current filter context.
```dax
Transacting Customers = COUNTROWS(FILTER(Customers, NOT ISBLANK([Total Transactions])))
```

**Transactions per Customer**  
Transactions divided by ALL customers.
```dax
Transactions per Customer = DIVIDE([Total Transactions], [Total Customers])
```

**Transactions per Transacting Customer**  
Transactions divided by customers who actually transacted (more meaningful).
```dax
Transactions per Transacting Customer = DIVIDE([Total Transactions], [Transacting Customers])
```

**Customer Transaction Count**  
Alias: evaluates per customer when Customers[customer_name] is on the visual.
```dax
Customer Transaction Count = [Total Transactions]
```

**Customer Transaction Amount**  
Alias: evaluates per customer when a customer field is on the visual.
```dax
Customer Transaction Amount = [Total Transaction Amount]
```

**Customer Rank**  
Rank of customer by total amount among customers in the current slicer selection.
```dax
Customer Rank = IF(NOT ISBLANK([Total Transaction Amount]), RANKX(ALLSELECTED(Customers[customer_name]), [Total Transaction Amount], , DESC))
```

**Customer Amount (Top 10)**  
Returns BLANK beyond rank 10 so a bar chart shows only the top 10 without a TopN filter.
```dax
Customer Amount (Top 10) = IF([Customer Rank] <= 10, [Total Transaction Amount])
```


## 3 Merchant

**Total Merchants**  
Distinct merchants in the Merchants table.
```dax
Total Merchants = DISTINCTCOUNT(Merchants[merchant_id])
```

**Active Merchants**  
Merchants with at least one transaction in the current filter context.
```dax
Active Merchants = COUNTROWS(FILTER(Merchants, NOT ISBLANK([Total Transactions])))
```

**Merchant Transaction Count**  
Alias: per merchant when a merchant field is on the visual.
```dax
Merchant Transaction Count = [Total Transactions]
```

**Merchant Transaction Amount**  
Alias: per merchant when a merchant field is on the visual.
```dax
Merchant Transaction Amount = [Total Transaction Amount]
```

**Merchant Success Rate**  
Alias of Success Rate, evaluated per merchant.
```dax
Merchant Success Rate = [Success Rate]
```

**Merchant Failure Rate**  
Alias of Failure Rate, evaluated per merchant.
```dax
Merchant Failure Rate = [Failure Rate]
```

**Merchant Failure Rate (min 3 txns)**  
Failure rate only for merchants with 3+ transactions. Avoids a merchant with one failed transaction showing 100%.
```dax
Merchant Failure Rate (min 3 txns) = IF([Total Transactions] >= 3, [Failure Rate])
```

**Merchant Rank**  
Rank of merchant by total amount in the current selection.
```dax
Merchant Rank = IF(NOT ISBLANK([Total Transaction Amount]), RANKX(ALLSELECTED(Merchants[merchant_name]), [Total Transaction Amount], , DESC))
```

**Merchant Amount (Top 10)**  
BLANK beyond rank 10.
```dax
Merchant Amount (Top 10) = IF([Merchant Rank] <= 10, [Total Transaction Amount])
```

**Merchant Successful (Top 10)**  
Stacked-bar series, top 10 merchants by amount.
```dax
Merchant Successful (Top 10) = IF([Merchant Rank] <= 10, [Successful Transactions])
```

**Merchant Failed (Top 10)**  
Stacked-bar series, top 10 merchants by amount.
```dax
Merchant Failed (Top 10) = IF([Merchant Rank] <= 10, [Failed Transactions])
```

**Merchant Pending (Top 10)**  
Stacked-bar series, top 10 merchants by amount.
```dax
Merchant Pending (Top 10) = IF([Merchant Rank] <= 10, [Pending Transactions])
```


## 4 Risk

**High-Value Threshold**  
95th percentile of amount across ALL transactions, ignoring slicers so the threshold stays fixed while you explore. Change 0.95 to move the cut-off.
```dax
High-Value Threshold = CALCULATE(PERCENTILE.INC(Transactions[amount], 0.95), ALL(Transactions))
```

**High-Value Transaction Count**  
Transactions at or above the 95th-percentile amount. A potential risk indicator, not proof of fraud.
```dax
High-Value Transaction Count = VAR t = [High-Value Threshold] RETURN CALCULATE(COUNTROWS(Transactions), Transactions[amount] >= t)
```

**High-Value Transaction Amount**  
Total amount of high-value transactions.
```dax
High-Value Transaction Amount = VAR t = [High-Value Threshold] RETURN CALCULATE(SUM(Transactions[amount]), Transactions[amount] >= t)
```

**High-Value Amount**  
Row-level amount that is BLANK below the threshold. In a table it hides ordinary transactions (rows whose measures are all blank are dropped).
```dax
High-Value Amount = VAR t = [High-Value Threshold] VAR a = MAX(Transactions[amount]) RETURN IF(a >= t, a)
```

**Failed Transactions by Payment Method**  
Alias: use with payment_method on the axis.
```dax
Failed Transactions by Payment Method = [Failed Transactions]
```

**Failed Transaction Rate by Payment Method**  
Alias: use with payment_method on the axis.
```dax
Failed Transaction Rate by Payment Method = [Failure Rate]
```

**Failed Transaction Trend**  
Alias: use with Dates[Date] on the axis.
```dax
Failed Transaction Trend = [Failed Transactions]
```


## 5 Display

**Date Range Label**  
Header text; follows the Date slicer.
```dax
Date Range Label = "Data window: " & FORMAT(MIN(Dates[Date]), "dd MMM yyyy") & " - " & FORMAT(MAX(Dates[Date]), "dd MMM yyyy")
```

**Trend Title**  
Dynamic chart title.
```dax
Trend Title = "Transaction Trend (daily) - " & IF(ISFILTERED(Transactions[status]), "status: " & IF(HASONEVALUE(Transactions[status]), SELECTEDVALUE(Transactions[status]), "multiple selected"), "all statuses")
```

**Status Color**  
Hex colour per status for conditional formatting (Field value).
```dax
Status Color = SWITCH(SELECTEDVALUE(Transactions[status]), "SUCCESS", "#10B981", "FAILED", "#EF4444", "PENDING", "#6B7280", "#1F2937")
```


## Dates (calculated table)
```dax
Dates = ADDCOLUMNS(
CALENDAR(MIN(Transactions[transaction_date_only]), MAX(Transactions[transaction_date_only])),
"Year", YEAR([Date]),
"Month Number", MONTH([Date]),
"Month", FORMAT([Date], "MMM"),
"Month Year", FORMAT([Date], "MMM yyyy"),
"Month Year Sort", YEAR([Date]) * 100 + MONTH([Date]),
"Week Start", [Date] - WEEKDAY([Date], 3),
"Week Label", "Week of " & FORMAT([Date] - WEEKDAY([Date], 3), "dd MMM"),
"Day Name", FORMAT([Date], "ddd"),
"Day of Week", WEEKDAY([Date], 2)
)
```
