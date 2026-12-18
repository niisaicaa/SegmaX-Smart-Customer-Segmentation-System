# SegmaX: Smart Customer Segmentation System

SegmaX is a customer analytics project that uses **Recency, Frequency, and Monetary (RFM) analysis** combined with **K-Means clustering** to identify customer segments from historical retail transactions.

The project transforms transaction-level data into customer-level behavioral features, groups customers into three segments, derives a rule-based churn indicator, and explores product purchasing patterns. The analysis is implemented in Python using Google Colab, with an interactive Looker Studio dashboard for presenting selected results.

## Project Objectives

- Understand customer purchasing behavior from historical transaction data.
- Clean and prepare retail transaction records for customer-level analysis.
- Engineer RFM features to describe customer activity and spending.
- Apply K-Means clustering to identify behavioral customer segments.
- Interpret the resulting clusters as **At Risk**, **VIP**, and **Regular** customers.
- Derive a simple inactivity-based churn indicator for further customer analysis.
- Identify frequently purchased and rarely appearing products.
- Present analytical findings through visualizations and a Looker Studio dashboard.

## Dataset

The project uses the **Online Retail** dataset, containing transactions from a UK-based online retailer between December 1, 2010 and December 9, 2011.

**Dataset source:** [UCI Machine Learning Repository — Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)

The repository includes the original Excel file:

`Online Retail.xlsx`

### Dataset Overview

| Item | Value |
|---|---:|
| Original records | 541,909 |
| Original columns | 8 |
| Unique customers in original data | 4,372 |
| Countries represented | 38 |
| Transaction period | December 1, 2010 – December 9, 2011 |

### Original Features

| Column | Description |
|---|---|
| `InvoiceNo` | Transaction invoice identifier. Values beginning with `C` indicate cancellations. |
| `StockCode` | Unique product/item code. |
| `Description` | Product description. |
| `Quantity` | Number of units recorded in the transaction line. |
| `InvoiceDate` | Transaction date and time. |
| `UnitPrice` | Price per unit in pounds sterling (£). |
| `CustomerID` | Customer identifier. |
| `Country` | Customer's country. |

## Project Workflow

```mermaid
flowchart TD
    A[Online Retail.xlsx] --> B[Data Understanding and EDA]
    B --> C[Data Cleaning]
    C --> D[Clean Transaction Dataset]
    D --> E[Customer-Level RFM Aggregation]
    E --> F[Log1p Transformation]
    F --> G[StandardScaler]
    G --> H[Elbow Method]
    H --> I[K-Means Clustering: k = 3]
    I --> J[Customer Segment Interpretation]
    J --> K[Rule-Based Churn Flag]
    D --> L[Product Frequency Analysis]
    J --> M[Final Customer-Level Dataset]
    K --> M
    L --> N[Top and Rare Product Exports]
    M --> O[Excel Outputs and Dashboard]
    N --> O
```

## 1. Exploratory Data Analysis

The initial analysis examines the dataset's structure and data quality before preprocessing.

The notebook checks:

- Dataset dimensions and data types.
- Descriptive statistics.
- Missing values and duplicate records.
- Cancelled invoices.
- Non-positive quantities and unit prices.
- Missing customer identifiers.
- Country distribution.
- Quantity and unit-price distributions using boxplots.

The original dataset contains 5,268 duplicate rows, 9,288 cancelled invoices, 10,624 rows with non-positive quantities, 2,517 rows with non-positive unit prices, and 135,080 missing `CustomerID` values. These counts are diagnostic checks on the original data and may overlap; they should not be added together as a total number of removed records.

## 2. Data Cleaning and Preparation

The cleaning process is implemented in the notebook and applies the following rules:

1. Remove duplicated transaction rows.
2. Identify cancelled invoices from invoice numbers beginning with `C`, then exclude those records.
3. Keep only records with `Quantity > 0`.
4. Keep only records with `UnitPrice > 0`.
5. Remove records with missing `CustomerID`.
6. Convert `CustomerID` to integer format.
7. Calculate the 99th percentile thresholds for `Quantity` and `UnitPrice`, then exclude rows above either threshold.
8. Create `TotalPrice` by multiplying `Quantity` by `UnitPrice`.
9. Convert `InvoiceDate` to a datetime data type.

**Outlier handling note:** the notebook filters out rows above the 99th-percentile thresholds for `Quantity` and `UnitPrice`. It does not cap the values through winsorization.

### Cleaning Result

| Stage | Records |
|---|---:|
| Original transaction dataset | 541,909 |
| Cleaned transaction dataset | 385,081 |
| Unique customers retained | 4,290 |

The cleaned transaction dataset has **385,081 rows and 9 columns**, including the derived `TotalPrice` column.

## 3. Exploratory Analysis After Cleaning

After cleaning, the notebook reviews the remaining transaction data and visualizes the distributions of:

- `Quantity`
- `UnitPrice`
- `TotalPrice`

It also creates a pie chart of the **10 products with the highest total quantity sold**, calculated by grouping product descriptions and summing `Quantity`.

A separate country analysis counts unique customers by country and visualizes the five countries with the most customers alongside the aggregated `Others` category.

## 4. Customer Segmentation with RFM Analysis

RFM analysis converts transaction-level records into a customer-level representation based on three dimensions of purchasing behavior.

### RFM Feature Definitions

| Feature | Calculation | Interpretation |
|---|---|---|
| **Recency** | Days between the analysis snapshot date and the customer's most recent invoice date | Lower values mean the customer purchased more recently. |
| **Frequency** | Number of unique invoices per customer | Higher values indicate more frequent purchasing. |
| **Monetary** | Sum of `TotalPrice` for each customer | Higher values indicate greater historical spending. |

The snapshot date is defined in the notebook as one day after the maximum transaction date, normalized to midnight.

The resulting customer-level RFM dataset contains **4,290 customers**.

### RFM Summary Statistics

| Statistic | Recency (days) | Frequency (invoices) | Monetary (£) |
|---|---:|---:|---:|
| Mean | 92.10 | 4.19 | 1,607.56 |
| Median | 50.00 | 2.00 | 632.06 |
| Minimum | 0 | 1 | 2.90 |
| Maximum | 373 | 205 | 158,967.80 |

## 5. RFM Preprocessing

Before clustering, the notebook transforms the three RFM variables to reduce skewness and standardize their scales.

### Log Transformation

The `log1p` transformation is applied independently to Recency, Frequency, and Monetary:

\[
x' = \log(1+x)
\]

This transformation reduces the influence of highly skewed values while remaining defined for zero-valued observations.

### Standardization

The transformed variables are standardized using `StandardScaler`:

\[
z = \frac{x-\mu}{\sigma}
\]

The resulting standardized RFM features are used as the input for K-Means clustering.

## 6. Selecting the Number of Clusters

The notebook uses the **Elbow Method** to examine K-Means inertia (within-cluster sum of squares, WCSS) for values of \(k\) from 1 to 10.

`KneeLocator` is used to identify the elbow point. The notebook output identifies **3 clusters** as the optimal value, and the final K-Means model is fitted with `n_clusters=3`.

```python
kmeans = KMeans(
    n_clusters=3,
    random_state=42
)

rfm["cluster"] = kmeans.fit_predict(rfm_scaled)
```

## 7. Customer Segmentation Results

The three numerical clusters are mapped to business-oriented segment names based on their RFM profiles.

### Segment Distribution

| Cluster ID | Segment | Customers | Share |
|---:|---|---:|---:|
| 0 | At Risk | 1,918 | 44.7% |
| 1 | VIP | 726 | 16.9% |
| 2 | Regular | 1,646 | 38.4% |
| | **Total** | **4,290** | **100%** |

### Cluster Profiles

The following values are the mean RFM values recorded in the notebook:

| Segment | Mean Recency (days) | Mean Frequency | Mean Monetary (£) |
|---|---:|---:|---:|
| At Risk | 162.14 | 1.34 | 332.37 |
| VIP | 13.53 | 13.28 | 5,897.92 |
| Regular | 45.14 | 3.50 | 1,201.14 |

### Segment Interpretation

- **At Risk (Cluster 0):** Customers with the longest time since their last purchase, the lowest purchase frequency, and the lowest average monetary value. This group may benefit from re-engagement campaigns.
- **VIP (Cluster 1):** Customers with very recent purchases, high invoice frequency, and the highest spending. Retention and loyalty initiatives may be relevant for this group.
- **Regular (Cluster 2):** Customers with moderately recent activity, recurring purchases, and moderate spending. Consistent engagement may help maintain their purchasing activity.

The segment names are interpretations assigned to K-Means cluster IDs. K-Means itself only produces numerical cluster assignments.

## 8. Churn Analysis

The notebook derives a simple churn indicator from customer Recency:

```python
rfm["churn"] = np.where(rfm["Recency"] > 160, 1, 0)
rfm["Churn"] = rfm["churn"].map({
    1: "Churned",
    0: "Active"
})
```

A customer is marked as:

- **Churned** when `Recency > 160` days.
- **Active** when `Recency <= 160` days.

### Overall Churn Distribution

| Status | Customers | Share |
|---|---:|---:|
| Active | 3,319 | 77.4% |
| Churned | 971 | 22.6% |
| **Total** | **4,290** | **100%** |

### Churn by Customer Segment

| Segment | Active | Churned | Churn Rate within Segment |
|---|---:|---:|---:|
| At Risk | 1,003 | 915 | 47.7% |
| Regular | 1,592 | 54 | 3.3% |
| VIP | 724 | 2 | 0.3% |
| **Total** | **3,319** | **971** | **22.6% overall** |

**Important distinction:** this is a rule-based inactivity flag derived from Recency, not a supervised churn prediction model. The 160-day threshold is an analytical rule used in this project, not an independently validated definition of customer churn.

## 9. Product Analysis

The notebook also examines products based on their appearance in cleaned transaction records.

Two Excel exports are generated:

- `top_products.xlsx` — the 50 product descriptions with the highest number of transaction-line occurrences.
- `rare_products.xlsx` — the 50 product descriptions with the lowest number of transaction-line occurrences.

This frequency-based product ranking is different from the Top 10 product chart in the EDA section, which ranks products by the **sum of units sold (`Quantity`)**. The README keeps these two definitions separate because they measure different aspects of product activity.

## 10. Output Files

The notebook exports three Excel files:

| Output file | Description |
|---|---|
| `dataset_final_clustering_churn.xlsx` | Cleaned transaction data merged with customer RFM values, cluster assignments, segment labels, and churn flags. |
| `top_products.xlsx` | Top 50 product descriptions by transaction-line frequency. |
| `rare_products.xlsx` | Bottom 50 product descriptions by transaction-line frequency. |

The notebook downloads these files from Google Colab after generating them. The output files are shared separately in the project output folder:

**[Open SegmaX exported datasets and product analysis](https://drive.google.com/drive/folders/1YnA5zSmAmzbcjQD7bjIcGfTXlLxL4Eiv?usp=sharing)**

## 11. Interactive Dashboard

An interactive Looker Studio dashboard is available for exploring the project's results:

**[Open the SegmaX Looker Studio Dashboard](https://lookerstudio.google.com/reporting/739d962b-a8dc-4009-99ab-6d6c66983bd0)**

The dashboard is provided as a presentation layer for the analysis. Its availability may depend on the sharing permissions configured for the report.

## Repository Structure

The structure below reflects the files supplied for this repository:

```text
SegmaX/
│
├── .gitignore
├── Online Retail.xlsx
├── README.md
├── requirements.txt
└── SegmaX_Smart_Customer_Segmentation_System.ipynb
```

| File | Description |
|---|---|
| `SegmaX_Smart_Customer_Segmentation_System.ipynb` | Main notebook containing data loading, EDA, cleaning, RFM feature engineering, K-Means clustering, churn analysis, product analysis, and Excel exports. |
| `Online Retail.xlsx` | Original transaction-level dataset used by the notebook. |
| `requirements.txt` | Package-version snapshot generated from the Google Colab environment using `pip freeze`. |
| `.gitignore` | Excludes Python cache files, Jupyter checkpoints, environment files, and serialized model files. |
| `README.md` | Project documentation. |

## Tools and Libraries

The notebook uses the following tools and Python libraries:

- **Python** — Main programming language.
- **Google Colab** — Notebook execution environment.
- **Pandas** — Data loading, cleaning, grouping, and RFM aggregation.
- **NumPy** — Numerical operations and log transformation.
- **Matplotlib and Seaborn** — Exploratory data analysis and visualization.
- **Scikit-learn** — `KMeans` clustering and `StandardScaler`.
- **SciPy** — Scientific computing utilities.
- **Kneed** — Elbow-point detection through `KneeLocator`.
- **Yellowbrick** — Imported as a clustering visualization utility in the notebook.
- **openpyxl** — Excel file reading and writing.
- **mlxtend** — Installed and imported in the notebook; association-rule functions are not used in the executed analysis.

## How to Run

The notebook was developed for Google Colab.

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload or open `SegmaX_Smart_Customer_Segmentation_System.ipynb`.
3. Upload `Online Retail.xlsx` to the same working directory used by the notebook, or update the dataset path in the data-loading cell.
4. Run the notebook cells in order. The notebook installs `kneed` and `mlxtend` in its setup section.
5. Review the EDA, cleaning, RFM, clustering, churn, and product analysis outputs.
6. The final Excel datasets are generated and downloaded by the notebook.

For a separate Python environment, the main packages can be installed with:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn scipy kneed openpyxl yellowbrick mlxtend
```

### Note on `requirements.txt`

The supplied `requirements.txt` was generated using `pip freeze` from Google Colab. It is a snapshot of the broader runtime and includes packages that are unrelated to this notebook, as well as environment-specific dependencies. It is therefore not a minimal, portable dependency list. The package command above lists the main libraries relevant to the project workflow.

## Methodological Considerations and Limitations

- **RFM is based on historical behavior:** the features describe past transaction activity and do not directly predict future purchases.
- **The churn indicator is threshold-based:** customers are labeled using a 160-day Recency rule. This is not a trained churn model and should be interpreted as an inactivity proxy.
- **Cluster labels are data-dependent:** K-Means cluster IDs can change across datasets or model configurations. The labels At Risk, VIP, and Regular are assigned after examining the cluster profiles.
- **Outlier filtering affects the population:** filtering rows above the 99th-percentile values of `Quantity` or `UnitPrice` removes high-value observations rather than capping their values. This choice can influence RFM profiles and cluster assignments.
- **Frequency definition:** the project's RFM Frequency feature counts distinct invoices, not individual transaction lines or total units purchased.
- **Monetary definition:** Monetary is the sum of `Quantity × UnitPrice` and is expressed in the dataset's pound sterling currency.
- **Product ranking definitions differ:** the Top 10 chart uses total quantity sold, while the exported top/rare product files use the number of transaction-line occurrences.
- **No supervised classifier is implemented:** although some classification-related libraries are imported in the notebook, the executed workflow focuses on unsupervised K-Means segmentation and rule-based churn labeling.

## Learning Outcomes

This project demonstrates practical experience with:

- Retail transaction data analysis and data quality checks.
- Data cleaning and feature construction.
- Customer-level RFM analysis.
- Log transformation and feature standardization.
- K-Means clustering and Elbow Method analysis.
- Interpreting customer segments from cluster profiles.
- Rule-based churn analysis using customer Recency.
- Product popularity and low-frequency product analysis.
- Exporting analytical datasets to Excel.
- Communicating analytical findings through a Looker Studio dashboard.

## Dataset Reference

Chen, D., Sain, S. L., & Guo, K. (2012). *Data mining for the online retail industry: A case study of RFM model-based customer segmentation using data mining*. Journal of Database Marketing & Customer Strategy Management, 19, 197–208.

Dataset: [UCI Machine Learning Repository — Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)

---

*SegmaX is an academic customer analytics project developed for learning and portfolio purposes.*
