# Accounts Receivable Data Cleaning Case Study

**Transformed a messy 50,000-row invoice dataset into analysis-ready data in under 20 cleaning steps.**

**Dataset Source:** [Payment Date Prediction for Invoices Dataset (Kaggle)](https://www.kaggle.com/datasets/pradumn203/payment-date-prediction-for-invoices-dataset)

| Metric | Before | After |
|--------|--------|-------|
| Rows | 50,000 | **48,839** |
| Columns | 19 | **16** |
| Missing Values | Heavy (entire columns + 10k nulls) | Clean |
| Duplicates | 1,161 | **0** |
| Currencies | Mixed (USD + CAD) | Standardized to **USD** |
| Date Formats | Inconsistent (string / int / float) | Proper `datetime` |

---

## Problem Solved

Raw accounts receivable data had:
- Entirely empty columns
- Inconsistent date formats and data types
- Redundant / constant features
- Duplicate invoices
- Mixed currencies (USD + CAD)
- Messy column names and customer text

**Goal:** Produce a clean, consistent, analysis-ready dataset for downstream payment prediction / AR analytics.

---

## What I Did (Cleaning Pipeline)

1. **Removed completely null features** (`area_business` – 100% missing)
2. **Fixed data types** – Converted dates, years, and IDs to proper formats
3. **Dropped redundant columns** – `invoice_id` (matched `doc_id`) and inconsistent create-date column
4. **Standardized naming** – Snake_case + fixed typos + uppercased customer names
5. **Removed 1,161 duplicate records**
6. **Dropped constant columns** (`posting_id` always = 1)
7. **Currency normalization** – Converted CAD → USD using fixed exchange rate
8. **Exported clean dataset** ready for analysis

---

## Sample Cleaning Code

### 1. Drop Completely Null Column
```python
# area_business was 100% null → remove it
df.drop(columns=['area_business'], inplace=True)
```

### 2. Convert Messy Dates & Types
```python
# String → datetime
df['clear_date'] = df['clear_date'].astype('datetime64[ns]')
df['posting_date'] = df['posting_date'].astype('datetime64[ns]')

# Integer YYYYMMDD → proper datetime
df['document_create_date'] = pd.to_datetime(df['document_create_date'], format='%Y%m%d')
df['due_in_date'] = pd.to_datetime(df['due_in_date'], format='%Y%m%d')

# Float → Int
df['buisness_year'] = df['buisness_year'].astype('int64')
df['doc_id'] = df['doc_id'].astype('int64')
```

### 3. Rename + Standardize Text
```python
df = df.rename(columns={
    "name_customer": "customer_name",
    "clear_date": "invoice_paid_date",
    "due_in_date": "due_date",
    "isOpen": "is_open",
    "buisness_year": "business_year",   # fixed typo
    "document type": "document_type"
})

# Make customer names consistent
df['customer_name'] = df['customer_name'].str.upper()
```

### 4. Currency Conversion + Feature Engineering
```python
exchange_rates = {
    'USD': 1.0,
    'CAD': 0.72
}

df['total_open_amount_usd'] = (
    df['total_open_amount'] * df['invoice_currency'].map(exchange_rates)
)
```

### Bonus: Quick Deduplication
```python
print(df.duplicated().sum())   # 1161
df.drop_duplicates(inplace=True)
print(df.duplicated().sum())   # 0
```

---

## Project Structure

```
├── dataset.csv              # Raw data (50,000 rows)
├── cleaned_dataset.csv      # Final clean data (48,839 rows)
├── DA_casestudy.ipynb       # Full cleaning notebook
└── README.md
```

---

## Key Takeaways for Recruiters

- **Practical data cleaning skills** – null handling, type conversion, deduplication, feature engineering
- **Attention to detail** – fixed typos, standardized text, validated redundant columns
- **Business awareness** – converted multi-currency amounts to a single usable metric (USD)
- **Clean, reproducible workflow** – well-commented notebook with clear before/after validation

---

**Tech Stack:** Python • Pandas • NumPy

*Ready for analysis, modeling, or dashboarding.*
```
