# E-commerce Customer Segmentation (RFM + Clustering)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mattghaly/Customer-Segment/blob/main/customer_segmentation_rfm.ipynb)

Segmenting an online retailer's customers into actionable groups so marketing can move from one-size-fits-all campaigns to targeted retention, upselling and reactivation.

Built as a project for the **AI in Business** course at the German International University (GIU).

📊 **Presentation:** [`Customer-Segmentation-Presentation.pptx`](Customer-Segmentation-Presentation.pptx) (43 slides: business case, method, segments and recommendations).

## The problem

The business wants to know **who its most valuable, loyal and at-risk customers are**, so it can tailor campaigns to each group and increase customer lifetime value.

## Data

Online retail transaction data (UK-based online store), **541,909 transactions** across 9 columns: invoice, product code, description, quantity, invoice date, unit price, customer ID and country.

## What I did

1. **Cleaning:** fixed column names, converted dates, removed missing customer IDs, duplicates and cancelled invoices, leaving **392,732 valid transactions**.
2. **Exploratory analysis:** correlation heatmap, most frequent products, customers by country and monthly revenue for the top 5 markets (the UK dominates, with a strong holiday-season peak).
3. **Feature engineering:** built **RFM features** per customer:
   - **Recency**: days since last purchase
   - **Frequency**: number of unique invoices
   - **Monetary**: total spend
4. **Preprocessing:** fixed heavy skew with a log transformation and scaled the features with `RobustScaler` so outliers don't dominate.
5. **Modelling:** built and compared **4 clustering models**: K-Means, DBSCAN, Hierarchical (Ward) and Gaussian Mixture Model.
6. **Evaluation and tuning:** compared models with the **silhouette score** and tuned the number of clusters for K-Means.

## Results

| Model | Silhouette score |
|---|---|
| **K-Means (k = 4)** | **0.333** |
| Hierarchical | 0.231 |
| DBSCAN (noise excluded) | 0.163 |
| Gaussian Mixture | 0.132 |

- **K-Means gave the clearest segments**. Tuning showed **k = 2** separates customers best (silhouette **0.426**).
- The segments map to clear business groups: **loyal high-value customers**, **regular customers**, and **at-risk / lapsed customers**. Each group gets its own marketing action: retention, upselling or reactivation.

## Tools

Python · pandas · NumPy · scikit-learn · Matplotlib · seaborn · Google Colab

## How to run

Open `customer_segmentation_rfm.ipynb` in Google Colab or Jupyter, upload the dataset as `data.csv`, and run all cells.
