# Hotel Booking Cancellation Prediction

## Project Overview

This project aims to predict whether a hotel booking will be canceled or not using Machine Learning classification algorithms.

The project uses historical hotel booking data to identify patterns and build models that can predict booking cancellations.

## Dataset

- **Source:** [Hotel Reservations Dataset – Kaggle](https://www.kaggle.com/datasets/ahsan81/hotel-reservations-classification-dataset)
- **Original Records:** 36,275
- **Records After Cleaning:** 36,238
- **Original Features:** 19
- **Target Variable:** `booking_status`
  - `Canceled`
  - `Not_Canceled`

## Project Structure

```text
hotel-booking-cancellation-prediction/
│
├── data/
│   └── hotel_reservations_cleaned.csv
│
├── notebooks/
│   ├── data_understanding_eda.ipynb
│   ├── data_cleaning_preprocessing.ipynb
│   └── model_building_evaluation.ipynb
│
├── README.md
└── requirements.txt
```

## Project Workflow

### 1. Data Understanding & Exploratory Data Analysis (EDA)

- Loading and exploring the dataset.
- Understanding numerical and categorical features.
- Analyzing the target variable distribution.
- Visualizing patterns and relationships between features.
- Identifying potential outliers and unusual values.

### 2. Data Cleaning & Preprocessing

- Checking for missing values.
- Checking for duplicate records.
- Investigating unusual values.
- Removing 37 records with invalid arrival dates (29 February 2018).
- Keeping zero room prices because they may represent complementary bookings.
- Keeping zero-adult bookings because they may represent children-only bookings.
- Keeping rare child-count values because they were not confirmed to be data errors.
- Preparing the cleaned dataset for Machine Learning.

### 3. Model Building & Evaluation

The following steps were performed:

- Separating features (X) and target (y).
- Excluding `Booking_ID` because it is an identifier.
- Identifying numerical and categorical features.
- Applying One-Hot Encoding to categorical features.
- Applying Standard Scaling to numerical features for Logistic Regression.
- Splitting the dataset into training and testing sets (80% / 20%) using stratification.
- Training three classification algorithms.
- Comparing model performance using evaluation metrics.

## Machine Learning Models

Three classification algorithms were tested:

1. **Logistic Regression**
2. **Decision Tree Classifier**
3. **Random Forest Classifier**

## Class Distribution

The target variable distribution:

| Booking Status | Percentage |
|---|---:|
| Not_Canceled | 67.22% |
| Canceled | 32.78% |

The dataset has a moderate class imbalance. No resampling technique was applied, and stratified sampling was used to preserve the original class distribution in the training and testing sets.

## Model Comparison

The three models were evaluated on the same test dataset.

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 80.53% | 73.83% | 62.92% | 67.94% |
| Decision Tree | 86.15% | 78.44% | 79.63% | 79.03% |
| Random Forest | **89.85%** | **87.51%** | **80.51%** | **83.87%** |

*Precision, Recall, and F1-score refer to the Canceled class.*

## Final Model Selection

Based on the evaluation results, **Random Forest Classifier** was selected as the best-performing model.

It achieved:

- **Accuracy:** 89.85%
- **Precision:** 87.51%
- **Recall:** 80.51%
- **F1-score:** 83.87%

Random Forest achieved the highest Accuracy, Precision, Recall, and F1-score among the three tested models.

The F1-score was considered particularly important because the main objective is to identify canceled bookings while balancing Precision and Recall.

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Download the dataset from Kaggle.
4. Place the original dataset in the `data/` directory.
5. Run the notebooks in the following order:
   - `data_understanding_eda.ipynb`
   - `data_cleaning_preprocessing.ipynb`
   - `model_building_evaluation.ipynb`

## Conclusion

This project demonstrates a complete Machine Learning classification workflow, including data understanding, exploratory data analysis, data cleaning, preprocessing, model training, and evaluation.

Three classification algorithms were compared, and Random Forest achieved the best overall performance with 89.85% accuracy and an 83.87% F1-score for canceled bookings.
