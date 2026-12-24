# Customer Segmentation | Retail Analytics

**951,669 order lines · 68,300 customer profiles · 5 segments**

How could a retailer tell which customers to retain and which to win back? In this Cambridge Career Accelerator mini-project, I used a teaching dataset modelled on the fictional Orion Star retailer to explore how different buying patterns could inform those decisions.

## From transactions to customer profiles

1. Checked for missing values and duplicates, then aggregated product-order lines to one row per customer.
2. Built and scaled customer-level features: purchase recency and frequency, total spend in the dataset, average unit price, and age.
3. Compared clustering options using K-means, hierarchical clustering and silhouette analysis. Used PCA and t-SNE to visualise the groups and reviewed their profiles in the original features.

## What the five groups showed

| Segment | What distinguished it |
| --- | --- |
| High-value repeat buyers | Purchased more often and spent more overall. |
| Long-inactive buyers | Had the longest gaps since their last purchase and low overall spend. |
| Occasional premium buyers | Bought less often but tended to purchase higher-priced items. |
| Budget-conscious buyers, younger group | Spent modestly and had purchased relatively recently. |
| Budget-conscious buyers, older group | Also spent modestly and had purchased relatively recently, but had a higher median age. |

I recommended prioritising retention for high-value repeat buyers and testing a separate win-back approach for long-inactive buyers. These were recommendations from a teaching exercise. No campaigns were run, and no lift was measured.

**Tools:** Python, pandas, scikit-learn and Matplotlib.

**Data:** [FourthRev teaching archive](https://github.com/FourthRevGitHub/CAM_DS_Public-Data-Sets/blob/main/Course%201/Week%206/CUSTOMERS_CLEAN.zip) · [SAS documentation on the fictional Orion Star dataset](https://support.sas.com/content/dam/SAS/support/en/books/interactive-reports-in-sas-visual-analytics/75618_excerpt.pdf#page=15).

[Back to the portfolio](../README.md)
