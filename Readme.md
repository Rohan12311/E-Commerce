# E-Commerce Data Analysis (Olist Dataset)

## Overview
This project analyzes the Brazilian E-Commerce Public Dataset by Olist to understand customer behavior, seller performance, payments, and delivery insights. The analysis was performed in Python using **Pandas**, **Seaborn**, and **Matplotlib** in a **Jupyter Notebook**, with all raw CSV files combined into a **SQLite database** (`Ecommerce.db`) for easy querying.

## Key Business Questions Answered
- What is the split between one-time vs repeat customers?  
- How are customers distributed by state?  
- What is the average delivery time and how often are orders late?  
- Which payment methods and installment patterns are most common?  
- Who are the top sellers and where are they located?  
- How do review scores relate to delivery times?

## Main Insights
- Majority of customers are **one-time buyers**, while repeat buyers contribute to long-term growth.  
- **São Paulo** and southeast Brazil dominate customer distribution.  
- Average delivery takes **10–15 days**, with delays directly lowering review scores.  
- **Credit card** is the most used payment method.  
- A small group of **top sellers** drive a large share of orders.

## Visualizations
- **Bar charts** – customer distribution, top sellers, product categories  
- **Histograms** – delivery time distribution  
- **Scatter plots** – delivery time vs review scores  
- **Boxplots** – payment values by payment type  

## Tech Stack
- **Python:** Pandas, NumPy, Seaborn, Matplotlib  
- **Database:** SQLite (`Ecommerce.db`)  
- **Environment:** Jupyter Notebook  

## License
- **Code:** MIT License (free to use with attribution)  
- **Dataset:** [Olist Public Dataset on Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
