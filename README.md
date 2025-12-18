# Amazon Best Seller Prediction

A machine learning project that predicts Amazon best-selling products using classification algorithms and delivers actionable insights for e-commerce inventory optimization.

## 📊 Project Overview

This project analyzes **42,000+ Amazon products** to build a predictive model that identifies potential best sellers. The analysis challenges conventional assumptions about discount-driven sales by revealing that product quality metrics (reviews and ratings) are significantly more predictive than promotional strategies.

## 🎯 Business Problem

E-commerce platforms need to:
- Predict which products will become best sellers
- Optimize inventory management decisions
- Understand key drivers of product success
- Allocate marketing resources effectively

## 📁 Dataset

- **Source:** Amazon Products Sales Dataset (42K items)
- **Features:** Product ratings, reviews, pricing, promotional flags, delivery details
- **Target Variable:** `is_best_seller` (Binary classification)
- **Class Distribution:** Highly imbalanced (0.6% positive class)

### Key Features
- Product rating and total reviews
- Purchased last month (sales volume)
- Pricing (discounted vs. original)
- Promotional indicators (sponsored, coupons, best seller badge)
- Delivery and availability metrics

## 🔧 Technologies Used

- **Python 3.x**
- **Data Processing:** pandas, numpy
- **Machine Learning:** scikit-learn, XGBoost, LightGBM
- **Visualization:** matplotlib, seaborn
- **Model Evaluation:** ROC-AUC, confusion matrix, classification metrics

## 🚀 Installation & Setup

```bash
# Clone the repository
git clone <repository-url>

# Install required packages
pip install numpy pandas matplotlib seaborn scikit-learn xgboost lightgbm

# Run the Jupyter notebook
jupyter notebook amazon_bestseller_prediction.ipynb
```

## 📈 Methodology

### 1. Exploratory Data Analysis (EDA)
- Analyzed rating distributions across product categories
- Identified trending products and correlation patterns
- Discovered 4.3% correlation between discounts and purchases

### 2. Feature Engineering
Created three derived features:
- `review_rating_ratio`: Total reviews × Product rating
- `price_discount_ratio`: Discounted price / Original price
- `sales_per_review`: Purchase volume / Total reviews

### 3. Model Development
Compared three algorithms:
- **Random Forest Classifier**
- **XGBoost Classifier**
- **LightGBM Classifier** (Best performing)

### 4. Handling Class Imbalance
- Stratified train-test split
- Class weight balancing
- Cross-validation (5-fold)
- Custom threshold tuning

## 📊 Results

| Metric | Score |
|--------|-------|
| **Accuracy** | 99.27% |
| **F1 Score** | 0.47 |
| **Recall (Best Sellers)** | 49% |
| **AUC-ROC** | 0.95+ |

### Key Findings

✅ **Top 3 Predictive Features:**
1. Sales per review (6,496 importance score)
2. Price discount ratio (5,910 importance score)
3. Total reviews (4,516 importance score)

✅ **Business Insights:**
- Product reviews are **15x more predictive** than discount percentage
- Review count + ratings drive success more than promotional tactics
- Discount strategies show only **4.3% correlation** with sales volume
- Quality signals (reviews/ratings) matter more than price reductions

## 🎯 Model Performance

**Confusion Matrix:**
```
True Negatives:  8,446  |  False Positives: 34
False Negatives:    28  |  True Positives:  27
```

**Feature Importance Ranking:**
1. Sales per review
2. Price discount ratio
3. Total reviews
4. Review rating ratio
5. Discount percentage

## 💡 Business Recommendations

1. **Prioritize Quality Over Discounts:** Focus on building strong review profiles rather than aggressive pricing
2. **Inventory Optimization:** Stock products with high review counts and ratings
3. **Marketing Strategy:** Invest in customer satisfaction to drive organic reviews
4. **Predictive Planning:** Use model predictions for proactive inventory management

## 🔮 Future Improvements

- [ ] Incorporate text analysis of product titles/descriptions
- [ ] Add temporal features (seasonality, trends)
- [ ] Experiment with ensemble methods
- [ ] Deploy model as API for real-time predictions
- [ ] A/B testing framework for business validation

## 📂 Project Structure

```
├── amazon_bestseller_prediction.ipynb    # Main analysis notebook
├── best_seller_predictions.csv           # Model output
├── README.md                             # Project documentation
└── data/
    └── amazon_products_sales_data_cleaned.csv
```

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## 📧 Contact

**Kriti Singh**
- LinkedIn: [(https://www.linkedin.com/in/kriti-singh-21aaa81a0/)]
- Email: [kritis@wustl.edu]
- GitHub: [github.com/kritisingh96]

---

⭐ If you found this project helpful, please consider giving it a star!
