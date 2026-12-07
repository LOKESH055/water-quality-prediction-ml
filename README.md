Water Quality Prediction and Analysis Using Machine Learning

Project Overview

This project is about predicting whether water is safe for drinking or not using Machine Learning. It uses different water quality measurements, such as pH, hardness, solids, and other chemical properties, to predict water potability.

I developed this project as part of the VOIS AICTE Batch 2 (2026–2027) program. Through this project, I got practical experience in working with datasets, cleaning data, visualizing information, and building Machine Learning models using Python.

Dataset

For this project, I used a water quality dataset containing 3,276 water samples and 10 columns.

The dataset includes the following features:

- pH
- Hardness
- Solids
- Chloramines
- Sulfate
- Conductivity
- Organic Carbon
- Trihalomethanes
- Turbidity
- Potability (Target)

The potability column tells us whether the given water sample is classified as potable (1) or non-potable (0).

Technologies Used

I used the following tools and libraries to complete this project:

- Python – Main programming language.
- Pandas – For handling and analyzing the dataset.
- NumPy – For numerical operations.
- Matplotlib – For creating graphs and visualizations.
- Scikit-learn – For building and evaluating Machine Learning models.
- Jupyter Notebook – For writing and executing the code.
- Joblib – For saving trained models and using them later for predictions.

Machine Learning Algorithms

I implemented and compared three Machine Learning algorithms:

1. Logistic Regression – Used as a basic classification model.
2. Decision Tree Classifier – Used to make predictions based on different conditions.
3. Random Forest Classifier – Used to combine multiple decision trees and improve prediction performance.

Project Workflow

I followed these steps while developing the project:

1. Data Loading and Exploration – Loaded the dataset and understood its structure.
2. Data Cleaning and Preprocessing – Checked for missing values and handled them using suitable techniques.
3. Data Visualization – Created graphs to understand the data and its patterns.
4. Train-Test Split – Divided the dataset into 80% training data and 20% testing data.
5. Model Training – Trained the three Machine Learning algorithms.
6. Model Evaluation – Compared the models using different evaluation metrics.
7. Feature Importance Analysis – Identified which water quality features contribute more to the predictions.
8. New Water Sample Prediction – Tested the trained model with new water quality values.

Evaluation Metrics

To understand how well the models perform, I used the following evaluation metrics:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

These metrics helped me compare the models and understand their prediction performance.

How to Run the Project

1. Clone or download this GitHub repository.
2. Install the required Python libraries.
3. Open the project in Jupyter Notebook.
4. Run all the cells in the notebook one by one.
5. Enter new water quality measurements to get a potability prediction.

Installation

Install the required libraries using the following command:

pip install pandas numpy matplotlib scikit-learn joblib jupyter

Disclaimer

This project is developed for learning and educational purposes as part of my AI and Machine Learning journey. The predictions are based on the available dataset and cannot guarantee that water is safe for drinking. Actual drinking water safety should always be confirmed through certified laboratory testing.
