# 🛒 E-Commerce Order Disruption Predictor

A complete data science project that analyzes 1,200 online store orders and builds a machine learning model to predict whether an order will be **cancelled or returned** before it ships.

## 📌 Project Overview

E-commerce stores lose significant revenue to order cancellations and returns. This project explores a year-and-a-half of order data to uncover *why* disruptions happen and builds a Random Forest classifier that flags high-risk orders using only information available at checkout — payment method, marketing channel, price, and cart details.

**Key result:** The model achieves a **ROC-AUC of ~0.62**, meaningfully outperforming random guessing, by picking up on real patterns like payment method risk and marketing channel quality.

## 🎯 What This Project Covers

| Task | Description |
|------|-------------|
| **1. Data Understanding** | Loaded and profiled 1,200 orders across 14 columns — products, prices, payment methods, and order status |
| **2. Data Cleaning** | Handled missing coupon codes, verified zero duplicates, engineered features (`OrderMonth`, `UsedCoupon`, `IsDisrupted`) |
| **3. Exploratory Analysis** | Calculated disruption rates by payment method and referral source, checked for price outliers |
| **4. Visualization** | Built a 4-panel dashboard plus a monthly revenue trend chart |
| **5. Predictive Modeling** | Trained and evaluated a Random Forest classifier to predict order disruption risk |

## 📊 Key Findings

- **~44%** of orders in the dataset end up cancelled or returned
- **Payment method matters most:** Cash and Gift Card orders disrupt nearly **2x more often** than Credit Card orders
- **Marketing channel quality varies:** Instagram-driven orders disrupt more than Referral-driven orders
- Order value, cart size, and seasonality (holiday months) add smaller but measurable effects

## 🛠️ Tech Stack

- **Python 3.10+**
- **pandas** / **numpy** — data manipulation
- **matplotlib** / **seaborn** — visualization
- **scikit-learn** — Random Forest classifier, train/test split, cross-validation

## 🔮 Future Improvements

- Incorporate customer-level purchase history (repeat buyer flag, past return rate)
- Add delivery time / shipping carrier data
- Experiment with gradient boosting models (XGBoost, LightGBM)
- Deploy as a simple web app for real-time order risk scoring


*Built as part of a data science portfolio project — feedback and contributions welcome!*
