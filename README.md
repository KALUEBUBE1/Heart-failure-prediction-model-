# Heart-failure-prediction-model-
This project aims to build predictive models for heart failure death events based on clinical records. The analysis involves data loading, exploratory data analysis (EDA), data preprocessing, and training several machine learning models to predict DEATH_EVENT.

## Dataset

- **Source**: [Kaggle -- Heart Failure Prediction Dataset](https://www.kaggle.com/code/karnikakapoor/heart-failure-prediction-ann/input)
- **Features**: `age`, `anaemia`, `creatinine_phosphokinase`, `diabetes`, `ejection_fraction`, `high_blood_pressure`, `platelets`, `serum_creatinine`, `serum_sodium`, `sex`, `smoking`, `time`
- **Target**: `DEATH_EVENT` (binary classification)
## Tech Stack

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- scikit-learn (Logistic Regression,Support Vector Machine,K_nearest Neighbour)
## Results:
Logistic Regression generally performed best among the evaluated models, showing the highest accuracy on both the test set and during cross-validation, along with a good balance of precision and recall for the target `DEATH_EVENT`.

### Outliers
*   A number of outliers were spotted in several features (`age`, `creatinine_phosphokinase`, `ejection_fraction`, `platelets`, `serum_creatinine`, `serum_sodium`, `time`). However, in medical datasets, unusual values might reflect genuinely severe patient conditions and are crucial for prediction, so not all outliers were removed.
