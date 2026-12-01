# E-Commerce Product Delivery Prediction

## Project Overview

This project aims to predict whether products ordered from an international e-commerce company will be delivered on time or delayed.

It uses customer information, product characteristics, and logistics-related attributes to identify patterns associated with shipment delays. Exploratory Data Analysis (EDA) and multiple Machine Learning classification algorithms are used to analyze delivery performance and predict shipment status.

## Dataset Description

The dataset `E_Commerce.csv` contains **10,999 records and 12 features** related to customers, products, and shipments.

### Features

| Feature | Description |
|---|---|
| ID | Unique identification number |
| Warehouse_block | Warehouse distribution block (A, B, C, D, F) |
| Mode_of_Shipment | Shipping method (Ship, Flight, Road) |
| Customer_care_calls | Number of customer inquiries regarding shipment |
| Customer_rating | Customer satisfaction rating (1–5) |
| Cost_of_the_Product | Product cost in USD |
| Prior_purchases | Number of previous purchases |
| Product_importance | Product priority (Low, Medium, High) |
| Gender | Customer gender |
| Discount_offered | Discount percentage |
| Weight_in_gms | Product weight in grams |
| Reached.on.Time_Y.N | Target variable: 1 = Delayed, 0 = On Time |

## Data Preprocessing

- Checked for missing values and duplicate records.
- Removed the ID column as it does not contribute meaningful predictive information.
- Encoded categorical variables using LabelEncoder.
- Separated independent features and the target variable.
- Split the dataset into training and testing sets.

## Exploratory Data Analysis (EDA)

EDA was performed to understand the relationship between product characteristics, logistics, and customer behavior.

### Key Insights

**1. Product Analysis**
- Products weighing between 2,500g and 3,500g showed comparatively better on-time delivery performance.
- Heavier products showed a higher incidence of delivery delays.
- Higher-priced products, particularly those above $250, showed more delivery delays.

**2. Logistics Analysis**
- Warehouse F handled the highest shipment volume.
- Ship was the most frequently used transportation mode, followed by Flight and Road.
- Delivery performance was relatively similar across warehouse blocks and shipping modes.

**3. Customer Behavior Analysis**
- Most customers made 3–4 customer care calls regarding their shipments.
- Higher customer care calls were associated with delayed deliveries.
- Products with discounts above 10% showed comparatively better on-time delivery performance.
- Gender showed no significant difference in delivery timeliness.

## Machine Learning Models

Four classification algorithms were implemented and evaluated:

1. Decision Tree Classifier
2. Random Forest Classifier
3. K-Nearest Neighbors (KNN)
4. Logistic Regression

Hyperparameter tuning was performed for tree-based models using GridSearchCV with 5-fold cross-validation.

### Model Performance Comparison

| Model | Training Accuracy | Testing Accuracy | Weighted Precision | Weighted Recall | Weighted F1-Score |
|---|---:|---:|---:|---:|---:|
| Decision Tree | 69.13% | **69.00%** | 0.80 | 0.69 | 0.68 |
| Random Forest | 72.53% | 68.00% | 0.75 | 0.68 | 0.68 |
| KNN | 77.83% | 65.00% | 0.66 | 0.65 | 0.66 |
| Logistic Regression | 63.56% | 63.00% | 0.64 | 0.63 | 0.63 |

### Best Performing Model

The **Decision Tree Classifier** achieved the highest testing accuracy of **69%** among the four evaluated models.

- Achieved a recall of 0.97 for class 0 (on-time deliveries).
- Maintained a small difference between training and testing accuracy.
- Hyperparameter tuning helped control model complexity and reduce overfitting.

## Tech Stack

- **Programming Language:** Python 3
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Development Environment:** Jupyter Notebook

## Repository Structure

```text
E-Commerce-Product-Delivery-Prediction/
│
├── E_Commerce.csv
├── E-Commerce_Product_Delivery_Prediction.ipynb
├── E-Commerce_Product_Delivery_Prediction_Updated-v2.pdf
├── description.md
└── README.md
```

## Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd E-Commerce-Product-Delivery-Prediction
```

### 2. Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 3. Run the Notebook

```bash
jupyter notebook
```

Open `E-Commerce_Product_Delivery_Prediction.ipynb` and execute the cells.

Make sure the dataset `E_Commerce.csv` is available in the project directory.

## Conclusion

This project demonstrates the application of Machine Learning techniques to predict e-commerce product delivery performance.

Among the four evaluated classification algorithms, the Decision Tree Classifier achieved the best test accuracy of 69%. The analysis also highlighted relationships between product characteristics, customer behavior, and delivery delays.

The project provides a baseline for further improvements through feature engineering, model optimization, and advanced classification techniques.