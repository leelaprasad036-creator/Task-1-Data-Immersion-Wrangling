# Superstore Sales Dataset Data Dictionary

| Column Name   | Meaning                                   | Data Type   | Business Relevance                        |
|:--------------|:------------------------------------------|:------------|:------------------------------------------|
| Order ID      | Unique identifier for each customer order | Object      | Tracks and manages orders                 |
| Order Date    | Date when the order was placed            | Datetime    | Analyzes sales trends                     |
| Ship Date     | Date when the product was shipped         | Datetime    | Measures delivery efficiency              |
| Ship Mode     | Shipping method selected by customer      | Category    | Studies shipping preferences              |
| Customer ID   | Unique identifier for each customer       | Object      | Supports customer analysis                |
| Customer Name | Name of the customer                      | Object      | Identifies valuable customers             |
| Segment       | Type of customer segment                  | Category    | Supports marketing strategies             |
| Country       | Customer country                          | Object      | Analyzes international sales              |
| City          | Customer city                             | Object      | Identifies strong sales locations         |
| State         | Customer state                            | Object      | Supports regional analysis                |
| Postal Code   | Postal or ZIP code                        | Integer     | Useful for geographic mapping             |
| Region        | Sales region                              | Category    | Compares regional performance             |
| Product ID    | Unique identifier for each product        | Object      | Tracks products and inventory             |
| Category      | Main product category                     | Category    | Category-wise sales analysis              |
| Sub-Category  | Detailed product classification           | Category    | Identifies best-performing product groups |
| Product Name  | Name of the product                       | Object      | Analyzes product performance              |
| Sales         | Revenue generated from sales              | Float       | Measures company revenue                  |
| Quantity      | Number of units sold                      | Integer     | Tracks product demand                     |
| Discount      | Discount applied to order                 | Float       | Evaluates discount strategies             |
| Profit        | Profit earned from sales                  | Float       | Measures profitability                    |
| Profit Margin | Profit percentage relative to sales       | Float       | Evaluates operational efficiency          |
| Year          | Year extracted from order date            | Integer     | Yearly trend analysis                     |
| Month         | Month extracted from order date           | Integer     | Seasonal sales analysis                   |
| Day           | Day extracted from order date             | Integer     | Daily sales monitoring                    |