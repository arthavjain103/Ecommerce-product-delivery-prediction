# E-Commerce Product Delivery Prediction

![Banner](https://globalskylogistics.com/wp-content/uploads/2018/04/THE-CHANGING-NATURE-OF-E-COMMERCE-DELIVERY.jpg)

## Project Overview
This project predicts whether products ordered from an international e-commerce company selling electronics will reach customers on time. Beyond binary classification, the analysis explores logistical variables, product attributes, and customer behavior patterns to uncover the primary drivers behind shipment delays.[cite: 1, 20]

---

## Dataset Description
The dataset (`E_Commerce.csv`) contains **10,999 records** across **12 variables** with zero missing or duplicate entries. During preprocessing, the `ID` column was dropped as a non-predictive index, and categorical features (`Warehouse_block`, `Mode_of_Shipment`, `Product_importance`, `Gender`) were encoded using `LabelEncoder`.[cite: 1, 2, 3, 10]

| Variable | Data Type | Description |
| :--- | :--- | :--- |
| `ID` | Integer | Unique customer identification number (dropped prior to modeling) |
| `Warehouse_block` | Categorical | Warehouse distribution blocks (`A`, `B`, `C`, `D`, `F`) |
| `Mode_of_Shipment` | Categorical | Shipping method used (`Ship`, `Flight`, `Road`) |
| `Customer_care_calls` | Integer | Number of customer inquiry calls regarding the shipment (`2` to `7`) |
| `Customer_rating` | Integer | Customer satisfaction rating from `1` (Lowest/Worst) to `5` (Highest/Best) |
| `Cost_of_the_Product` | Integer | Cost of the product in US Dollars (`$96` to `$310`) |
| `Prior_purchases` | Integer | Total number of previous purchases made by the customer (`2` to `10`) |
| `Product_importance` | Categorical | Categorized priority level (`low`, `medium`, `high`) |
| `Gender` | Categorical | Customer gender (`F`, `M`) |
| `Discount_offered` | Integer | Percentage discount applied to the product (`1%` to `65%`) |
| `Weight_in_gms` | Integer | Product weight in grams (`1,001g` to `7,846g`) |
| `Reached.on.Time_Y.N` | Integer | **Target Variable:** `1` = Delayed (Not on time), `0` = Delivered on time[cite: 1, 2, 3, 21] |

---

## Exploratory Data Analysis (EDA) & Key Insights

### 1. Product Properties
* **Weight (`Weight_in_gms`):** Shipment volume is concentrated in the `1,000–2,000g` and `4,000–6,000g` ranges. Products weighing between `2,500g` and `3,500g` show higher on-time delivery rates, whereas items heavier than `4,500g` experience noticeably higher delays.[cite: 5, 8]
* **Cost (`Cost_of_the_Product`):** Most products are priced between `$150–$200` and `$225–$275`. Items costing more than `$250` have a higher incidence of late delivery.[cite: 5, 8]
* **Importance (`Product_importance`):** The majority of inventory falls under `low` or `medium` importance, with minimal variance in on-time performance across priority tiers.[cite: 5, 8]

### 2. Logistics & Warehouse Operations
* **Warehouse & Mode:** Warehouse `F` handles the highest volume (~3,500 shipments), while blocks `A` through `D` are evenly distributed. `Ship` is the dominant transit mode (~7,500 shipments compared to ~2,000 each for `Flight` and `Road`), suggesting Warehouse `F` operates near a major seaport.[cite: 5, 6]
* **Transit Impact:** The ratio of on-time to delayed deliveries remains consistent across all warehouse blocks and shipping modes, indicating that carrier mode and warehouse origin alone do not drive delays.[cite: 8]

### 3. Customer Behavior & Experience
* **Customer Care Calls:** Most customers place `3` to `4` inquiry calls. Higher call frequencies correlate positively with product cost and inversely with on-time delivery, reflecting increased customer follow-up when expensive orders are delayed.[cite: 6, 9, 11, 12]
* **Discounts:** Products with `0–10%` discounts have a significantly higher rate of late delivery, whereas items discounted above `10%` are delivered on time at a much higher rate.[cite: 9]
* **Customer Loyalty & Demographics:** Customers with higher `Prior_purchases` exhibit higher on-time delivery counts, reinforcing repeat purchasing behavior. Customer `Gender` (50.4% Female, 49.6% Male) shows no correlation with delivery timeliness.[cite: 4, 7, 9]

---

## Machine Learning Methodology & Results

The dataset was split into training and testing sets (2,200 test samples: 908 on-time, 1,292 delayed). Four classification algorithms were trained and evaluated, with `GridSearchCV` (5-fold cross-validation) applied to tune the tree-based models.[cite: 12, 13, 14, 15, 17]

### Model Performance Comparison

| Model | Hyperparameters | Train Accuracy | Test Accuracy | Weighted Precision | Weighted Recall | Weighted F1-Score |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Decision Tree Classifier** | `criterion='gini'`, `max_depth=6`, `min_samples_leaf=6`, `min_samples_split=2`, `class_weight='balanced'` | 69.13% | **69.00%** | 0.80 | 0.69 | 0.68 |
| **Random Forest Classifier** | `criterion='gini'`, `max_depth=8`, `min_samples_leaf=8`, `min_samples_split=2` | 72.53% | **68.00%** | 0.75 | 0.68 | 0.68 |
| **K-Nearest Neighbors (KNN)** | Default parameters | 77.83% | **65.00%** | 0.66 | 0.65 | 0.66 |
| **Logistic Regression** | Default parameters | 63.56% | **63.00%** | 0.64 | 0.63 | 0.63[cite: 13, 14, 15, 17] |

### Key Modeling Takeaways
* **Best Performing Model:** The tuned **Decision Tree Classifier** achieved the highest test accuracy (**69%**) and strongest recall on on-time deliveries (`0.97` for class `0`), making it the most reliable baseline model for identifying timely shipments without overfitting.[cite: 17, 19]
* **Overfitting Control:** While **KNN** achieved the highest training accuracy (`77.83%`), its test accuracy dropped to `65%`, whereas `GridSearchCV` depth constraints kept **Decision Tree** and **Random Forest** generalization tightly aligned with their training scores.[cite: 13, 14, 15, 17]

---

## Tech Stack & Libraries
* **Language:** Python 3[cite: 1]
* **Data Manipulation:** `pandas`, `numpy`[cite: 1]
* **Data Visualization:** `matplotlib`, `seaborn`[cite: 1]
* **Machine Learning:** `scikit-learn` (`LabelEncoder`, `train_test_split`, `GridSearchCV`, `DecisionTreeClassifier`, `RandomForestClassifier`, `LogisticRegression`, `KNeighborsClassifier`, `classification_report`, `confusion_matrix`)[cite: 10, 12, 13, 14, 15]

---

## Repository Structure
```text
├── E_Commerce.csv                                   # Raw dataset (10,999 records, 12 features)
├── E-Commerce_Product_Delivery_Prediction.ipynb     # Full EDA, preprocessing, model training & evaluation notebook
├── description.md                                   # Project summary and data dictionary
└── README.md                                        # Project documentation
```[cite: 1, 2, 20, 21]

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd <repository-folder>