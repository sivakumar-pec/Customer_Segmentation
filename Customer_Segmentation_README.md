# Customer Segmentation Project

Segment mall customers into meaningful groups based on their demographics (age,
gender) and behavior (income, spending) using K-Means clustering.

## 📌 Project Overview

1. Data loading & inspection
2. Exploratory data analysis (age, income, spending score, gender)
3. Preprocessing & feature scaling
4. Finding the optimal number of clusters (Elbow method + Silhouette score)
5. K-Means clustering
6. Visualizing and profiling the segments
7. Key insights & business recommendations

## 📊 Dataset

The notebook generates a **200-row Mall-Customers-style dataset locally**
(`CustomerID`, `Gender`, `Age`, `Annual Income (k$)`, `Spending Score (1-100)`),
built around 5 realistic customer archetypes, so it runs fully offline.

To use the original Kaggle dataset instead, download `Mall_Customers.csv` from
[Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)
and replace the data-generation cell with:
```python
df = pd.read_csv("Mall_Customers.csv")
```

## 🛠️ Tools & Libraries

- Python 3
- pandas, numpy
- matplotlib, seaborn
- scikit-learn (KMeans, StandardScaler, silhouette_score)

## 🔑 Key Insights

Clustering on **Annual Income** vs **Spending Score** reveals 5 clear segments:

| Segment | Income | Spending | Label |
|---|---|---|---|
| 1 | Medium | Medium | Standard customers |
| 2 | High | Low | Careful spenders |
| 3 | High | High | Target customers (most valuable) |
| 4 | Low | Low | Frugal customers |
| 5 | Low | High | Impulsive/young spenders |

Each segment calls for a different marketing strategy — from loyalty programs
for "target customers" to value bundles for "frugal customers."

## 🚀 How to Run

1. Clone this repo or download `Customer_Segmentation.ipynb`
2. Open it in Jupyter Notebook, JupyterLab, or Google Colab
3. Run all cells from top to bottom

## 📁 Files

| File | Description |
|------|-------------|
| `Customer_Segmentation.ipynb` | Main notebook containing the full clustering workflow |
| `README.md` | Project overview (this file) |

## ✍️ Author

Siva — B.Tech AI & Data Science, Panimalar Engineering College

## 📈 Possible Next Steps

- Add `Age` and `Gender` directly into the clustering features
- Compare with hierarchical clustering or DBSCAN
- Build a Power BI dashboard on top of the clustered output for stakeholders
