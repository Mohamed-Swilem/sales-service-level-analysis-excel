# Sales & Service-Level Analysis

![Sales & Service-Level Analysis - project cover](images/project-cover.svg)

An Excel project by **Mohamed Swilam** examining sales-related records by customer segment, country, product category, and order/delivery dates.

[Download the workbook](Excel%20Project2.xlsx) · [Analytics portfolio](https://github.com/Mohamed-Swilem/data-analytics-portfolio)

## Analytical question

How do order quantities, profit, and service levels vary across the supplied sales segments?

## Workbook structure

| Sheet | Purpose |
|---|---|
| `Data` | 10,000 data rows beneath the header, with 13 fields |
| `Pivot` | Aggregations including summed quantity and average service level |
| `Dashboard` | Dashboard presentation sheet |

The source fields include Customer ID, Client Segment, Country, Product ID, Product Category, Purchasing Price, Order ID, Order Date, Delivery Date, Service Level, Quantity, Planned Sales Price, and Profit.

## How to inspect

Open the workbook in desktop Excel. Inspect the data grain, PivotTable filters, dashboard objects, and the definition of Service Level before interpreting comparisons. A data row should not automatically be treated as a distinct order; Order ID may repeat.

## Scope

Workbook structure and field names were reviewed. Numeric business results, formula calculations, and dashboard rendering were not independently recomputed. Currency, service-level definition, and source attribution should be documented. A full static export is pending. The original workbook is preserved without modification.

## Project structure

![Project structure](images/project-structure.svg)

Workbook structure diagram based on sheet names and inspected source fields.
