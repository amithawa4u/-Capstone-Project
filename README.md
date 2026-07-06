# 📊 Capstone Project: Financial Data Analysis Using Python (Pandas)

## 📌 Project Overview

This mini capstone project demonstrates how to analyze financial transaction data using **Python** and the **Pandas** library. The project performs data loading, cleaning, preprocessing, exploratory data analysis (EDA), and visualization to gain insights into financial transactions.

---

## 🎯 Objectives

- Load financial transaction data from a CSV file
- Clean and preprocess the dataset
- Handle missing values
- Perform data analysis using Pandas
- Create meaningful visualizations
- Generate useful business insights

---

## 🛠️ Technologies Used

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📁 Project Structure

```
Financial_Data_Project/
│
├── Financial_Data_Analysis.ipynb
├── Synthetic_Financial_Datasets_Log.csv
├── .ipynb_checkpoints/
└── README.md
```

---

## ▶️ How to Run the Project

1. Clone or download this repository.

2. Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn
```

3. Open the project in **Jupyter Notebook**.

4. Update the CSV file path according to your system.

Example:

```python
df = pd.read_csv("your/path/to/Synthetic_Financial_Datasets_Log.csv")
```

For example:

```python
df = pd.read_csv("D:/Projects/Financial_Data_Project/Synthetic_Financial_Datasets_Log.csv")
```

or

```python
df = pd.read_csv("C:/Users/Username/Downloads/Synthetic_Financial_Datasets_Log.csv")
```

> **Note:** Change the CSV file path based on where the dataset is stored on your computer.

5. Run all notebook cells.

---

## 📊 Analysis Performed

- Dataset inspection
- Missing value detection
- Duplicate value checking
- Data type verification
- Descriptive statistics
- Transaction type analysis
- Amount distribution
- Fraud transaction analysis
- Data visualization

---

## 📈 Sample Visualizations

- Transaction Type Distribution
- Amount Distribution
- Fraud vs Non-Fraud Transactions
- Total Transaction Amount by Type

---

## 📚 Dataset

The project uses a synthetic financial transaction dataset containing transaction details such as:

- Step
- Transaction Type
- Amount
- Sender Account
- Receiver Account
- Balance Before Transaction
- Balance After Transaction
- Fraud Status

---

## 💡 Learning Outcomes

After completing this project, you will understand:

- Data manipulation using Pandas
- Data cleaning techniques
- Exploratory Data Analysis (EDA)
- Data visualization using Matplotlib and Seaborn
- Working with real-world financial datasets

---

## 👨‍💻 Author

**Amit Kumar**

B.Tech Student

---

## 📄 License

This project is created for educational and learning purposes only.