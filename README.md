# Customer Sales Analysis | Power BI

A Power BI report on e-commerce sales across Bangladesh (January 2014 to January 2021): data cleaning in Power Query, a star schema, and DAX measures.

![Sales overview](/Year%20wise.png)

## Business problem
Management needs to know how sales are trending, where they come from, how customers pay and which products matter most.

## Data model
Star schema with one fact table of 1,000,000 rows (Import mode).

```mermaid
erDiagram
    customer_dim ||--o{ fact_table : coustomer_key
    item_dim ||--o{ fact_table : item_key
    store_dim ||--o{ fact_table : store_key
    time_dim ||--o{ fact_table : time_key
    Trans_dim ||--o{ fact_table : payment_key
```

## Business questions and solutions

| Business question | Finding | Recommended action |
|---|---|---|
| How big is the business? | Total sales of 105.4M from 6.0M units and about 9.2K customers. | Use these as the baseline KPIs. |
| Are sales growing? | Sales stayed close to 15M a year from 2015 to 2020. | Growth needs new action, such as campaigns, new products or new areas. |
| Where do sales come from? | Dhaka division gives 38.7% and Chittagong 18.8%. Sylhet is lowest at 5.2%. | Protect Dhaka and Chittagong; test campaigns in smaller divisions. |
| How do customers pay? | Card 89.7%, mobile 7.7%, cash 2.6% of sales value. | Keep card payment reliable and test offers for mobile payment. |
| Which categories lead? | Energy/protein drinks (10.2%) and healthy food (9.8%) are the largest. | Keep these well stocked. |
| Does one product dominate? | No. The top item, Red Bull 12oz, is only 1.2% of sales. | Manage the range by category rather than relying on single items. |

2014 starts on 20 January and 2021 has January data only, so neither is a full year. The recommendations are suggestions and have not been tested.

## Report pages
**Sales overview:** revenue, quantity, average unit price, year-on-year indicators, monthly trend and geography.

**Customer and product insights:** customer KPIs, order buckets, product detail and location-wise sales.

![Customer and product insights](screenshots/02_customer_product_insights.png)

## What I did
- Trimmed, cleaned and type-converted six CSV files in Power Query.
- Built the relationships between the fact and dimension tables.
- Wrote DAX for KPIs, year-on-year comparison and conditional colours ([measures](/dax_measures.dax)).

## Repository structure
```
├── README.md
├── powerbi/        report file, DAX measures, Power Query code
└── screenshots/    report pages
```

## How to open
Open the `.pbix` file in `powerbi/` with Power BI Desktop. To refresh the data, point the queries to your own folder of CSV files.

## Tools
Power BI Desktop · Power Query (M) · DAX
