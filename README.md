# Automated-Monthly-Variance-Analysis

An automated monthly variance analysis tool built in **Microsoft Excel with Power Query**. The workbook ingests raw budget, orders, and product data, transforms and joins them into a single consolidated table, and outputs a dynamic variance analysis across product categories and time periods.

---

## 🗂️ Project Structure

• Budget Sheet - 3-Year Sales Budget (2024–2025) by product sub-category and month

• Variance Sheet - Automated variance output (Budget vs. Actual Orders)

• Power Query (backend) - ETL logic transforming and merging Budget, Orders & Products tables


### Data Sources (Power Query Tables)

| Table | Description |
|---|---|
| `Budget` | Monthly sales targets by product category and sub-category (Jan 2024 – Dec 2025) |
| `Orders` | Actual sales order data |
| `Products` | Product master data (categories, sub-categories) |

### Power Query ETL Pipeline

1. **Load** — Three source tables are loaded into Power Query: `Budget`, `Orders`, and `Products`
2. **Transform** — Each table is cleaned and shaped (data types, column renaming, unpivoting budget months)
3. **Merge** — Orders are joined to Products to bring in category/sub-category hierarchy, then merged with the Budget table on `[Product Sub-Category, Year-Month]`
4. **Output** — A single consolidated table is loaded back into Excel as the foundation for the Variance sheet

### Variance Calculation

```
Variance = Order Value − Budget Value
```

- **Positive variance** → Favorable (actual sales exceeded budget)
- **Negative variance** → Unfavorable (actual sales below budget)


## 📐 Dataset Overview


| Attribute | Detail |
|---|---|
| Period covered | January 2024 – December 2025 |
| Product categories | Furniture, Office Supplies |
| Product sub-categories | 13 (Bookcases, Chairs, Tables, Appliances, Paper, etc.) |
| Total variance records | 312 |
| Favorable variances | 127 records (+$397,833 total) |
| Unfavorable variances | 185 records (−$682,878 total) |
| **Net variance** | **−$285,045** |


## 💡 Key Features

- **Single-click refresh** — all transformations re-run automatically when source data is updated
- **Scalable** — add new months, categories, or products to source tables and the model updates
- **No VBA/macros** — built entirely with Power Query (M language) for transparency and maintainability
- **Clean output table** — structured variance table ready for pivot tables, charts, or further analysis


## 🛠️ Built With

- **Microsoft Excel** — workbook and output layer
- **Power Query** — data transformation and merging
