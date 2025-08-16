---

# 🏡 Boston House Price Prediction

This project demonstrates a simple **Linear Regression model** for predicting housing prices using the **Boston Housing dataset**.

---

## 📌 Features

* Load and explore the dataset with **Pandas**.
* Split the dataset into **training** and **testing** sets.
* Train a **Linear Regression model** using **scikit-learn**.
* Evaluate the model using **MSE** and **RMSE**.
* Make predictions for **custom input data**.

---

## 🛠️ Technologies Used

* Python 3
* NumPy
* Pandas
* Scikit-learn

---

## 📂 Project Structure

```
boston-housing-linear-regression/
│── Boston.CSV                  # Dataset  
│── MLO-Linear_Regression.py    # Main Python script  
│── README.md                   # Project documentation  
```

---

## 📊 Dataset

The dataset (`Boston.CSV`) contains the following housing features:

* **CRIM**: Per capita crime rate by town
* **ZN**: Proportion of residential land zoned for lots over 25,000 sq.ft.
* **INDUS**: Proportion of non-retail business acres per town
* **CHAS**: Charles River dummy variable (1 if tract bounds river, 0 otherwise)
* **NOX**: Nitric oxide concentration (parts per 10 million)
* **RM**: Average number of rooms per dwelling
* **AGE**: Proportion of owner-occupied units built before 1940
* **DIS**: Weighted distance to employment centers
* **RAD**: Index of accessibility to radial highways
* **TAX**: Full-value property tax rate per \$10,000
* **PTRATIO**: Pupil-teacher ratio by town
* **B**: 1000(Bk – 0.63)² (where Bk is the proportion of Black residents)
* **LSTAT**: Percentage of lower-status population
* **MEDV**: Median value of owner-occupied homes (**Target variable**)

---

## 🚀 How to Run

1. **Clone the repository**

   ```bash
   git clone https://github.com/vipunsanjana/boston-housing-linear-regression.git
   cd boston-housing-linear-regression
   ```

2. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

3. **Run the script**

   ```bash
   python MLO-Linear_Regression.py
   ```

---

## 📈 Example Prediction

```python
import numpy as np

arr = np.array([0.07, 17.6, 2.67, 0.678, 6.45, 67.54, 4.04, 1, 295, 15.3, 397.6, 4.85]).reshape(1, 12)
prediction = model.predict(arr)
print(prediction)
```

---

## ✅ Output

* Training accuracy score
* RMSE value
* Predictions on test data
* Prediction for custom input

---

## 📌 Future Improvements

* Experiment with other ML algorithms (Ridge, Lasso, Random Forest).
* Apply feature scaling & engineering.
* Add visualizations for predictions vs. actual values.

---

## 👨‍💻 Author

**Vipun Sanjana**
*Software Engineer | Full Stack | ML & DevOps*

---
