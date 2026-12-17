# AdventureWorks | Power BI Relational Data Modeling

**Power BI Desktop · Power Query · Excel · Business Intelligence**

Design a reusable sales data model using transaction facts and descriptive dimension tables to support consistent reporting and future DAX measures.

[Open the PBIX](DataModeling.pbix) · [View model screenshot](Model_view.png)

![Original Power BI relationship model](Model_view.png)

## Model scope

| Table | Role | Source records |
|---|---|---:|
| FactInternetSales | Sales fact | 1,000 |
| DimCustomer | Customer | 157 |
| DimProduct | Product | 606 |
| DimDate | Calendar | 2,191 |
| DimCurrency | Currency | 105 |
| DimPromotion | Promotion | 16 |
| DimSalesTerritory | Sales geography | 11 |
| DimProductCategory | Product category | 4 |
| DimProductSubcategory | Product subcategory | 37 |

The model combines nine tables from two Excel datasets. The fact table contains sales records; dimension keys support analysis by customer, product, date, promotion and geography. Exact relationship properties are available in the model view; validate grain and key uniqueness prior to using measures.

## Modeling approach

1. Import the source tables and review structure in Power Query.
2. Identify fact and dimension tables and verify join keys.
3. Configure model relationships, cardinality and filter direction.
4. Inspect the resulting model view for paths and ambiguous relationships.
5. Build future KPI measures against the appropriate fact grain.

## Business application

| Reporting question | Model area |
|---|---|
| How do sales change by month? | FactInternetSales and DimDate |
| Which products and categories drive sales? | DimProduct, DimProductCategory and DimProductSubcategory |
| Which sales territories perform best? | DimSalesTerritory |
| What purchasing patterns differ by customer? | DimCustomer |
| How are promotions associated with sales? | DimPromotion |

These are supported analysis opportunities, not completed DAX report results.

## Reproduce

Open `DataModeling.pbix` in Power BI Desktop; correct source paths if needed, refresh with authorized source files, and inspect Model View. The original project files are preserved. Keep customer-level personal information private.

Related report: [AdventureWorks SQL-connected sales dashboard](https://github.com/maheshmk30061999-ai/adventureworks-powerbi-dashboard).

**Author:** [Mahesh S](https://github.com/maheshmk30061999-ai)
