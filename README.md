# BlinkIT Grocery Sales Analysis

**Student:** Varun Suthar | **Tool used:** Python (Pandas, NumPy, Matplotlib, Seaborn) in Jupyter Notebook


## 1. Project overview
This Sapphire IQ project analyses BlinkIT grocery sales to find what sells, where it sells and what management could do to sell more. It covers understanding the business, checking data quality, finding sales drivers and supporting decisions.

## 2. Dataset
`BlinkIT_Grocery_Data.xlsx` has 8,523 rows and 12 columns from 10 outlets: item ID, type, fat content, visibility and weight; outlet ID, type, size, location tier and establishment year; sales; and rating. It has no date column.

## 3. Data preparation
- Checks done: missing values, duplicates, outliers and inconsistent labels.
- Fat content: five spellings standardised to Low Fat / Regular (545 rows); non-consumables relabelled Non-Edible (1,599 rows).
- Item weight: 1,463 missing values filled from the same item elsewhere; 4 items with no weight anywhere got their category median.
- Item visibility: 526 zero values replaced with the item's average.
- Outlet size: contradictory for OUT010, OUT017 and OUT045, so marked Unreliable and left out of size comparisons.
- Duplicates and Sales/Weight outliers: none found. No rows deleted.

## 4. KPI definitions
- Total Sales = sum of `Sales`
- Average Sale = Total Sales / number of records
- Average Rating = mean of `Rating`
- Sales Share % = group sales / Total Sales x 100
- Sales per Outlet = group sales / number of outlets in the group

## 5. Key findings
1. Total sales are about 1.20 million, with an average sale of about 141 and an average rating of about 3.97 out of 5.
2. Fruits & Vegetables (14.8%) and Snack Foods (14.6%) lead; the top 5 categories make up about 59% of sales.
3. Supermarket Type 1 has 65.5% of sales mainly because it has 6 of the 10 outlets; all supermarkets make about 131k per outlet.
4. The two Grocery Stores (OUT010, OUT019) make about 76k each, around 43% less than supermarkets, and carry about 540 items against about 930.
5. Visibility, weight, rating and outlet age all have a correlation with sales of about 0.

## 6. Recommendations
1. Widen the product range at the two Grocery Stores, starting with the top 5 categories (findings 2 and 4).
2. Run a small test before relying on shelf visibility or ratings to raise sales (finding 5).
3. Fix data capture: one fat-content standard, mandatory weight, one size per outlet and no zero visibility (see Data preparation).

## 7. How to run
```
pip install pandas numpy matplotlib seaborn openpyxl jupyter
jupyter notebook BlinkIT_Sales_Analysis_Simple.ipynb
```
Keep `BlinkIT_Grocery_Data.xlsx` in the same folder as the notebook.

## 8. Limitations
- No dates or quantities, so trends, seasonality and unit sales cannot be analysed.
- Results show correlation, not cause.
- Outlet size could not be trusted for 3 of the 10 outlets.
- 39% of ratings are exactly 4.0, which may be a default value.
