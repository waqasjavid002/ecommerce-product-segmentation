# E-commerce Product Segmentation

Grouping 1,000 online fragrance listings by price, stock and units sold, to support decisions on stock, pricing and promotions.

**The main result:** 25% of products bring in 79% of revenue, while the 37% that sell least bring in about 1%.

## The four product segments

| Segment | Products | Avg. price (USD) | Avg. stock | Avg. units sold | Revenue share |
|---|---|---|---|---|---|
| Core bestsellers | 252 | 38.9 | 8.0 | 2,354 | 78.6% |
| High-stock sellers | 84 | 29.3 | 138.1 | 1,753 | 14.6% |
| Premium underperformers | 296 | 84.9 | 6.1 | 50 | 5.7% |
| Low performers | 368 | 24.5 | 7.3 | 39 | 1.1% |

Revenue is estimated as price × units sold.

![The four K-Means clusters by price and units sold, and in PCA space](images/kmeans-log-clusters.png)

Cluster 0 is core bestsellers, 1 is low performers, 2 is high-stock sellers and 3 is premium underperformers.

## What the business could do

- **Core bestsellers:** protect stock. They average only 8 units on hand.
- **High-stock sellers:** forecast demand for each product and negotiate volume terms.
- **Premium underperformers:** test targeted promotions or gift sets before any blanket discount.
- **Low performers:** stop reordering, and bundle or mark down what is left.

## How it works

1. **Cleaning:** recovered missing prices and sales from the listing text, filled the remaining gaps with medians, converted Canadian dollar prices to US dollars, and merged 63 inconsistent category labels into 6.
2. **Scaling:** compared standard, robust and log scaling. Log scaling cut the skew in units sold from 9.75 to 0.54.
3. **Clustering:** compared 18 models across K-Means, hierarchical clustering and DBSCAN.
4. **Choosing a model:** K-Means with log scaling and 4 clusters.

![Price, stock and units sold after standard, robust and log scaling](images/scaling-comparison.png)

Log scaling (bottom row) spreads out the values that the other two methods leave bunched together.

## Why the highest score did not win

| Model | Silhouette | Largest cluster |
|---|---|---|
| Hierarchical (single linkage), robust scaling | 0.951 | 99.9% of products |
| K-Means, robust scaling | 0.921 | 98.0% of products |
| **K-Means, log scaling (chosen)** | **0.309** | **36.8% of products** |

The top-scoring models put almost every product in one group, which is no use for making decisions. The chosen model scores lower but gives four balanced groups that a manager can act on.

## Limitations

- A silhouette of 0.309 means the segments overlap.
- There is no cost data, so segments reflect revenue, not profit.
- The data is a single snapshot, so it cannot show trends.
- About 11% of stock values were missing and had to be filled in.

## Files

- [`product_segmentation.ipynb`](product_segmentation.ipynb): the full analysis, with outputs
- [`requirements.txt`](requirements.txt): the Python packages it uses
- `images/`: charts used in this README

## Run it yourself

1. Install the packages with `pip install -r requirements.txt`, or open the notebook in Google Colab.
2. Set `FILENAME` in the first code cell to the path of your data file.

The dataset is not included. The notebook expects a CSV with these columns: `Item_Name`, `details`, `Catatory` (spelled this way in the source), `price`, `priceWithCurrency`, `available`, `text`, `sold`, `lastUpdated`, `itemLocation`.

## Tools

Python, pandas, NumPy, scikit-learn, SciPy, Matplotlib, seaborn, Google Colab

## Author

Waqas Javid, MS Data Science student at Arden University
