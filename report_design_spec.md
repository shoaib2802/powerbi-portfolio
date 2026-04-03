# Power BI Report Design Specification
# Sales & Revenue Portfolio Dashboard

## Theme
- Background: #0f1117 (dark navy)
- Accent: #00c4ff (electric blue)
- Positive: #27ae60 (green)
- Negative: #e74c3c (red)
- Warning: #f39c12 (amber)
- Font: Segoe UI

---

## PAGE 1 — Executive Summary

**Purpose:** High-level KPI snapshot for leadership

### Visuals:
| Visual | Type | Fields |
|--------|------|--------|
| Total Revenue | Card | Total Revenue |
| Total Profit | Card | Total Profit |
| Profit Margin % | Card | Profit Margin % |
| Total Orders | Card | Total Orders |
| Revenue Trend | Line Chart | OrderDate (Month), Total Revenue |
| Revenue by Region | Donut Chart | Region, Total Revenue |
| Target vs Actual | Clustered Bar | Month, Revenue Target, Total Revenue |
| Top 5 Products | Bar Chart | Product, Total Revenue (filtered Top 5) |

### Slicers (top bar):
- Year | Month | Region | Category

---

## PAGE 2 — Sales Performance

**Purpose:** Drill into sales trends and growth

### Visuals:
| Visual | Type | Fields |
|--------|------|--------|
| Monthly Revenue vs LY | Line + Column Combo | Month, Total Revenue, Revenue LY |
| YoY Growth % | KPI Card | Revenue YoY Growth % |
| MoM Growth % | KPI Card | Revenue MoM Growth % |
| Revenue by Category | Treemap | Category, Total Revenue |
| Revenue by Segment | Stacked Bar | CustomerSegment, Region, Total Revenue |
| Rolling 3M Revenue | Line Chart | Month, Rolling 3M Revenue |
| Revenue Heatmap | Matrix | Month (rows), Region (cols), Total Revenue (values) |

---

## PAGE 3 — Product Analysis

**Purpose:** Product-level profitability and mix

### Visuals:
| Visual | Type | Fields |
|--------|------|--------|
| Product Revenue Table | Table | Product, Category, Total Revenue, Total Profit, Profit Margin %, Revenue Rank |
| Category Revenue Split | Donut | Category, Total Revenue |
| Margin by SubCategory | Bar Chart | SubCategory, Profit Margin % |
| Quantity vs Revenue Scatter | Scatter | Product, Total Quantity (X), Total Revenue (Y), Profit Margin % (size) |
| Discount Impact | Bar Chart | Product, Average Discount %, Profit Margin % |

### Conditional Formatting:
- Profit Margin % column → color scale using Profit Color measure
- Revenue column → data bars

---

## PAGE 4 — Regional Deep Dive

**Purpose:** Geographic performance breakdown

### Visuals:
| Visual | Type | Fields |
|--------|------|--------|
| India Map | Shape Map / ArcGIS | Region, Total Revenue (bubble size) |
| Revenue by Region (Table) | Matrix | Region, Month, Total Revenue |
| Top Customers by Region | Bar Chart | CustomerName, Total Revenue (filtered by region slicer) |
| Region YoY Comparison | Clustered Bar | Region, Total Revenue, Revenue LY |
| Segment Mix by Region | 100% Stacked Bar | Region, CustomerSegment, Revenue |

---

## PAGE 5 — Customer Insights

**Purpose:** Customer segmentation and value analysis

### Visuals:
| Visual | Type | Fields |
|--------|------|--------|
| Unique Customers | Card | Unique Customers |
| Revenue per Customer | Card | Revenue per Customer |
| Corporate Revenue % | Gauge | Corporate Revenue % (target: 60%) |
| Customer Segment Trend | Line Chart | Month, Total Revenue, split by CustomerSegment |
| Top 10 Customers | Bar Chart | CustomerName, Total Revenue (Top N filter = 10) |
| Customer Table | Table | CustomerName, Segment, Region, Total Revenue, Total Orders, AOV |

---

## PAGE 6 — Target Tracker

**Purpose:** Monitor actuals vs targets

### Visuals:
| Visual | Type | Fields |
|--------|------|--------|
| Achievement Status | Card | Target Achievement Status |
| Revenue Gap | Card | Revenue Gap (conditional color) |
| Revenue vs Target % | Gauge | Revenue vs Target % (max=120) |
| Monthly Achievement | Line+Bar Combo | Month, Revenue Target, Total Revenue |
| Target by Region+Category | Matrix | Region (rows), Category (cols), Revenue vs Target % |
| At Risk Regions | Filtered Table | Regions where Revenue vs Target % < 85 |

---

## Tooltip Pages (right-click drill)
- **Product Tooltip:** Revenue, Profit Margin %, Rank, Top Region
- **Customer Tooltip:** Segment, Region, Total Orders, AOV

---

## Bookmarks
1. "All Regions View" — no region filter
2. "Corporate Only" — CustomerSegment = Corporate
3. "YTD Focus" — DateTable filtered to current year

---

## Navigation
- Add page navigation buttons using shapes with bookmark actions
- Use a consistent top bar: Logo | Page Title | Last Refreshed date
