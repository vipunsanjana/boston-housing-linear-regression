
# 🏡 Boston House Price Prediction

This project demonstrates a simple **Linear Regression model** to predict housing prices using the **Boston Housing dataset**.

## 📌 Features
- Load and explore the dataset with **pandas**.
- Split the dataset into **training** and **testing** sets.
- Train a **Linear Regression model** using scikit-learn.
- Evaluate the model using **MSE** and **RMSE**.
- Make predictions for custom input data.

## 🛠️ Technologies Used
- Python 3
- NumPy
- Pandas
- Scikit-learn

## 📂 Project Structure
```

boston-housing-linear-regression/
│── Boston.CSV                  # Dataset (Boston.CSV)
│── MLO-Linear_Regression.py   # Main Python script
│── README.md              # Project documentation

````

## 📊 Dataset
The dataset (`Boston.CSV`) contains housing features such as:
- CRIM, ZN, INDUS, CHAS, NOX, RM, AGE, DIS, RAD, TAX, PTRATIO, B, LSTAT  
- MEDV (Target: Median value of owner-occupied homes)

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/vipunsanjana/boston-housing-linear-regression.git
   cd boston-housing-linear-regression
````

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Run the script:

   ```bash
   python MLO-Linear_Regression.py
   ```

## 📈 Example Prediction

```python
arr = np.array([0.07, 17.6, 2.67, 0.678, 6.45, 67.54, 4.04, 1, 295, 15.3, 397.6, 4.85]).reshape(1, 12)
prediction = model.predict(arr)
print(prediction)
```

## ✅ Output

* Training accuracy score
* RMSE value
* Predictions on test data
* Prediction for custom input

---

### 📌 Future Improvements

* Try other ML algorithms (Ridge, Lasso, Random Forest)
* Perform feature scaling & engineering
* Visualize predictions vs actual values

---

### 👨‍💻 Author

Vipun Sanjana

Software Engineer | Full Stack , ML & DevOps


```
