# Hotel Booking Cancellation Prediction

## Project Overview
This project aims to predict whether a hotel booking will be canceled or not using Machine Learning.

The project uses historical hotel booking data to identify patterns that may help predict booking cancellations.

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
│   ├── 01_data_understanding_eda.ipynb
│   ├── 02_data_cleaning_preprocessing.ipynb
│   └── 03_model_building_evaluation.ipynb
│
├
│
├── README.md
├── requirements.txt

```

## Project Workflow

### 1. Data Understanding & Exploratory Data Analysis (EDA)
- Loading and exploring the dataset.
- Understanding numerical and categorical features.
- Checking the target variable distribution.
- Visualizing patterns and relationships between features.
- Identifying potential outliers and unusual values.

### 2. Data Cleaning & Preprocessing
- Checking for missing values.
- Checking for duplicate records.
- Investigating unusual values.
- Removing 37 records with invalid arrival dates (29 February 2018).
- Keeping zero room prices and zero-adult bookings because they may represent valid booking situations.
- Preparing the cleaned dataset for Machine Learning.

### 3. Model Building & Evaluation
- Separating features (X) and target (y).
- Excluding `Booking_ID` because it is an identifier.
- Identifying numerical and categorical features.
- Applying One-Hot Encoding to categorical features.
- Splitting the data into training and testing sets (80% / 20%).
- Building a Decision Tree Classifier.
- Evaluating model performance using:
  - Accuracy
  - Precision
  - Recall
  - F1-score
  - Confusion Matrix

## Class Distribution

The target variable distribution is:

| Booking Status | Percentage |
|---|---:|
| Not_Canceled | 67.22% |
| Canceled | 32.78% |

Although the dataset has a moderate class imbalance, no resampling technique was applied in the baseline model. The original class distribution was preserved, and the data was split using stratification.

## Model Performance

The baseline Decision Tree Classifier achieved the following results on the test set:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 86.15% |
| Precision (Canceled) | 78.44% |
| Recall (Canceled) | 79.63% |
| F1-score (Canceled) | 79.03% |

These results provide a baseline for predicting hotel booking cancellations.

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
4. Place the dataset in the `data/` directory.
5. Run the notebooks in the following order:
   - `01_data_understanding_eda.ipynb`
   - `02_data_cleaning_preprocessing.ipynb`
   - `03_model_building_evaluation.ipynb`

## Conclusion

This project demonstrates a complete basic Machine Learning workflow, starting from data understanding and cleaning, followed by preprocessing, model training, and evaluation.

The Decision Tree Classifier achieved 86.15% accuracy and an F1-score of 79.03% for the canceled bookings class.
