# 🫀 Heart Disease Prediction using Machine Learning

## 📌 Overview
This project predicts the presence of heart disease in a patient based on various medical attributes.  
It uses **Random Forest Classifier** along with data preprocessing, feature scaling, and visualization techniques.

The dataset includes patient health metrics such as age, cholesterol, blood pressure, ECG results, and more.  
The final model can take **user input** to predict if the patient is likely to have heart disease.

---

## 📊 Dataset
The dataset used is `heart_disease_data.csv` which contains:
- **Numerical Features:** `age`, `trestbps` (resting BP), `chol` (cholesterol), `thalach` (max heart rate), `oldpeak` (ST depression).
- **Categorical Features:** `sex`, `cp` (chest pain type), `fbs` (fasting blood sugar), `restecg` (ECG results), `exang` (exercise-induced angina), `slope`, `ca` (number of major vessels), `thal`.
- **Target Variable:** `target` (1 = disease present, 0 = no disease).

---

## ⚙️ Features
- Data Cleaning & Preprocessing
- One-hot Encoding for Categorical Variables
- Standard Scaling for Numerical Features
- Exploratory Data Analysis (EDA) using **Matplotlib** & **Seaborn**
- Random Forest Classifier Model
- Cross-Validation for Model Evaluation
- **Interactive Prediction**: Enter patient details in the terminal to get predictions.

---

## 🛠️ Technologies Used
- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn (RandomForestClassifier, StandardScaler, train_test_split, cross_val_score)

---
## 🚀 How to Run

### 1️⃣ Clone the Repository

git clone https://github.com/yourusername/Heart-Disease-Prediction.git
cd Heart-Disease-Prediction

2️⃣ Install Dependencies
pip install -r requirements.txt

3️⃣ Run the Script
python heart_disease_prediction.py

4️⃣ Predict for New Patients
The program will prompt you to enter:

Prediction: Heart Disease Detected

## 📈 Model Performance
The model uses 10-fold cross-validation to measure accuracy.
Confusion Matrix and Classification Report are printed for detailed analysis.

## 📜 License
This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing
Feel free to fork this repository, open issues, and submit pull requests to improve the project.
