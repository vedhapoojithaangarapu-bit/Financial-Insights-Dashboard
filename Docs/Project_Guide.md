# Financial Risk Analysis - Power BI Project Guide

## 0. What is in this folder (and what is not)

| Item | Status |
|---|---|
| `FinancialRiskAnalysis.pbip` + `.SemanticModel` (TMDL) + `.Report` (PBIR) | **Generated.** Every report JSON file was validated against Microsoft's published schemas (0 errors) and every field/measure used by the 66 visuals was cross-checked against the model (0 missing). |
| `.pbix` | **Not generated.** PBIX is a proprietary binary package that only Power BI Desktop writes. Open the PBIP, then `File > Save as > .pbix` to get one. |
| Opened in Power BI Desktop | **Not tested.** No Desktop runtime was available while building. If Desktop reports an error on open, send me the exact message and I will fix the file. |
| Reset-filters button, drill-through pages, tooltip pages | **Need ~5 minutes of manual setup** (section 7). Hand-writing bookmarks and drill-through pages was too risky for file validity, and you asked for exactly three pages. |

## 1. Open it
1. Power BI Desktop (current release) > `File > Options > Preview features`: enable **Power BI Project (.pbip) save option**, **Store semantic model using TMDL format**, **Store reports using enhanced metadata format (PBIR)**. Restart.
2. Copy this whole folder somewhere, e.g. `C:\FinancialRiskAnalysis` (then the default data path already works).
   Otherwise open `FinancialRiskAnalysis.SemanticModel/definition/expressions.tmdl` in a text editor and change the `DataFolder` path to the `Data` folder.
3. Double-click `FinancialRiskAnalysis.pbip`. Click **Refresh** once (the model ships without cached data).
4. `File > Save as` to produce a `.pbix` if you want one.

## 2. Dataset inspection (Phase 1)

| File | Rows x Cols | Primary key | Foreign keys | Missing | Duplicate rows/IDs |
|---|---|---|---|---|---|
| Transactions.csv | 50 x 8 | transaction_id | account_id, merchant_id | 0 | 0 |
| Accounts.csv | 52 x 5 | account_id | customer_id | 0 | 0 |
| customer.csv | 50 x 5 | customer_id | - | 0 | 0 |
| Merchants.csv | 48 x 4 | merchant_id | - | 0 | 0 |

Columns and meaning:
- **Transactions**: transaction_id (int), account_id (int), merchant_id (int), transaction_date (`yyyy-MM-dd HH:mm:ss`, 1 Nov - 24 Nov 2026), amount (250 to 85,000, no zero/negative), transaction_type (`DEBIT` 48, `CREDIT` 2), status (`SUCCESS` 37, `FAILED` 9, `PENDING` 4), payment_method (`UPI` 25, `CARD` 17, `NET_BANKING` 8).
- **Accounts**: account_id, customer_id, account_type (`SAVINGS` 32, `CURRENT` 20), account_status (`ACTIVE` 48, `INACTIVE` 4), balance (10,000 to 210,000; one snapshot per account, no history).
- **customer**: customer_id, customer_name, email, city, registration_date (`dd-MM-yyyy`, so parsed with the en-GB culture).
- **Merchants**: merchant_id, merchant_name, merchant_category (10 values), city.

Integrity checks: 0 orphan account_id in Transactions, 0 orphan merchant_id, 0 orphan customer_id in Accounts. Customers 1 and 3 own two accounts each. Only 12 of 52 accounts and 28 of 48 merchants have transactions (that is valid, not an error). Currency is not stated in any file, so no currency symbol is used.

**KPIs the data cannot support**: there is no fraud label, no transaction-level balance, no merchant risk score, no pending-age field and only one month of data. So there is no "fraud rate", and "monthly" charts collapse to a single month (see section 8).

## 3. Cleaning log (Phase 2)
Power Query code: `Docs/PowerQuery_M.md`. **No rows are removed or filtered.** Transformations only: set types (dates to date/datetime, money to Currency/fixed decimal, IDs to whole number); trim text; upper-case `status`, `transaction_type`, `payment_method`, `account_type`, `account_status`, `merchant_category` (already consistent in the source); lower-case emails; add `transaction_date_only` (relationship key), `Amount Band` and `Amount Band Order` (for the histogram).

## 4. Data model (Phase 3)

| # | From (many) | To (one) | Cardinality | Cross-filter | Active |
|---|---|---|---|---|---|
| 1 | Accounts[customer_id] | Customers[customer_id] | Many-to-one | Single (Customers to Accounts) | Yes |
| 2 | Transactions[account_id] | Accounts[account_id] | Many-to-one | Single | Yes |
| 3 | Transactions[merchant_id] | Merchants[merchant_id] | Many-to-one | Single | Yes |
| 4 | Transactions[transaction_date_only] | Dates[Date] | Many-to-one | Single | Yes |

Chain: Customers to Accounts to Transactions, Merchants to Transactions, Dates to Transactions. `Dates` is a calculated table (min to max transaction date, marked as date table). `_Measures` holds all measures in display folders. All amount sums come from the single fact table, so amounts cannot be double-counted. Because filters flow one way, **Total Account Balance, Total Accounts and Total Customers do not react to Date/Merchant/Status slicers** (the balance file has no dates); they do react to Customer and Account type.

## 5. DAX (Phase 4)
All 47 measures with a one-line explanation are in `Docs/DAX_Measures.md` (and as descriptions inside the model). Key logic:
- Status is never merged: Success Rate = Successful / Total, so **pending counts as neither success nor failure**. Completed Transaction Failure Rate = Failed / (Failed + Successful) excludes pending.
- Total Transaction Amount is the sum of all statuses. Successful/Failed/Pending Amount are separate measures.
- **High-value threshold** = 95th percentile of `amount` across all 50 transactions (`PERCENTILE.INC`, ignores slicers so it stays fixed) = about **50,500**, which flags 3 transactions: 85,000, 75,000, 55,000. Change `0.95` in `High-Value Threshold` to move it. These are labelled *Requiring Review*; nothing is called fraud.
- Top-10 charts use rank measures that return BLANK beyond rank 10, so no TopN filter is needed. Only 10 customers have transactions, so the customer chart shows all 10.
- `Merchant Failure Rate (min 3 txns)` hides merchants with fewer than 3 transactions (otherwise a single failed order shows 100%). 8 merchants qualify.

## 6. Pages and visuals (Phase 5, 6, 9)
Canvas 1280 x 720. Header band (navy) with title, page name, date-range text and three navigation buttons. Colours: success `#10B981`, failed `#EF4444`, pending/neutral `#6B7280`, bars `#2563EB`, page `#F3F6FA`. Theme file: `Theme/FRA_Theme.json` (also registered inside the report). Cards and charts have white rounded containers with a shadow.


### Page 1 - Financial Overview

| Visual | Type | Axis / Category | Values | Tooltip fields | Sort |
|---|---|---|---|---|---|
| KPI | card | | Date Range Label | | |
| Slicer: Date range | slicer (Between) | Dates.Date | | | sync group `Date` |
| Slicer: Payment method | slicer (Dropdown) | Transactions.payment_method | | | sync group `PayMethod` |
| Slicer: Transaction status | slicer (Dropdown) | Transactions.status | | | sync group `Status` |
| Slicer: Transaction type | slicer (Dropdown) | Transactions.transaction_type | | | sync group `TxnType` |
| Slicer: Merchant category | slicer (Dropdown) | Merchants.merchant_category | | | sync group `MerchCat` |
| KPI | card | | Total Transactions | | |
| KPI | card | | Total Transaction Amount | | |
| KPI | card | | Successful Transactions | | |
| KPI | card | | Failed Transactions | | |
| KPI | card | | Success Rate | | |
| dynamic: Trend Title | lineChart | Date | Total Transactions | Total Transaction Amount, Failure Rate |  |
| Transaction Amount by Week (data covers one month) | clusteredColumnChart | Week Label | Total Transaction Amount | Total Transactions, Failure Rate |  |
| Transaction Status Distribution | donutChart | status | Total Transactions | Total Transaction Amount |  |
| Transaction Type Analysis | clusteredBarChart | transaction_type | Total Transactions | Total Transaction Amount | Total Transactions desc |
| Payment Method Distribution | clusteredBarChart | payment_method | Total Transactions | Total Transaction Amount, Failure Rate | Total Transactions desc |

### Page 2 - Customer, Account & Merchant Analysis

| Visual | Type | Axis / Category | Values | Tooltip fields | Sort |
|---|---|---|---|---|---|
| KPI | card | | Date Range Label | | |
| Slicer: Date range | slicer (Between) | Dates.Date | | | sync group `Date` |
| Slicer: Customer | slicer (Dropdown) | Customers.customer_name | | | sync group `Customer` |
| Slicer: Account type | slicer (Dropdown) | Accounts.account_type | | | sync group `AcctType` |
| Slicer: Merchant | slicer (Dropdown) | Merchants.merchant_name | | | sync group `Merchant` |
| Slicer: Merchant category | slicer (Dropdown) | Merchants.merchant_category | | | sync group `MerchCat` |
| KPI | card | | Total Customers | | |
| KPI | card | | Total Accounts | | |
| KPI | card | | Active Accounts | | |
| KPI | card | | Total Merchants | | |
| Top 10 Customers by Transaction Amount | clusteredBarChart | customer_name | Customer Amount (Top 10) | Total Transactions, Failure Rate | Customer Amount (Top 10) desc |
| Top 10 Merchants by Transaction Amount | clusteredBarChart | merchant_name | Merchant Amount (Top 10) | Total Transactions, Failure Rate | Merchant Amount (Top 10) desc |
| Customer Activity | table | | customer_name (as Customer), Customer Transaction Count (as Txns), Customer Transaction Amount, Successful Transactions (as Success), Failed Transactions (as Failed) | | Customer Transaction Amount desc |
| Transactions by Account Type | clusteredColumnChart | account_type | Total Transactions | Total Transaction Amount |  |
| Merchant Transaction Status (Top 10) | stackedBarChart | merchant_name | Merchant Successful (Top 10), Merchant Failed (Top 10), Merchant Pending (Top 10) |  | Merchant Amount (Top 10) desc |
| Account Balance by Account Type | clusteredBarChart | account_type | Total Account Balance | Active Accounts, Inactive Accounts |  |

### Page 3 - Transaction Risk & Insights

| Visual | Type | Axis / Category | Values | Tooltip fields | Sort |
|---|---|---|---|---|---|
| KPI | card | | Date Range Label | | |
| Slicer: Date range | slicer (Between) | Dates.Date | | | sync group `Date` |
| Slicer: Payment method | slicer (Dropdown) | Transactions.payment_method | | | sync group `PayMethod` |
| Slicer: Transaction status | slicer (Dropdown) | Transactions.status | | | sync group `Status` |
| Slicer: Merchant | slicer (Dropdown) | Merchants.merchant_name | | | sync group `Merchant` |
| Slicer: Merchant category | slicer (Dropdown) | Merchants.merchant_category | | | sync group `MerchCat` |
| KPI | card | | Failure Rate | | |
| KPI | card | | Failed Transaction Amount | | |
| KPI | card | | Average Transaction Amount | | |
| KPI | card | | High-Value Transaction Count (as High-Value Transactions (95th pct)) | | |
| Failed Transactions by Payment Method | clusteredBarChart | payment_method | Failed Transactions by Payment Method | Failed Transaction Rate by Payment Method, Total Transactions | Failed Transactions by Payment Method desc |
| Failed Transaction Trend (daily) | lineChart | Date | Failed Transaction Trend | Failed Transaction Amount, Total Transactions |  |
| Failure Rate by Merchant (merchants with 3+ transactions) | clusteredBarChart | merchant_name | Merchant Failure Rate (min 3 txns) | Total Transactions, Failed Transactions | Merchant Failure Rate (min 3 txns) desc |
| Transaction Amount Distribution (count by amount band) | clusteredColumnChart | Amount Band | Total Transactions | Total Transaction Amount |  |
| High-Value Transactions - Requiring Review (>= 95th percentile) | table | | transaction_id (as Transaction ID), transaction_date (as Date), High-Value Amount, merchant_name (as Merchant), payment_method (as Payment), transaction_type (as Type), status (as Status) | | High-Value Amount desc |
| Status by Merchant Category | stackedBarChart | merchant_category | Successful Transactions, Failed Transactions, Pending Transactions |  |  |

Notes: the **Monthly** trend and **Amount by Month** visuals are drawn by **day** and **week** instead, because all 50 transactions fall in November 2026 (a monthly axis would be one point). The `Dates` table already has `Month Year`; swap the axis when more months are loaded. Pages are *Financial Overview*, *Customer, Account & Merchant Analysis*, *Transaction Risk & Insights*.

## 7. Interactivity setup (Phase 7)
- **Slicers**: Date range (between), Payment method, Transaction status, Transaction type, Merchant, Customer, Account type, Merchant category. Same-named slicers are in a sync group, so a choice follows you across pages.
- **Edit interactions** (so totals never mislead): select a slicer, `Format > Edit interactions`. Keep the default filter behaviour for charts. If you want a chart to ignore a slicer, set that icon to "none".
- **Reset filters button** (red, top right of each page; currently has no action): `View > Bookmarks`, clear every slicer, `Add` a bookmark named "Reset", turn **off** "Current page" scope only if you want it to reset all pages, then select the button, `Format > Action`, Type = Bookmark, choose "Reset". Repeat the button action on pages 2 and 3.
- **Drill-through to customer**: add a page "Customer Details" (hide it), drag `Customers[customer_name]` into *Drill through*, add cards (Total Transactions, Total Transaction Amount, Failed Transactions) and a table of transactions. Right-click a bar or a table row on page 2 to use it. **Merchant**: same with `Merchants[merchant_name]`. (Not pre-built because you asked for exactly three pages.)
- **Report-page tooltips**: optional; every chart already has a Tooltips field well filled (amount, failure rate, counts).
- **Conditional formatting**: the status column of the High-Value table is coloured by the `Status Color` measure (field value). To colour the Failure Rate KPI, `Format > Callout value > fx` and base it on `Failure Rate`.
- **Dynamic title**: the page 1 trend chart title uses `Trend Title` and reacts to the Status slicer.

## 8. Business insights (Phase 8) - from your data only
"Fact" = calculated directly. "Hypothesis" = possible explanation the data cannot confirm. All figures: 50 transactions, 455,848 total, 1-24 Nov 2026.

| # | Observation (fact) | Metric | Visual | Interpretation | Action |
|---|---|---|---|---|---|
| 1 | Value is concentrated in few customers. | Arjun Kumar = 179,450 (39.4%); top 3 customers = 63.0%. | P2 Top 10 Customers | Exposure to a few accounts. Hypothesis: his 85k/75k pending items drive this. | Monitor high-exposure customers; add per-customer limits review. |
| 2 | Most customers and accounts are idle. | Only 10 of 50 customers and 12 of 52 accounts transacted. | P2 KPI cards, Customer Activity | Sample covers a small active base. | Treat rates as indicative; confirm with a larger extract. |
| 3 | UPI carries half the volume but almost all failures. | UPI 25 txns, 8 failed (32%); Card 1 of 17 (5.9%); Net banking 0 of 8. | P3 Failed by Payment Method | UPI is the main reliability problem in this data. | Investigate UPI failure reasons (needs a failure-code field). |
| 4 | Net banking is large-ticket. | 8 txns = 236,000 (51.8% of value); average 29,500 vs UPI 1,558. | P1 Payment Method | Few transactions carry half the value. | Apply stronger checks to large net-banking transfers. |
| 5 | Pending value is large and concentrated. | 4 pending = 162,650 (35.7% of value); two items (85,000 and 75,000) are 98.4% of it. The 7 Nov 75,000 item is still pending at the end of the data (17 days). | P1 Status donut, P3 High-Value table | Fact: biggest transactions are unresolved. Hypothesis: they are stuck, not just delayed. | Review aged pending items first. |
| 6 | One account fails repeatedly. | Account 106 (Ananya Das): 5 of 6 transactions failed. On 8 Nov, three UPI attempts failed within 6 minutes (13:00, 13:03, 13:06) at Amazon, Flipkart, Swiggy. | P2 Customer Activity | Potential risk indicator (rapid retries). Hypothesis: limits or credential problems; the file cannot say. | Transaction requiring review; check the failure reason. |
| 7 | Savings accounts hold all the failures. | Savings: 35 txns, 9 failed; Current: 15 txns, 0 failed, 57.7% of value. | P2 Transactions by Account Type | Overlaps with UPI use, so account type is not proven to be the cause. | Cross-check account type against payment method. |
| 8 | The busiest merchant has the weakest outcomes. | Amazon: 6 txns, 82,100; 2 success, 2 failed, 2 pending (33% success). Top 3 merchants by amount = 50.3%. | P2 Merchant Status, P3 Failure Rate by Merchant | Merchant concentration plus poor completion. | Review the integration/route for Amazon payments. |
| 9 | Shopping and electronics dominate. | Electronics 5 txns = 202,000 (44.3%). Shopping 13 txns, 4 failed + 2 pending (31% failed). | P3 Status by Merchant Category | Risk sits in high-ticket and online categories. | Prioritise monitoring of these categories. |
| 10 | Amounts are heavily skewed. | Median 1,800 vs mean 9,117; 72% of transactions are under 5,000; the top 3 (>= 50,500) = 47.2% of value. | P3 Amount Distribution | Averages mislead; use median/percentiles. | Keep the 95th-percentile review rule. |
| 11 | Failures cluster in time. | 8 Nov had 4 txns, 3 failed (a third of all failures); value spikes on 7 Nov (75,600), 13 Nov (60,000), 22-23 Nov (55,299 / 88,500). | P1 Trend, P3 Failed Trend | Hypothesis: a UPI disruption or one customer's retries (see #6). | Add an alert for >2 failures in 10 minutes per account. |
| 12 | A failed attempt on an inactive account. | Transaction 1034 (750, UPI, 16 Nov) failed on account 112, status INACTIVE. | Account Type / Status slicers | Transaction requiring review: why was an inactive account used? | Block or flag transactions on inactive accounts. |
| 13 | Credits are almost absent. | 2 CREDIT txns (8,500) vs 48 DEBIT. | P1 Transaction Type | Inflows cannot be analysed from this file. | Request fuller credit data if needed. |
| 14 | Only 60% of value succeeded. | Successful 273,198 (59.9%); failed 20,000 (4.4%); pending 162,650 (35.7%). Count success rate 74.0%, failure rate 18.0%, completed-failure rate 19.6%. | P1 KPI cards | Count and value tell different stories because pending is large. | Report both count and value rates. |

## 9. Validation checklist (expected values with no slicers)
Total Transactions 50 | Total Transaction Amount 455,848 | Successful 37 / 273,198 | Failed 9 / 20,000 | Pending 4 / 162,650 | Success Rate 74.0% | Failure Rate 18.0% | Completed Failure Rate 19.6% | Average Amount 9,116.96 (shown 9,117) | Total Customers 50 | Total Accounts 52 | Active 48 | Inactive 4 | Total Merchants 48 | Active Merchants 28 | Transacting Customers 10 | Total Account Balance 4,358,000 (Savings 1,785,000, Current 2,573,000) | High-Value Threshold about 50,500 | High-Value Count 3 (amount 215,000).
Also check: the three page buttons navigate; Customer slicer on page 2 changes the Customer Activity table; Payment method = UPI shows 25 transactions; Status slicer changes page 1 donut and page 3 charts; all KPI cards respond to Date range; the Customer Activity table shows 10 customers.

## 10. Known limitations
- Untested in Power BI Desktop; schema-validated only. TMDL files were written by hand (no TMDL validator available here).
- Date axis charts treat Dates[Date] as a continuous date axis; if labels look crowded, set X-axis type to Categorical.
- Status colours on the donut/stacked charts are set explicitly; if a new status value is loaded it will get a default colour.
