# 🏙️ Dubai Real Estate Price Analysis — Power BI Dashboard

An interactive **Power BI dashboard** that analyzes housing prices across Dubai's real estate market, helping investors, agents, and policymakers uncover actionable market insights from 50,000+ property listings.

---

## 📊 Dashboard Preview

![Dubai Real Estate Analysis Dashboard](Screenshot%202026-02-25%20154017.png)

---

## 📁 Project Structure

```
Dubai Real Estate Price Analysis/
├── housing_price_dataset.csv              # Raw dataset (50,000 property listings)
├── House Price In Dubai Dashboard.pbix    # Main Power BI dashboard file
├── Innovexis.pbix                         # Alternative Power BI report
├── Dubai Real Estate Price Analysis.pptx # Project presentation/summary
├── DUBAI House Price.docx                 # Problem statement & requirements
└── Screenshot 2026-02-25 154017.png      # Dashboard preview screenshot
```

---

## 📌 Problem Statement

The Dubai real estate market is dynamic and data-rich, yet insights are often scattered and hard to interpret. This project aims to:

- Understand **pricing patterns** across different property sizes, bedroom counts, and locations
- Identify which **neighborhoods** command the highest property values
- Segment properties into **Budget**, **Mid-Range**, and **High-End** categories
- Enable **interactive filtering** so stakeholders can explore the data on their own terms

---

## 🗂️ Dataset Overview

| Column | Description |
|---|---|
| `SquareFeet` | Property size in square feet |
| `Bedrooms` | Number of bedrooms (2–5) |
| `Bathrooms` | Number of bathrooms (1–3) |
| `Neighborhood` | Location type: Rural / Suburb / Urban |
| `YearBuilt` | Year the property was constructed |
| `Price` | Listing price (USD) |

### Engineered Features
| Column | Formula |
|---|---|
| `PricePerSqft` | `Price ÷ SquareFeet` |
| `PropertyAge` | `2025 − YearBuilt` |
| `ListingCategory` | Budget / Mid-Range / High-End (based on price percentile thresholds) |

**After data cleaning:** 49,978 rows retained (removed 22 rows with invalid prices)

---

## 📈 Dashboard Features

### KPI Cards (Top Row)
| Metric | Value |
|---|---|
| Total Listings | ~1,000 (filtered view) |
| Average Price | ₹307K |
| Average Size | 2,493 sqft |
| Highest Price | ₹445.34K |
| Avg Price per Sqft | 125.55 |

### Visualizations
- **Clustered Bar Chart** — Number of Listings by Bedrooms and Location
- **Bar Chart** — Average Property Price by Bedrooms
- **Bar Chart** — Average Property Price by Location (Urban / Rural / Suburb)
- **Treemap** — Total Listings by Location

### Interactive Slicers / Filters
- **Bedrooms** — filter by bedroom count
- **Location** — filter by neighborhood type (Urban / Rural / Suburb)
- **Listing Category** — filter by Budget / Mid-Range / High-End

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Dashboard creation & visualization |
| **Python (pandas)** | Data enrichment & preprocessing |
| **Microsoft Excel / CSV** | Raw data handling |
| **PowerPoint** | Summary presentation |
| **DAX** | Calculated measures & KPIs |

---

## 🔑 Key Insights

- **Suburb** properties have the **highest average listing price** at ~₹307K
- Properties with **4 bedrooms** represent the most common listing category
- The market is **evenly distributed** across Urban, Rural, and Suburban areas (~33% each)
- **High-End listings** make up approximately 33.5% of all property listings
- Newer properties (built post-2000) tend to command noticeably higher prices per sqft

---

## 🚀 How to Use

1. **Clone or download** this repository
2. Open **`House Price In Dubai Dashboard.pbix`** in [Power BI Desktop](https://powerbi.microsoft.com/desktop/)
3. If prompted, reconnect the data source to `housing_price_dataset.csv` in your local directory
4. Use the **slicers** on the left panel to filter by Bedrooms, Location, or Listing Category
5. Hover over any chart element to see detailed tooltips

> 💡 **Power BI Desktop is free to download** from the Microsoft website.

---

## 📋 Data Preparation Steps

1. **Load** `housing_price_dataset.csv` into Power BI / Python
2. **Remove** rows with zero or negative prices (data quality)
3. **Deduplicate** records
4. **Enrich** with calculated columns: `PricePerSqft`, `PropertyAge`, `ListingCategory`
5. **Verify** data integrity: no nulls, valid ranges, exactly 3 categories per categorical column

---

## 📂 Related Files

- 📊 [`House Price In Dubai Dashboard.pbix`](House%20Price%20In%20Dubai%20Dashboard.pbix) — Open this in Power BI Desktop
- 📄 [`DUBAI House Price.docx`](DUBAI%20House%20Price.docx) — Full problem statement
- 🎞️ [`Dubai Real Estate Price Analysis.pptx`](Dubai%20Real%20Estate%20Price%20Analysis.pptx) — Summary presentation

---

## 👤 Author

**Satwik Walke**
> Data Analyst | Power BI Developer

---

## 📄 License

This project is for educational and portfolio purposes.
