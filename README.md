# Customer Segmentation – RFM & K-means (Olist E-commerce)

Who are an online marketplace's best customers, who is at risk of leaving, and who has already stopped buying?
This project segments **[FILL: number] customers** of the Brazilian marketplace **Olist** using **RFM analysis** and **K-means clustering**, and turns the segments into targeted marketing actions.

---

## Business Problem

The marketplace treats every customer the same. Marketing wants to know:
- Which customers bring the most value?
- Which high-value customers are slipping away?
- What action should be taken for each group?

---

## Dataset

- **Source:** Kaggle – *Brazilian E-Commerce Public Dataset by Olist* (2016–2018)
- **Files used:**

| File | Used for |
|---|---|
| `olist_customers_dataset.csv` | Customer identity (`customer_unique_id`) and location |
| `olist_orders_dataset.csv` | Order dates and status → Recency and Frequency |
| `olist_order_payments_dataset.csv` | Payment amounts → Monetary |

**Key data point:** `customer_id` is created for every order, so the real person is `customer_unique_id`.
The customers file has **99,441 customer_ids** but only **96,096 unique customers**. Only **2,997** of them appear more than once.

---

## Approach

1. **Explore customers:** 99,441 rows, 0 missing values, 27 states, 4,119 cities
2. **Join** orders, customers and payments (payments summed per order)
3. **Clean:** keep only *delivered* orders and drop orders without a payment value → [FILL] orders, [FILL] customers
4. **Calculate RFM** per `customer_unique_id`:
   - **Recency:** days since last purchase
   - **Frequency:** number of orders
   - **Monetary:** total amount paid
5. **RFM scoring:** 1–5 scores and 7 business segments (Champions, Loyal – at risk, Promising high spenders, New customers, Can't lose them, Lost / hibernating, Needs attention)
6. **K-means clustering:** log transform → standard scaling → elbow method and silhouette score to choose k → cluster profiles
7. **Recommendations** for each segment

---

## Key Findings

### Where customers are
| State | Share of customers |
|---|---|
| São Paulo (SP) | 42.0% |
| Rio de Janeiro (RJ) | 12.9% |
| Minas Gerais (MG) | 11.7% |

About two-thirds of customers are in just three states.

### Repeat purchases are rare
- **[FILL]% of customers bought only once.** The biggest growth opportunity is getting customers to come back.

### RFM segments
| Segment | Customers | % of customers | % of revenue |
|---|---|---|---|
| Champions | [FILL] | [FILL] | [FILL] |
| Loyal – at risk | [FILL] | [FILL] | [FILL] |
| Promising high spenders | [FILL] | [FILL] | [FILL] |
| New customers | [FILL] | [FILL] | [FILL] |
| Can't lose them | [FILL] | [FILL] | [FILL] |
| Lost / hibernating | [FILL] | [FILL] | [FILL] |
| Needs attention | [FILL] | [FILL] | [FILL] |

### K-means clusters (k = [FILL], silhouette score = [FILL])
| Cluster | Customers | Avg recency (days) | Avg orders | Avg spend (R$) |
|---|---|---|---|---|
| [FILL name] | [FILL] | [FILL] | [FILL] | [FILL] |
| [FILL name] | [FILL] | [FILL] | [FILL] | [FILL] |
| [FILL name] | [FILL] | [FILL] | [FILL] | [FILL] |
| [FILL name] | [FILL] | [FILL] | [FILL] | [FILL] |

---

## Recommendations

| Group | Action |
|---|---|
| Champions / repeat buyers | Loyalty points, early access to sales, referral rewards |
| Promising high spenders (one recent order) | Second-order coupon within 30 days to turn them into repeat buyers |
| Can't lose them (big spenders, long ago) | Personal win-back offer |
| Lost / hibernating | Low-cost reactivation email only |
| New customers | Welcome email series and product suggestions |

Focus campaigns first on **SP, RJ and MG**, where most customers live.

---

## Tools Used

Python · Pandas · NumPy · scikit-learn (KMeans, StandardScaler, silhouette score) · Matplotlib · Seaborn · Google Colab · Power BI (optional dashboard)

---

## How to Run

1. Download the Olist dataset from Kaggle and place these files in the project folder:
   `olist_customers_dataset.csv`, `olist_orders_dataset.csv`, `olist_order_payments_dataset.csv`
2. Install the libraries:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn
   ```
3. Open and run `customer_segmentation_rfm.ipynb`.

---

## Repository Structure

```
customer-segmentation-rfm-olist/
├── customer_segmentation_rfm.ipynb   # full analysis notebook
├── README.md                         # project summary (this file)
└── images/                           # charts used in the README
```

---

**Author:** Pradeep Amileneni · [LinkedIn](https://linkedin.com/in/amileneni-pradeep) · [GitHub](https://github.com/Pradeep0713)
