# Machine Learning Tasks

Four hands-on machine learning tasks in Python, covering regression, classification and reinforcement learning.

## Projects

| # | Project | Type | Algorithm | Result |
|---|---|---|---|---|
| 1 | [Simple Linear Regression](Simple%20linear%20regression) | Regression | Linear Regression | In progress: data exploration and split done |
| 2 | [Multiple Linear Regression](multiple%20linear%20regression) | Regression | Linear Regression | MAE 245.08, R² -0.15 |
| 3 | [Customer Churn Classification](customer%20churn%20classification) | Classification | Logistic Regression | 79.27% accuracy |
| 4 | [Ride Fare Pricing](Reinforcement) | Reinforcement learning | Q-Learning | Profit up 10.6% to 22.4% |

## Project Details

### 1. Simple Linear Regression

Aims to predict **Sales** from **Quantity** using the Sample Superstore dataset.

- Data: 9,994 rows, 21 columns, no missing values
- Split: 80% training, 20% testing
- Next: train the model and evaluate it

### 2. Multiple Linear Regression

Predicts **Sales** from **Quantity**, **Discount** and **Profit** using the same dataset.

- Split: 7,995 training rows, 1,999 testing rows
- Result: MAE 245.08, R² -0.15
- Learning: a negative R² means the model does worse than always guessing the average, so these three features are not enough for a linear model to predict sales well

### 3. Customer Churn Classification

Predicts whether a telecom customer will leave the company, using the IBM Telco Customer Churn dataset.

- Data: 7,043 customers, 21 columns
- Features: tenure, monthly charges, total charges, senior citizen, contract, internet service
- Steps: cleaning, label encoding, scaling, Logistic Regression
- Result: 79.27% accuracy on 2,113 test customers
- Learning: the classes are imbalanced, and the model misses some customers who churn

### 4. Ride Fare Pricing with Q-Learning

Two fictional ride apps, RideGo and CabZone, learn what fare to charge in a simulated market. Q-Learning is written from scratch.

- Training: 20,000 episodes
- Actions: ₹60, ₹80, ₹100, ₹120 or ₹140

| Period | RideGo | CabZone | Profit change* |
|---|---|---|---|
| Off-Peak | ₹89.5 | ₹97.5 | +18.4% |
| Normal | ₹117.1 | ₹114.2 | +10.6% |
| Peak | ₹138.0 | ₹138.8 | +22.4% |

\* Last 2,000 episodes compared with the first 1,000.

## Built With

Python · Pandas · NumPy · scikit-learn · Matplotlib · Jupyter Notebook

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/Mythilikalidhasan/Machine_learning-task.git
   cd Machine_learning-task
   ```

2. Install the libraries:

   ```bash
   pip install pandas numpy scikit-learn matplotlib jupyter
   ```

3. Start Jupyter, open any project folder and run its notebook:

   ```bash
   jupyter notebook
   ```

> `MLR.ipynb` also needs `Sample - Superstore.csv`. Copy it from `Simple linear regression` into `multiple linear regression` before running.

## Author

**Mythili K** · [GitHub](https://github.com/Mythilikalidhasan)
