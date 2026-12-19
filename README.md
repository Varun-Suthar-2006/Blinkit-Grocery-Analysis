# BlinkIT Grocery Sales Analysis

A data analytics student project for **Sapphire IQ** (Retail & Grocery Sales Analytics). I cleaned and analysed 8,523 grocery sales records from 10 BlinkIT outlets to find what sells, where it sells, and what management could do to sell more.

**Tools:** Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

---

## Project goal

The brief sets four objectives. The notebook answers all 16 tasks under them.

| # | Objective | What I did |
|---|-----------|------------|
| 1 | Understand the business and its sales | Looked at products, outlets, total sales and ratings |
| 2 | Make sure the data is reliable | Checked missing values, duplicates, outliers and inconsistent labels, then fixed them |
| 3 | Find what drives sales | Compared categories, outlet types and tiers, and tested visibility, weight, rating and outlet age |
| 4 | Help management decide | Picked the top contributors, the weak spots and gave recommendations |

## Dataset

`BlinkIT_Grocery_Data.xlsx` has 8,523 rows and 12 columns:

| Column | Meaning |
|---|---|
| Item Identifier, Item Type | Product ID (FD = food, DR = drinks, NC = non-consumable) and its category |
| Item Fat Content | Low Fat, Regular (or Non-Edible after cleaning) |
| Item Visibility | Share of shelf display the item gets |
| Item Weight | Product weight |
| Outlet Identifier, Outlet Type, Outlet Size | Which outlet and its format and size |
| Outlet Location Type | City tier (Tier 1, 2, 3) |
| Outlet Establishment Year | Year the outlet opened |
| Sales | Sale value |
| Rating | Customer rating (1 to 5) |

## Data cleaning

| Problem | Found | Fix |
|---|---|---|
| Fat content written 5 ways (`LF`, `low fat`, `reg` …) | 545 rows | Standardised to Low Fat / Regular |
| Non-consumables labelled Low Fat or Regular | 1,599 rows | Relabelled Non-Edible |
| Missing Item Weight | 1,463 rows (all from outlets OUT019 and OUT027) | Filled from the same item sold elsewhere; 4 items with no weight anywhere got their category median |
| Item Visibility = 0 (impossible) | 526 rows | Replaced with the item's average visibility |
| Outlet Size contradicts itself | OUT010, OUT017, OUT045 | Cannot be repaired, so marked *Unreliable* and left out of size comparisons |
| Duplicates | 0 | Nothing to remove |
| Sales and Weight outliers | 0 | Nothing to remove |

No rows were deleted.

## Key findings

- **Total sales:** about 1.20 million, with an average sale of about 141 and an average rating of about 3.97 / 5.
- **Top categories:** Fruits & Vegetables (14.8%) and Snack Foods (14.6%) lead. The top 5 categories make up about 59% of sales.
- **Sales come from volume, not bigger sales.** The average sale is about 141 almost everywhere. Segments with more sales simply have more records.
- **Outlets:** Supermarket Type 1 has 65.5% of sales only because it has 6 of the 10 outlets. Per outlet, all supermarkets make about 131k.
- **Weak spot:** the two Grocery Stores (OUT010, OUT019) make about 76k each, around 43% less, because they carry about 540 items against about 930 elsewhere.
- **Locations:** Tier 3 is biggest in total (it has 4 outlets); Tier 2 is best per outlet.
- **No link to sales:** item visibility, weight, rating and outlet age all have a correlation with sales of about 0.
- **Rating oddity:** 39% of ratings are exactly 4.0, which may be a default value.

## Recommendations

1. Widen the product range at the two Grocery Stores, starting with the top 5 categories.
2. Protect and expand the top 5 categories.
3. Test growth in small categories (Seafood, Breakfast, Starchy Foods) before investing heavily.
4. Bundle or upsell Baking Goods, Health & Hygiene and Soft Drinks, which have the lowest value per sale.
5. Don't rely on shelf visibility or ratings alone to lift sales. Run a small test first.
6. Fix data capture: one fat-content standard, mandatory weight, one size per outlet, no zero visibility.
7. Investigate why so many ratings are exactly 4.0.

## Limitations

- The data has no dates or quantities, so trends, seasonality and unit sales can't be analysed.
- Results show correlation, not cause.
- Outlet size could not be trusted for 3 of the 10 outlets.

## How to run

```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
jupyter notebook BlinkIT_Sales_Analysis_Simple.ipynb
```

Keep `BlinkIT_Grocery_Data.xlsx` in the same folder as the notebook.

## Project structure

```
├── BlinkIT_Sales_Analysis_Simple.ipynb   # full analysis, all 4 objectives
├── BlinkIT_Grocery_Data.xlsx             # dataset
└── README.md
```

## Author

**Varun Suthar**
BSc Computer Science, University of Mumbai
[LinkedIn](https://linkedin.com/in/varun-suthar-630b2930b) · [GitHub](https://github.com/Varun-Suthar-2006)
