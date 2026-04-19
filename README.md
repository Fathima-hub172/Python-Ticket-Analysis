# 🎟️ Ticket Analysis – Python Project

## 📌 Overview
This project focuses on analyzing **ticket sales and customer data** using Python.  
It demonstrates data cleaning, exploratory analysis, and visualization techniques to uncover insights into ticket purchasing behavior.

## 🎯 Objectives
- Import and preprocess ticket sales data
- Perform **exploratory data analysis (EDA)** with Pandas and NumPy
- Generate **visualizations** using Matplotlib, Seaborn, and Plotly
- Identify trends in **sales, customer demographics, and event categories**
- Create recruiter‑friendly dashboards and reports

## 🗂️ Dataset
Typical columns include:
- **TicketID**: Unique identifier for each ticket
- **CustomerName**: Name of the customer
- **EventName**: Event or show name
- **Category**: Ticket category (VIP, Standard, Economy)
- **Price**: Ticket price
- **PurchaseDate**: Date of purchase
- **PaymentMethod**: Mode of payment (Card, UPI, Cash)

## 🔑 Features
- **Data Cleaning**: Handle missing values, duplicates, and inconsistent formats
- **Descriptive Analysis**: Total tickets sold, average ticket price, revenue trends
- **Customer Insights**: Most frequent buyers, preferred categories
- **Visualization**:
  - Revenue trends over time
  - Category‑wise ticket distribution
  - Top events by sales

## 🛠️ Tech Stack
- **Python**: Pandas, NumPy, Matplotlib, Seaborn, Plotly
- **Jupyter Notebook / Google Colab** for analysis and visualization
- **Excel/CSV** dataset integration

## 📊 Example Code
```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# Load dataset
df = pd.read_csv("tickets.csv")

# Total revenue
total_revenue = df['Price'].sum()

# Top 5 events by sales
top_events = df.groupby('EventName')['Price'].sum().nlargest(5)

# Visualization: Category-wise ticket distribution
sns.countplot(x='Category', data=df)
plt.title("Ticket Distribution by Category")
plt.show()
