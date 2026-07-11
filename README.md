📱 Smartphone Sales Analysis — Power BI

An interactive Power BI dashboard analyzing 3,800+ smartphone sales transactions to uncover revenue drivers by brand, city, and payment method.


📌 Problem Statement

A smartphone retail business had raw transaction-level sales data (brand, model, city, payment method, ratings, price) sitting unused in a flat table. Leadership had no easy way to answer basic but important questions:


Which cities and brands are actually driving revenue — and which are dead weight?
Are customers shifting toward digital payments, or still relying on cash?
How is revenue trending over time, and which products carry the best customer satisfaction?


Without a dashboard, answering these required manually filtering spreadsheets every time a question came up — slow, error-prone, and impossible to share with non-technical stakeholders.

✅ Solution

Built a single-page, interactive Power BI dashboard on top of the Smartphone_Sales_Data table:


Data modeling: Created a custom Date hierarchy (Year → Month → Day) using DAX for time-intelligence and trend slicing.
KPI cards: Total Sales, Units Sold, Total Transactions, and Average Customer Rating surfaced at a glance.
Breakdowns: Visuals sliced revenue by Brand, City, Mobile Model, and Payment Method, all cross-filterable.
Self-serve filtering: Slicers let any stakeholder drill into a specific city, brand, or time period without touching the underlying data.


This turned a static transaction log into a live, explorable dashboard that answers "where is our revenue coming from" in a few clicks instead of a manual spreadsheet exercise.

🗂️ Dataset

FieldDescriptionTransaction ID, Date, Day NameTransaction identifiers and timingBrand, Mobile ModelProduct dimension (Apple, Samsung, OnePlus, Vivo, Xiaomi)Units Sold, Price Per UnitVolume and pricingCityLocation dimensionPayment MethodUPI, Debit Card, Credit Card, CashCustomer Ratings1–5 satisfaction score

Scale: 3,835 transactions · Oct 2021 – Oct 2024

📊 Key Insights


Revenue is concentrated: the top 5 cities (led by Delhi and Mumbai) generate ~55% of total revenue.
Digital payments dominate: UPI, Debit Card, and Credit Card together make up ~76% of transactions, with cash at ~24%.
Brand competition is tight: Apple, Samsung, and OnePlus each contribute roughly similar revenue shares — no single brand dominates.
Average customer rating: ~3.7 / 5 across all transactions.


🛠️ Tools Used

Power BI Desktop · DAX · Power Query · Data Modeling

📁 File

Smartphone_Sales_Analysis.pbix — open in Power BI Desktop to explore.


