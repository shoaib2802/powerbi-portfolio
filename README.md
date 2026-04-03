# 📊 Power BI Portfolio by Shoaib Ahmed

> A professional Sales & Revenue analytics dashboard built with Power BI Desktop — showcasing data modelling, DAX, and visual storytelling skills.

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0078D4?style=for-the-badge)
![CSV](https://img.shields.io/badge/Data-CSV-green?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

---

## 📸 Dashboard Preview

> *(Replace with actual screenshots after building in Power BI Desktop)*

| Executive Summary | Sales Performance |
|:-:|:-:|
| ![Page 1](screenshots/page1_executive_summary.png) | ![Page 2](screenshots/page2_sales_performance.png) |

| Product Analysis | Regional Deep Dive |
|:-:|:-:|
| ![Page 3](screenshots/page3_product_analysis.png) | ![Page 4](screenshots/page4_regional.png) |

---

## 🗂️ Project Structure

```
powerbi-portfolio/
│
├── data/
│   ├── sales_data.csv          # 120 rows of India-region sales transactions (2023)
│   └── sales_targets.csv       # Monthly revenue & profit targets by region + category
│
├── dax/
│   └── measures.dax            # All DAX measures (copy-paste ready for Power BI)
│
├── docs/
│   └── report_design_spec.md   # Full visual layout spec for all 6 report pages
│
├── screenshots/                # Add your report screenshots here
│
└── README.md
```

---

## ✨ Features

- **6-page interactive report** — Executive Summary, Sales Performance, Product Analysis, Regional Deep Dive, Customer Insights, Target Tracker
- **30+ DAX measures** — time intelligence (YTD, MTD, MoM, YoY), KPIs, ranking, conditional logic
- **Target vs Actuals** — gauge charts with traffic-light status indicators
- **Dynamic slicers** — filter by Year, Month, Region, Category, Customer Segment
- **Drill-through pages** — click any product or customer to see detailed tooltip
- **Bookmarks** — preset views for quick navigation
- **Dark theme** — professional dark navy design with electric blue accents

---

## 🚀 Getting Started

### Prerequisites
- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free) — Windows only
- OR [Power BI Web](https://app.powerbi.com) for viewing shared `.pbix` files

### Steps to Build

1. **Clone this repository**
   ```bash
   git clone https://github.com/shoaibahmed280203/powerbi-portfolio.git
   cd powerbi-portfolio
   ```

2. **Open Power BI Desktop** → `Get Data` → `Text/CSV`

3. **Load both CSV files:**
   - `data/sales_data.csv` → rename table to `Sales`
   - `data/sales_targets.csv` → rename table to `Targets`

4. **Create a Date Table** in DAX:
   ```dax
   DateTable = CALENDARAUTO()
   ```
   Then add columns:
   ```dax
   Year = YEAR(DateTable[Date])
   Month = FORMAT(DateTable[Date], "MMM")
   MonthNo = MONTH(DateTable[Date])
   Quarter = "Q" & QUARTER(DateTable[Date])
   ```
   Mark it as a **Date Table** (Table Tools → Mark as Date Table → Date column).

5. **Set up relationships** (Model view):
   - `Sales[OrderDate]` → `DateTable[Date]` *(Many-to-One, active)*

6. **Add DAX measures** — open `dax/measures.dax` and copy measures into Power BI (Home → New Measure).

7. **Build report pages** following `docs/report_design_spec.md`.

8. **Apply dark theme** — Paste this JSON theme or use the built-in "Solar" dark base:
   ```json
   {
     "name": "Portfolio Dark",
     "dataColors": ["#00c4ff","#27ae60","#f39c12","#e74c3c","#9b59b6","#1abc9c"],
     "background": "#0f1117",
     "foreground": "#ffffff",
     "tableAccent": "#00c4ff"
   }
   ```

---

## 📐 Data Model

```
DateTable ──────────────── Sales
  [Date] ◄──(1:M)──── [OrderDate]
  Year
  Month                    Sales
  Quarter                   ├── OrderID
  MonthNo                   ├── CustomerName
                            ├── CustomerSegment
Targets                     ├── Region
  ├── Month                 ├── Country
  ├── Year                  ├── Product
  ├── Region                ├── Category
  ├── Category              ├── SubCategory
  ├── RevenueTarget         ├── Quantity
  └── ProfitTarget          ├── UnitPrice
                            ├── Discount
                            ├── Revenue
                            └── Profit
```

---

## 📊 Key DAX Highlights

### Time Intelligence
```dax
Revenue YoY Growth % =
DIVIDE([Total Revenue] - [Revenue LY], [Revenue LY], 0) * 100

Revenue LY =
CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(Sales[OrderDate]))
```

### Dynamic Target Status
```dax
Target Achievement Status =
IF([Revenue vs Target %] >= 100, "✅ On Track",
IF([Revenue vs Target %] >= 85,  "⚠️ At Risk",
                                  "❌ Below Target"))
```

### Rolling Average
```dax
Rolling 3M Revenue =
CALCULATE(
    [Total Revenue],
    DATESINPERIOD(Sales[OrderDate], LASTDATE(Sales[OrderDate]), -3, MONTH)
)
```

---

## 📁 Data Dictionary

### sales_data.csv

| Column | Type | Description |
|--------|------|-------------|
| OrderID | Integer | Unique order identifier |
| OrderDate | Date | Order transaction date |
| CustomerName | Text | Customer name |
| CustomerSegment | Text | Consumer / Corporate / Home Office |
| Region | Text | South Asia / North / South / East / West |
| Country | Text | India |
| Product | Text | Product name |
| Category | Text | Technology / Furniture / Stationery |
| SubCategory | Text | Product sub-group |
| Quantity | Integer | Units ordered |
| UnitPrice | Decimal | Price per unit (INR) |
| Discount | Decimal | Discount applied (0.00–0.10) |
| Revenue | Decimal | Net revenue after discount (INR) |
| Profit | Decimal | Profit from order (INR) |

### sales_targets.csv

| Column | Type | Description |
|--------|------|-------------|
| Month | Text | Month name |
| Year | Integer | Year |
| Region | Text | Sales region |
| Category | Text | Product category |
| RevenueTarget | Decimal | Monthly revenue target (INR) |
| ProfitTarget | Decimal | Monthly profit target (INR) |

---

## 🔧 Customisation Ideas

- 🌐 Replace CSV with **live SQL / SharePoint / Excel** data source
- 📧 Set up **scheduled refresh** via Power BI Service
- 📱 Create a **mobile layout** (View → Mobile Layout)
- 🔗 Publish to **Power BI Service** and embed in a portfolio website
- 🤖 Add **AI visuals** — Q&A, Key Influencers, Decomposition Tree

---

## 🙋 About

Built by **Shoaib Ahmed** — a data analyst passionate about turning raw data into clear business insights using Power BI, DAX, and modern data visualisation.

📬 Connect: [LinkedIn](https://www.linkedin.com/in/shoaib-ahmed-984354386) | [Email](mailto:shoaibahmed280203@gmail.com)

---

## 📄 License

MIT License — free to use, modify, and share with attribution.
