# Zomato Restaurant Analytics – Bengaluru  
_End-to-end Data Cleaning + Power BI Dashboard_

## 📌 Project Overview
This project delivers a complete analytics workflow for **Zomato restaurant data in Bengaluru**:

1. **Python (Pandas) preprocessing** to clean and prepare the raw dataset.  
2. A **Power BI dashboard** built on the cleaned data to analyze:
   - Restaurant availability (online order & table booking)
   - Cost distribution
   - Service types
   - Customer engagement (votes)
   - Ratings by location, restaurant type, and service type.

The final output is a **ready-to-use analytical dataset (`clean_data.csv`)** and a **two-page Power BI report (`Zomato_Dashboard.pbix`)**.

---

## 📂 Project Structure

- `Zomato_Dataset.csv` – Raw Zomato data.
- `Zomato_Preprosessing.ipynb` – Jupyter notebook for data cleaning & preprocessing.
- `clean_data.csv` – Cleaned dataset exported from the notebook.
- `Zomato_Dashboard.pbix` – Power BI dashboard built on `clean_data.csv`.
- `README.md` – Project documentation (this file).

---

## 🛠 Tech Stack

- **Language:** Python  
- **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`  
- **BI Tool:** Microsoft Power BI Desktop  

---

## 📑 Dataset – Key Fields (After Cleaning)

From the raw Zomato dataset, the following key columns are retained and cleaned:

- `Restaurant_Name` – Name of the restaurant  
- `Location` – Area/locality within Bengaluru  
- `Rest_Type` – Restaurant type (e.g., Casual Dining, Quick Bites, Cafe, Delivery, etc.)  
- `Listed_in_Type` – Service category (Dine-out, Delivery, Cafes…)  
- `Listed_in_City` – City/category listing  

- `Online_order` – Indicates if the restaurant supports **online ordering**  
  - Values: `Yes` / `No`  
- `Table_Booking` – Indicates if **table booking** is available  
  - Values: `Yes` / `No`  

- `Rating` – Numeric rating cleaned from text like `"3.9/5"`  
- `Votes` – Number of customer votes (integer)  
- `Approx_Cost_for_Two_People` – Estimated cost for two (numeric)  
- `Cuisines` – Cuisines served  
- `Dish_Liked` – Text describing popular dishes  

Columns such as URL, address, phone, detailed reviews and menu text are dropped as they are not essential for the analysis.

---

## 🧹 Data Preprocessing Pipeline (Python Notebook)

All preparation steps are implemented in **`Zomato_Preprosessing.ipynb`**.

### 1️⃣ Loading & Inspection
- Load `Zomato_Dataset.csv` into a Pandas DataFrame.  
- Inspect structure using `.shape`, `.info()`, and column listing.  
- Understand data types, missing values, and general quality.

### 2️⃣ Column Renaming
Columns are renamed to clean, consistent, and descriptive names, for example:

- `name` → `Restaurant_Name`  
- `rate` → `Rating`  
- `online_order` → `Online_order`  
- `book_table` → `Table_Booking`  
- `approx_cost(for two people)` → `Approx_Cost_for_Two_People`  

This improves readability and makes downstream usage easier.

### 3️⃣ Duplicate Removal & Column Pruning
- Identify and drop **duplicate rows**.  
- Remove columns not required for analysis:
  - `URL`, `Restaurant_Address`, `Phone_No`, `Reviews_List`, `Menu_Item`.

### 4️⃣ Cleaning Numeric Fields

**Rating**
- Strip the `/5` suffix from strings like `"3.9/5"`.  
- Convert to numeric type (`float`).  
- Non-numeric values like `"NEW"` or `"-"` are coerced to `NaN`.

**Approx_Cost_for_Two_People**
- Remove thousands separators (`,`).  
- Strip spaces and convert to numeric.

**Votes** 
- Convert from float to integer.

### 5️⃣ Handling Missing Values

**Numeric Columns**
- Identify all numeric columns (`int64`, `float64`).  
- Fill missing values using the **median** of each column (robust to outliers).

**Categorical Columns**
- `Dish_Liked` → Fill missing entries with `"Not Available"`.  
- All other categorical columns → Filled with their **mode** (most frequent value).

### 6️⃣ Outlier Treatment (IQR Method)
For every numeric column:

- Compute Q1, Q3 and IQR = Q3 − Q1.  
- Define lower and upper bounds:  
  - `lower = Q1 − 1.5 * IQR`  
  - `upper = Q3 + 1.5 * IQR`  
- Replace values below/above these bounds with the boundary values (winsorization).

This keeps the full dataset while reducing the influence of extreme outliers.

### 7️⃣ Validation & Export
- Use boxplots to visually verify distributions before and after outlier handling.  
- Check value counts for categorical features to confirm sanity of categories.  
- Save final dataset as:

```python
df_copy.to_csv("clean_data.csv", index=False, encoding="utf-8-sig")