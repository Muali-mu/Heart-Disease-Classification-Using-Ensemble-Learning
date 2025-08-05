## 🫀 Heart Disease Prediction using Ensemble Learning

This project involves predicting heart disease using a dataset with 270 samples and 14 features. The goal is to compare different machine learning ensemble techniques and evaluate their performance.

### 📊 Dataset Overview
- **Dataset**: Heart Disease (270 samples × 14 features)
- **Target**: 0 (No disease), 1 (Disease)
- **Split**: 80% Training, 20% Testing

### ✅ Models Applied

1. **Random Forest**
   - Bagging technique
   - Trained multiple decision trees on different subsets of the data
   - Aggregated predictions via majority voting

2. **Gradient Boosting**
   - Boosting technique
   - Sequentially trained weak learners where each learner tries to fix the errors of the previous one

3. **AdaBoost**
   - Adaptive Boosting technique
   - Focused more on misclassified samples by adjusting weights

4. **Stacking**
   - Combined multiple base models (e.g., Random Forest, Gradient Boosting, AdaBoost)
   - Used a meta-model (e.g., Logistic Regression) to learn from base model predictions

### 📉 Confusion Matrix Results

| Model             | Accuracy | Confusion Matrix     |
|------------------|----------|-----------------------|
| Random Forest     | ~80%     | [[29, 4], [7, 14]]     |
| Gradient Boosting | ~76%     | [[28, 5], [8, 13]]     |
| AdaBoost          | ~89%     | [[33, 0], [6, 15]]     |
| Stacking          | ~89%     | [[31, 2], [4, 17]]     |

> Note: Evaluation based on the 20% test split (54 samples).

### 📌 Libraries Used
- `sklearn` for models and metrics
- `matplotlib` and `seaborn` for visualization

### 📁 Confusion Matrix Visualization
The models' performance was visualized using confusion matrices to better understand true/false predictions for both classes.
