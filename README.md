# 📈 Advertising Sales Prediction using Linear Regression

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange)
![Status](https://img.shields.io/badge/Project-Completed-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 📌 Project Description

This project builds a **Multiple Linear Regression model** to predict product sales based on advertising budgets spent on:

- 📺 TV
- 📻 Radio
- 📰 Newspaper

The goal is to understand the relationship between advertisement spending and sales, and use machine learning to make predictions.

This is a classic beginner Machine Learning project.

---

## 📊 Dataset Information

The dataset contains 200 rows with the following columns:

| Column | Description |
|--------|------------|
| TV | Advertising budget spent on TV |
| Radio | Advertising budget spent on Radio |
| Newspaper | Advertising budget spent on Newspaper |
| Sales | Product sales (target variable) |

Dataset commonly known as **Advertising Dataset**.

---

## 🧠 Model Used

Multiple Linear Regression

Formula:

Sales = b0 + b1(TV) + b2(Radio) + b3(Newspaper)

We use:

- Train/Test Split
- Scikit-Learn LinearRegression
- R² Score evaluation

---

## 🛠️ Tech Stack

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-Learn

---

## 📂 Project Structure

```text
advertising-linear-regression/
│
├── data.csv
├── main.py
├── plots/
│   └── graph.png
├── README.md
```

---

## ⚙️ Installation

Clone the repo:

```bash
git clone <your-repo-link>
cd advertising-linear-regression
```

Install dependencies:

```bash
pip install numpy pandas matplotlib scikit-learn
```

---

## ▶️ Run the Project

```bash
python main.py
```

---

## 💻 Example Code

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression

df = pd.read_csv("data.csv")

X = df[["TV", "Radio", "Newspaper"]]
y = df["Sales"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

model = LinearRegression()
model.fit(X_train, y_train)

score = model.score(X_test, y_test)

print("R2 Score:", score)
```

---

## 📉 Example Output

```
R2 Score: 0.90
```

This means the model explains about **90% of the variance in sales**.

---

## 📊 Visualization (Example)

```python
import matplotlib.pyplot as plt

plt.scatter(df["TV"], df["Sales"])
plt.xlabel("TV Ads")
plt.ylabel("Sales")
plt.show()
```

---

## 🎯 What I Learned

- Linear Regression
- Multiple Linear Regression
- Data preprocessing
- Model evaluation
- Feature importance
- Train/Test split

---

## 🚀 Future Improvements

- Polynomial Regression
- Ridge / Lasso Regression
- Feature Scaling
- Cross Validation
- Deployment with Flask

---

## 📚 License

MIT License

---

## 👨‍💻 Author

Shashank  
Machine Learning Practice Project
