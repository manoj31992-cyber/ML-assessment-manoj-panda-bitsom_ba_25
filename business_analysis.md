# Part B: Business Case Analysis

## B1. Problem Formulation

### (a) Machine Learning Formulation

This problem can be formulated as a supervised learning problem, where the goal is to predict the effectiveness of different promotions at a store level.

- Target Variable:
  Number of items sold (sales volume) per store per month.

- Candidate Input Features:
  - Store characteristics: location type (urban/semi-urban/rural), store size, footfall  
  - Promotion type: Flat Discount, BOGO, Free Gift, etc.  
  - Competition density  
  - Customer demographics  
  - Calendar features: month, seasonality, festivals, weekends  
  - Historical sales performance  
  - Past promotion effectiveness  

- Type of ML Problem:
  This is primarily a regression problem, as we are predicting a continuous value (items sold). It can also support a recommendation system.

### (b) Why Items Sold is a Better Target Variable

Using items sold (sales volume) is more reliable than revenue because:
- Revenue is influenced by pricing and discounts  
- Promotions like BOGO increase volume but reduce per-item revenue  
- It captures actual customer response  

This reflects the principle: the target variable must align with the business objective.

### (c) Alternative Modelling Strategy

Use segmented or hierarchical models:
- Separate models for urban, semi-urban, and rural stores  
- Or multi-level models with store-specific effects  

---

## B2. Data and EDA Strategy

### (a) Data Joining and Dataset Design

- Base: transactions table  
- Join store attributes via store_id  
- Join promotion details via promotion_id/date  
- Join calendar via date  

Final grain:
- One row = Store × Month  

Aggregations:
- Total items sold  
- Total transactions  
- Average basket size  
- Promotion type  

### (b) EDA

1. Sales by Promotion Type (Bar Chart)  
2. Time Series Trends (Line Chart)  
3. Store Segmentation (Box Plot)  
4. Correlation Heatmap  

### (c) Handling Imbalance

- Oversample promotion cases  
- Use weighted models  
- Ensure balanced training  

---

## B3. Model Evaluation and Deployment

### (a) Train-Test Split

- Time-based split (train on past, test on recent data)  
- Avoid random split due to data leakage  

Metrics:
- MAE  
- RMSE  
- R²  

### (b) Explaining Recommendations

Use feature importance (e.g., SHAP):
- December: seasonal demand → loyalty points  
- March: low demand → discounts  

### (c) Deployment Strategy

- Save model (.pkl)  
- Monthly data pipeline  
- Predict best promotion  
- Monitor performance  
- Retrain when needed
