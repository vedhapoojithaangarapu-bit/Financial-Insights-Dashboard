# Power Query (M) - one query per table

Parameter `DataFolder` (text) points at the folder holding the four CSVs. Nothing is filtered out: no rows are removed in any query.

## Customers
```m
let
    Source = Csv.Document(File.Contents(DataFolder & "\customer.csv"), [Delimiter = ",", Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
    Promoted = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
    Typed = Table.TransformColumnTypes(Promoted, {{"customer_id", Int64.Type}, {"customer_name", type text}, {"email", type text}, {"city", type text}}),
    RegDate = Table.TransformColumnTypes(Typed, {{"registration_date", type date}}, "en-GB"),
    Cleaned = Table.TransformColumns(RegDate, {{"customer_name", each Text.Trim(_), type text}, {"city", each Text.Trim(_), type text}, {"email", each Text.Lower(Text.Trim(_)), type text}})
in
    Cleaned
```

## Accounts
```m
let
    Source = Csv.Document(File.Contents(DataFolder & "\Accounts.csv"), [Delimiter = ",", Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
    Promoted = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
    Typed = Table.TransformColumnTypes(Promoted, {{"account_id", Int64.Type}, {"customer_id", Int64.Type}, {"account_type", type text}, {"account_status", type text}, {"balance", Currency.Type}}, "en-US"),
    Cleaned = Table.TransformColumns(Typed, {{"account_type", each Text.Upper(Text.Trim(_)), type text}, {"account_status", each Text.Upper(Text.Trim(_)), type text}})
in
    Cleaned
```

## Merchants
```m
let
    Source = Csv.Document(File.Contents(DataFolder & "\Merchants.csv"), [Delimiter = ",", Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
    Promoted = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
    Typed = Table.TransformColumnTypes(Promoted, {{"merchant_id", Int64.Type}, {"merchant_name", type text}, {"merchant_category", type text}, {"city", type text}}),
    Cleaned = Table.TransformColumns(Typed, {{"merchant_name", each Text.Trim(_), type text}, {"merchant_category", each Text.Upper(Text.Trim(_)), type text}, {"city", each Text.Trim(_), type text}})
in
    Cleaned
```

## Transactions
```m
let
    Source = Csv.Document(File.Contents(DataFolder & "\Transactions.csv"), [Delimiter = ",", Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
    Promoted = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
    Typed = Table.TransformColumnTypes(Promoted, {{"transaction_id", Int64.Type}, {"account_id", Int64.Type}, {"merchant_id", Int64.Type}, {"transaction_date", type datetime}, {"amount", Currency.Type}, {"transaction_type", type text}, {"status", type text}, {"payment_method", type text}}, "en-US"),
    Standardised = Table.TransformColumns(Typed, {{"transaction_type", each Text.Upper(Text.Trim(_)), type text}, {"status", each Text.Upper(Text.Trim(_)), type text}, {"payment_method", each Text.Upper(Text.Trim(_)), type text}}),
    AddDate = Table.AddColumn(Standardised, "transaction_date_only", each DateTime.Date([transaction_date]), type date),
    AddBand = Table.AddColumn(AddDate, "Amount Band", each if [amount] < 1000 then "1. Under 1K" else if [amount] < 5000 then "2. 1K - 5K" else if [amount] < 10000 then "3. 5K - 10K" else if [amount] < 25000 then "4. 10K - 25K" else if [amount] < 50000 then "5. 25K - 50K" else "6. 50K and above", type text),
    AddBandOrder = Table.AddColumn(AddBand, "Amount Band Order", each if [amount] < 1000 then 1 else if [amount] < 5000 then 2 else if [amount] < 10000 then 3 else if [amount] < 25000 then 4 else if [amount] < 50000 then 5 else 6, Int64.Type)
in
    AddBandOrder
```
