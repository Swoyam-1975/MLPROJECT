# Smart Healthcare Disease Prediction and Disease Analysis

A machine-learning theory project that explores a hospital admissions
dataset, performs disease-focused exploratory data analysis, and
compares classification models to predict a patient's medical condition.

## Project Overview

The project uses a hospital admissions dataset containing **55,500
records and 15 attributes**. It has two main components:

1.  **Disease analysis:** data inspection, cleaning, validation, and
    visualisation to understand patient demographics and the
    distribution of medical conditions.
2.  **Disease prediction:** training and evaluating supervised
    machine-learning classifiers to predict one of six medical
    conditions from selected demographic and admission details.

> **Important:** This is an academic demonstration of a machine-learning
> workflow. The dataset appears to be synthetic or randomly generated,
> and the reported prediction performance is not suitable for clinical
> decision-making.

## Diseases Covered

The target column, `Medical Condition`, contains six classes:

-   Arthritis
-   Asthma
-   Cancer
-   Diabetes
-   Hypertension
-   Obesity

## Dataset

The dataset file used in the project is:

``` text
healthcare_dataset.csv
```

It contains 15 columns, including:

-   Patient details: `Name`, `Age`, `Gender`, `Blood Type`
-   Admission and diagnosis details: `Medical Condition`,
    `Date of Admission`, `Admission Type`
-   Hospital details: `Doctor`, `Hospital`, `Room Number`
-   Billing and treatment details: `Insurance Provider`,
    `Billing Amount`, `Medication`, `Test Results`, `Discharge Date`

The original dataset has 55,500 rows. After removing 534 duplicate
records, **54,966 records** remain.

## Technologies and Libraries

The project was implemented in Python using Jupyter Notebook.

-   Python
-   Jupyter Notebook
-   Pandas --- data loading and manipulation
-   NumPy --- numerical operations
-   Matplotlib --- visualisation
-   Seaborn --- statistical plots
-   Scikit-learn --- preprocessing, model training, and evaluation

## Project Workflow

1.  **Load and inspect data** --- examine the dataset shape, columns,
    data types, summary statistics, and unique values.
2.  **Clean and validate data** --- check missing values, remove
    duplicates, convert date columns, standardise text fields, and
    inspect numerical values.
3.  **Explore the data** --- analyse age distribution, medical
    conditions by gender, numerical distributions, and correlations.
4.  **Engineer features** --- extract admission year, month, day, and
    weekday from `Date of Admission`.
5.  **Prepare model inputs** --- scale numerical features and one-hot
    encode categorical features through a reusable Scikit-learn
    preprocessing pipeline.
6.  **Split the data** --- use an 80:20 stratified train-test split with
    `random_state=42`.
7.  **Train classifiers** --- fit four supervised classification models.
8.  **Evaluate and compare** --- compare accuracy, weighted precision,
    weighted recall, and weighted F1 score.

### Features Used for Prediction

The model uses eight input features:

-   **Numerical:** `Age`, admission year, admission month, admission
    day, and admission weekday.
-   **Categorical:** `Gender`, `Blood Type`, and `Admission Type`.

`Medical Condition` is the prediction target. The report excludes fields
such as patient name, doctor, hospital, billing amount, room number,
medication, test results, and discharge date from the model inputs.

### Machine-Learning Models

-   Logistic Regression
-   Decision Tree
-   Random Forest
-   Gradient Boosting

## Reported Results

The models were evaluated on **10,994 test records**.

  ------------------------------------------------------------------------
  Model              Accuracy       Weighted       Weighted    Weighted F1
                                   Precision         Recall          Score
  ------------ -------------- -------------- -------------- --------------
  Logistic             0.1629         0.1638         0.1629         0.1601
  Regression                                                

  Decision             0.2369         0.2369         0.2369         0.2369
  Tree                                                      

  Random           **0.2764**     **0.2765**     **0.2764**     **0.2764**
  Forest                                                    

  Gradient             0.1696         0.1692         0.1696         0.1688
  Boosting                                                  
  ------------------------------------------------------------------------

**Random Forest** achieved the highest reported performance, with an
accuracy of **27.64%** and a weighted F1 score of **0.2764**.

These scores are modest. Since there are six nearly balanced target
classes, chance-level accuracy is approximately 16.7%. The results
indicate that the selected input features contain limited predictive
information about the target in this dataset.

## Installation

Make sure Python is installed. It is recommended to use a virtual
environment.

``` bash
# Create a virtual environment (optional)
python -m venv .venv

# Activate on Windows
.venv\Scripts\activate

# Activate on macOS/Linux
source .venv/bin/activate

# Install the required libraries
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## Running the Project

1.  Clone or download this project repository.

2.  Place `healthcare_dataset.csv` in the location expected by the
    notebook.

3.  Start Jupyter Notebook:

    ``` bash
    jupyter notebook
    ```

4.  Open the project's `.ipynb` notebook.

5.  Run the notebook cells in order, from data loading through model
    evaluation.

**Note:** The report identifies the dataset filename but does not
specify the notebook filename or repository folder structure. Update the
instructions above if your actual filenames or paths differ.

## Key Findings

-   The original dataset contained no missing values.
-   A total of 534 duplicate rows were removed.
-   No IQR outliers were reported for Age, Billing Amount, or Room
    Number.
-   106 records had negative billing amounts; these were retained and
    flagged as a data-quality concern.
-   The six medical-condition classes and gender groups were represented
    in nearly equal numbers.
-   Correlations among Age, Billing Amount, and Room Number were
    approximately zero.
-   Random Forest performed best among the four evaluated classifiers,
    but its performance was not sufficient for clinical use.

## Limitations

-   The dataset appears to be synthetic or randomly generated rather
    than genuine clinical data.
-   Only eight input features were used.
-   Hyperparameter tuning and cross-validation were not performed.
-   The report presents aggregate evaluation metrics rather than
    per-class metrics and confusion matrices.
-   Negative billing values were retained without further investigation.

## Future Improvements

Possible extensions include:

-   Evaluate the workflow on real, anonymised clinical data containing
    symptoms, laboratory values, and vital signs.
-   Perform hyperparameter tuning with cross-validation.
-   Examine per-class performance using confusion matrices and
    classification reports.
-   Analyse feature importance.
-   Save the trained preprocessing and model pipeline using `joblib`.
-   Build a simple web application for demonstration.
-   Extend the analysis to predict length of stay or billing amount.

## Project Information

**Project title:** Smart Healthcare Disease Prediction and Disease
Analysis\
**Project type:** Machine Learning Theory Project\
**Institution:** Silicon University, Bhubaneswar\
**Contributors:** - Swoyamshree Mohanty --- B.Tech. (CSE), 5th
Semester - Ayush Panda --- B.Tech. (CSE), 5th Semester

## Disclaimer

This project is intended for academic learning and demonstration only.
It is not a medical diagnostic tool and must not be used to diagnose,
treat, or make healthcare decisions for any person.
