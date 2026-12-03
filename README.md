# Analysis on Customer Purchase Behaviour-Electronics Sales Data 
End-to-end analysis of an electronics retail dataset: data cleaning and preprocessing in Microsoft Excel, followed by a 5-page interactive dashboard in Microsoft Power BI.

<img width="1048" height="597" alt="image" src="https://github.com/user-attachments/assets/94b6bc1c-d39c-469c-ad2c-1872d42e4b95" />


Project Overview

This project studies how customers buy electronics: what they buy, when, how they pay, how they receive their orders, and how often orders are cancelled. The raw data was cleaned and validated in Excel, then loaded into Power BI to build an interactive dashboard that turns the numbers into clear business insights.

Period covered -	September 2023 to September 2024

Raw records -	20,000 orders

Records after cleaning -	19,996 orders

Customers -12,134

Product types	 -5 (Smartphone, Laptop, Smartwatch, Tablet, Headphones)

SKUs	 -10


## 🗂 Dataset

The dataset has **16 columns**, one row per order.

| Column | Description |
|---|---|
| Customer ID | Customer identifier (a customer can place several orders) |
| Age, Gender | Customer details |
| Loyalty Member | Yes or No |
| Product Type, SKU | Product category and stock keeping unit code |
| Rating | Customer rating from 1 to 5 |
| Order Status | Completed or Cancelled |
| Payment Method | Bank Transfer, Cash, Credit Card, Debit Card, PayPal |
| Total Price, Unit Price, Quantity | Order value details (Total Price = Unit Price × Quantity) |
| Purchase Date | Date of the order |
| Shipping Type | Expedited, Express, Overnight, Same Day, Standard |
| Add-ons Purchased, Add-on Total | Accessories, extended warranty and impulse items |

**Columns added during preprocessing**

| Column | Definition |
|---|---|
| Net Revenue | Total Price + Add-on Total for **completed** orders; 0 for cancelled orders |
| Purchase Month | First day of the month of the purchase date |
| Age Group | 18-24, 25-34, 35-49, 50-59, 60-80 |

## 🛠 Tools Used

| Tool | Used for |
|---|---|
| **Microsoft Excel** | Data cleaning, validation, derived columns, PivotTables and charts |
| **Microsoft Power BI** | Data modelling, DAX measures and the interactive dashboard |
| **DAX** | Measures and calculated columns |

## 🔄 Project Workflow

```
Raw data (20,000 rows)
      ↓
Excel: cleaning → validation → derived columns → PivotTables
      ↓
Cleaned data (19,996 rows)
      ↓
Power BI: data model → DAX measures → 5-page interactive dashboard
    
```

## 🧹 Data Cleaning and Preprocessing (Excel)

| Check | Finding | Action |
|---|---|---|
| Missing values | 1 blank Gender; 4,868 blank Add-ons (no add-on bought) | Filled with `Unknown` and `None` |
| Duplicates | No duplicate rows in 20,000 | Nothing removed |
| Payment Method spelling | `Paypal` (2,514) and `PayPal` (3,284) | Standardised to `PayPal` |
| Add-ons formatting | Mixed spacing around commas (76 distinct values) | Standardised, leaving 40 distinct values |
| Validity checks | Total Price, Age, Quantity, Rating and dates all valid | None needed |
| SKU validation | 4 records conflicted with the SKU Master (product type or unit price differed from the SKU's usual values) | Removed (0.02% of the data) |
| Loyalty Member | 2,270 customers show different statuses on different orders | Kept, since membership can change over time |

**SKU validation:** a SKU Master table (one row per SKU with its product type and list price) was built from the dominant values in the data. The 4 conflicting rows were removed.

**Net Revenue** counts only completed orders, because a cancelled order earns nothing. The value of cancelled orders is reported separately as *Cancelled Order Value*.



### Key DAX Measures

```DAX
Total Orders = COUNTROWS(Sales)

Cancelled Orders = CALCULATE([Total Orders], Sales[Order Status] = "Cancelled")

Cancellation Rate = DIVIDE([Cancelled Orders], [Total Orders])

Total Net Revenue = SUM(Sales[Net Revenue])

Avg Order Value = DIVIDE([Total Net Revenue], CALCULATE([Total Orders], Sales[Order Status] = "Completed"))

Cancelled Order Value =
CALCULATE(SUM(Sales[Order Value]), Sales[Order Status] = "Cancelled")

Customers = DISTINCTCOUNT(Sales[Customer ID])
```


## 📊 Dashboard (Power BI)

The dashboard has four main pages plus an insights page, with a shared left-side panel (page navigation, slicers and a reset button).

| Page | Purpose | Main visuals |
|---|---|---|
| **1. Executive Overview** | Overall business performance | KPI cards, monthly Net Revenue line chart, Net Revenue by product, revenue by shipping type |
| **2. Customer Insights** | Who buys what | Revenue by age group, product preference by age group, revenue by product and gender, loyalty vs non-loyalty, matrix |
| **3. Orders and Cancellations** | What goes wrong | Cancellation cards, cancellation rate by month, product and payment method, lost revenue, orders by shipping and status |
| **4. Product and SKU** | Product performance | Net Revenue by SKU, treemap, add-on revenue by product, SKU table |
| **5 .Insights** | Findings and recommendations | Text summary of insights for each page |

**Interactivity:** synced slicers (Gender, Age Group, Loyalty Member, Product Type, Payment Method, Shipping Type), cross-filtering between visuals, page navigator and a Reset Filters button.



## 🔍 Key Insights

**Overall**
- Net Revenue is **43.45M** from 19,996 orders (13,429 completed) and 12,134 customers, with an average order value of about **3,236**.
- **32.84%** of orders (6,567) were cancelled, about 21.4M in order value.

**Time**
- Revenue peaks in **January 2024 (4.61M)**, followed by May and June 2024 (about 4.55M each).
- Monthly orders rise from about 800 in late 2023 to about 2,000 from January 2024. September 2023 and September 2024 are partial months.

**Products and SKUs**
- **Smartphones** lead with 14.63M (33.7% of revenue), then Smartwatches (9.56M), Laptops (8.53M), Tablets (7.89M) and Headphones (2.84M).
- **SMP234** is the top SKU (8.53M); SKU1001 is the lowest (205K).
- 75.7% of orders include an add-on (1.24M in total). Smartphones earn the most add-on revenue, and Headphones the most per order (82.64).

**Customers**
- Revenue is split almost evenly by gender (Male 50.1%, Female 49.9%), and Smartphone is the top product for every age group and gender.
- Product mix and average order value are very similar across age groups.
- Loyalty members contribute **21.4%** of revenue, and their average order value (3,179) is slightly below that of non-members (3,252).

**Orders**
- Cancellation rates are similar across products (32.3% to 33.1%) and months (31.7% to 34.7%), so product type is not the driver.
- Cash has the lowest cancellation rate (30.7%); Credit Card (33.6%) and PayPal (33.4%) have the highest.
- **Standard** shipping carries about a third of revenue. Expedited and Same Day orders have higher order values (about 3,900) than Express and Overnight (about 2,600).

## ✅ Recommendations

1. Focus stock and marketing on **Smartphones and Smartwatches**, and plan for the peak months.
2. Use **broad campaigns** rather than gender or age targeting, since behaviour is similar across groups.
3. **Review loyalty benefits**, since members do not spend more per order.
4. **Investigate the reasons for cancellations** (not recorded in the data), starting with the Credit Card and PayPal payment steps.
5. Promote the **top SKUs** and add-on bundles, especially with Smartphones and Headphones.
6. Check the product label and price of **SKU1001** (a Smartphone priced at 20.75, far below the other smartphone SKUs).



## ▶️ How to Use

1. Download the Raw Data from the repository.
2. Open `preprocessed file.xlsx` to see the cleaning steps, the SKU master and the PivotTables.
3. Open `Electronics Sales Data Dashboard.pbix` in **Power BI Desktop**. 
4. Use the slicers and the left panel to explore. **Ctrl + click** buttons in Desktop

## ⚠️ Limitations

- The data has **no cost, margin, discount or cancellation reason**, so profit and the causes of cancellation cannot be measured.
- **Net Revenue** is defined here as Total Price plus Add-on Total on completed orders, which may differ from other definitions.
- The currency is not stated in the dataset.
- The SKU master was built from the data itself, not from the company's product list.
- September 2023 and September 2024 are partial months.

## 🎯 Skills Demonstrated

- Data cleaning and validation (missing values, duplicates, inconsistencies, )
- Excel: formulas, `SUMIFS`, PivotTables and charts
- Power BI: data modelling, DAX measures and calculated columns
- Dashboard design: slicers, navigation buttons and bookmarks
- Turning data into insights and recommendations

## 👤 Author

**Navya Varghese**
📧 navya18mv@gmail.com 


⭐ If you found this project useful, consider giving the repository a star.
