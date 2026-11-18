# Customer Personality Segmentation using Unsupervised Clustering

A data science and machine learning project performing unsupervised customer segmentation, behavioral profiling, and persona-driven marketing strategy on retail customer transaction and demographic data.

---

## 1. Project Overview & Notebook Versions

This repository contains two versions of the customer segmentation analysis:
* **`customer-segmentation-clustering.ipynb` (v1 Baseline):** The original notebook demonstrating initial EDA, Label Encoding, standard PCA, and baseline clustering experiments.
* **`customer-segmentation-clustering_v2.ipynb` (v2 Production & Review Edition):** The fully revised, interview-ready edition addressing 13 critical data science, mathematical, and coding flaws. It incorporates robust date parsing, one-hot encoding, VIF-driven feature selection, multi-metric cluster evaluation (Elbow, Silhouette, Calinski-Harabasz, textbook Dunn Index), Ward hierarchical clustering, DBSCAN diagnosis, empirical persona tables, and stability checks.

See [CHANGES.md](file:///d:/placement%20drive%202026/projects/Customer-Segmentation-using-Clustering-main/CHANGES.md) for the complete before/after audit trail of all 13 fixes.

---

## 2. Dataset Information, Source & License

* **Dataset Name:** Customer Personality Analysis
* **Original Publisher / Curators:** Dr. Omar Romero-Hernandez (collected for academic research); hosted and shared on Kaggle by Akash Patel.
* **Dataset License:** **CC0: Public Domain** (Open for academic, commercial, and research use without restriction).
* **Summary:** 2,240 customer records across 29 attributes covering customer demographics, two-year spending across 6 categories (Wines, Fruits, Meat, Fish, Sweets, Gold), campaign response indicators, and purchasing channels (Web, Catalog, Store).

---

## 3. How to Set Up and Run the Project

### Prerequisites
* Python 3.10 or 3.11 installed.

### Step 1: Clone or Navigate to the Repository
```bash
cd Customer-Segmentation-using-Clustering-main
```

### Step 2: Create and Activate a Virtual Environment
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Pinned Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Download the Dataset
If `marketing_campaign.csv` is not already in your working directory, download the authentic tab-separated file:
```powershell
# Windows PowerShell
curl.exe -s -o marketing_campaign.csv "https://raw.githubusercontent.com/krishna-aditi/customer-segmentation-and-profiling/main/marketing_campaign.csv"
```
*(Or download directly from Kaggle: [Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis) and place `marketing_campaign.csv` in the root folder).*

### Step 5: Run the Notebook
Launch Jupyter Notebook or JupyterLab:
```bash
jupyter notebook
```
Open and run **`customer-segmentation-clustering_v2.ipynb`** from top to bottom.

---

## 4. Final Customer Segments Summary (k=4)

| Segment Name | % Base | Avg Income | Avg Spend | Avg Children | Primary Channels & Behaviors |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Cluster 0: Budget Families & Deal Seekers** | 39.7% | \$36,523 | \$103 | 1.27 | In-store shoppers, price-sensitive, loss-leader targets |
| **Cluster 1: Affluent Web Families** | 25.7% | \$58,217 | \$767 | 1.18 | Heavy online shoppers (6.47 web orders), discount hunters (3.86 deals) |
| **Cluster 2: Elite Connoisseurs / Luxury Spenders** | 26.3% | \$75,852 | \$1,360 | 0.22 | Empty-nesters, heavy catalog (5.97) & store buyers (8.43), high promo response (0.91) |
| **Cluster 3: Young Low-Income Shoppers** | 8.2% | \$30,535 | \$134 | 1.01 | Youngest demographic (38.1 yrs), early career, mobile-first nurturing targets |

---

## 5. Repository License
This codebase is released under the **MIT License**.
