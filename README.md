**Titanic Survival Prediction**
A machine learning project that predicts whether a Titanic passenger survived, using Logistic Regression.

**Problem**
Given passenger details such as class, sex, age, family members on board, fare and port of embarkation, predict whether the passenger survived.

**Dataset**
Source: Kaggle Titanic competition (train.csv, test.csv)
Target: Survived (0 = did not survive, 1 = survived)
Features used: Pclass, Sex, Age, SibSp, Parch, Fare, Embarked
**What I did**
Loaded the training and test data and checked shape, columns and missing values.
Filled missing values: median for Age and Fare, most frequent value for Embarked.
Converted Sex and Embarked into numeric columns using one-hot encoding.
Split the training data into 80% training and 20% validation sets (stratified).
Applied feature scaling with StandardScaler.
Trained a Logistic Regression model.
Evaluated it using accuracy, precision, recall and a confusion matrix.
Retrained the final model on all training data and generated predictions for the test set (submission.csv).

**Results**
Validation accuracy: 0.80%
Precision: 0.793 | Recall: 0.666

**Limitations and future work**
Only one model was used; future work could compare KNN, Naive Bayes and Random Forest.
Future work could add new features such as passenger title and family size.
