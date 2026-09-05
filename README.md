## Overview
Effectively forecasting guest satisfaction before their stay is a considerable challenge for short-term rental platforms like Airbnb[cite: 1]. This project develops an intelligent predictive framework that estimates the overall review score of a property using a diverse set of host and property-related features[cite: 1]. The system enables data-driven decision-making and operational resilience in digital tourism[cite: 1].

## Methodology & Architecture
*   **Data Pipeline:** Processed a Kaggle dataset ("Properties for Rent Online") containing pricing, geolocation, amenities, and host responsiveness[cite: 1]. The pipeline included median imputation, Label Encoding, StandardScaler, and feature selection via `SelectKBest` (retaining the top 25 features)[cite: 1].
*   **Modelling:** Conducted a comprehensive comparative analysis of multiple algorithms, including:
    *   Tree-based Ensembles: XGBoost, CatBoost, Random Forest, Extra Trees, HistGradientBoosting[cite: 1].
    *   Distance-based: K-Nearest Neighbors (KNN)[cite: 1].
    *   Deep Learning: Convolutional Neural Network (CNN) and Multi-Layer Perceptron (MLP)[cite: 1].

## Key Results
*   **Optimal Performance:** **XGBoost Regressor** outperformed all models, achieving an **$R^2$ score of 0.9135** and an RMSE of 0.2196[cite: 1].
*   **Ensemble Superiority:** Tree-based models (CatBoost, Random Forest) consistently scored above 0.91 $R^2$, demonstrating their strong capability to model complex, nonlinear relationships in structured tabular data[cite: 1].
*   **Efficiency:** Histogram-Based Gradient Boosting (HGBR) significantly improved training speed and memory efficiency compared to classic Gradient Boosting ($R^2$ 0.9110 vs. 0.8775)[cite: 1].

## Tech Stack
*   **Machine Learning:** Scikit-Learn, XGBoost, CatBoost[cite: 1]
*   **Deep Learning:** TensorFlow/Keras (1D CNN, MLP)[cite: 1]
*   **Data Processing:** Pandas, NumPy[cite: 1]
