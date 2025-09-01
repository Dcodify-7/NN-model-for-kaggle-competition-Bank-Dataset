# Binary Classification with a Bank Dataset

## Project Overview
This project implements a deep neural network to predict whether a customer will respond positively (`y=1`) in a banking dataset. The project focuses on preprocessing, model training, evaluation, and producing high-quality predictions for a Kaggle competition.

**Dataset:** [Kaggle Playground Series S5E8](https://www.kaggle.com/competitions/playground-series-s5e8/data)

**Task:** Binary classification (customer response)

---

## Data Preprocessing
- Dropped `id` column.
- Split features into categorical and numeric columns.
- **One-Hot Encoding** for categorical variables (drop first to avoid multicollinearity).
- **StandardScaler** for numeric features.
- Train/Validation split: 80/20

---

## Model Architecture
- **Input layer:** matching the number of features
- **Hidden layers:**  
  - Layer 1: 256 units, ReLU, BatchNorm, Dropout 0.4  
  - Layer 2: 128 units, ReLU, BatchNorm, Dropout 0.3  
  - Layer 3: 64 units, ReLU  
- **Output layer:** 1 unit, Sigmoid activation  

**Optimizer:** Adam  
**Loss function:** Binary Crossentropy  
**Metric:** AUC  

**Callback:** EarlyStopping (monitor validation AUC)

---

## Training Results
- **Validation AUC:** 0.9640  
- ROC curve indicates excellent discrimination between positive and negative classes.  
- Model converged efficiently with minimal overfitting.

---

## Plots
- AUC per epoch  
- ROC curve

*Plots available in the `notebooks` folder.*

---

## Key Takeaways
- One-hot encoding ensures categorical features are handled correctly.  
- Scaling numeric features accelerates neural network convergence.  
- BatchNormalization and Dropout improve stability and generalization.  
- EarlyStopping prevents unnecessary training and overfitting.

---

## Files
- `train.csv` / `test.csv` – Dataset  
- `main.ipynb` – Complete project notebook  
- `submission.csv` – Kaggle submission
