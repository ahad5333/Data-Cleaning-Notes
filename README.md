# 🧹 Data Cleaning & Preprocessing — Complete Learning Guide (Beginner → Advanced)

This document is a **complete revision guide** for everything learned in data cleaning and preprocessing. It is structured step-by-step, from fundamentals to real-world production-level practices.

---

# 📌 1. What is Data Cleaning?

Data cleaning is the process of:

* Detecting incorrect, inconsistent, or missing data
* Fixing or removing errors
* Preparing data for analysis or machine learning

### 🎯 Goal:

Make data:

* Accurate
* Consistent
* Complete
* Usable

---

# 📊 2. Types of Data Issues

## 2.1 Missing Data

* `NaN`, `None`, empty values

### Handling:

* Remove → `dropna()`
* Fill → `fillna()`

```python
df["age"].fillna(df["age"].median(), inplace=True)
```

---

## 2.2 Duplicate Data

* Same row repeated
* Same ID repeated

```python
df.drop_duplicates(inplace=True)
```

### Advanced:

```python
df.sort_values("date").drop_duplicates("id", keep="last")
```

---

## 2.3 Inconsistent Data

Examples:

* `"india", "India", "INDIA"`
* `" Sara ", "sara"`

```python
df["country"] = df["country"].str.strip().str.lower().str.capitalize()
```

---

## 2.4 Invalid Data

Examples:

* Age = 200
* Salary = -5000

```python
df["age"] = df["age"].apply(lambda x: x if 0 <= x <= 100 else None)
```

---

## 2.5 Wrong Data Types

Examples:

* `"₹2000"` instead of numeric
* Dates stored as strings

```python
df["amount"] = pd.to_numeric(df["amount"], errors="coerce")
df["date"] = pd.to_datetime(df["date"], errors="coerce")
```

---

# 🧱 3. String Cleaning

## 3.1 Remove Spaces

```python
df["name"] = df["name"].str.strip()
```

## 3.2 Case Normalization

```python
df["email"] = df["email"].str.lower()
df["name"] = df["name"].str.title()
```

## 3.3 Replace Values

```python
df["city"] = df["city"].replace("Bombay", "Mumbai")
```

---

# 🔢 4. Numerical Cleaning

## 4.1 Convert Strings to Numbers

```python
df["amount"] = df["amount"].str.replace("₹", "")
df["amount"] = pd.to_numeric(df["amount"], errors="coerce")
```

## 4.2 Handle Outliers

* Remove
* Cap (winsorize)
* Replace with median

```python
df["age"] = df["age"].apply(lambda x: None if x > 100 else x)
```

---

# 📅 5. Date Cleaning

## 5.1 Convert Formats

```python
df["date"] = pd.to_datetime(df["date"], errors="coerce")
```

## 5.2 Handle Invalid Dates

```python
df["date"].fillna(df["date"].mode()[0], inplace=True)
```

---

# 📧 6. Email Validation

## Basic Cleaning

```python
df["email"] = df["email"].str.strip().str.lower()
```

## Regex Validation

```python
df = df[df["email"].str.contains(r'^[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}$', na=False)]
```

---

# 🔄 7. Handling Negative Values

### Scenario:

* Negative = error OR refund

```python
df["is_refund"] = df["amount"] < 0
```

---

# 🔗 8. Data Merging & Joining

## Types:

* `inner`
* `left`
* `right`
* `outer`

```python
df = orders.merge(customers, on="customer_id", how="left")
```

### Important:

Check missing joins:

```python
df["name"].isnull().sum()
```

---

# 🧪 9. Data Validation

After cleaning, always verify:

### Check Missing

```python
df.isnull().sum()
```

### Check Duplicates

```python
df.duplicated().sum()
```

### Check Data Types

```python
df.dtypes
```

---

# 📊 10. Feature Engineering (Basic)

## Create New Columns

```python
df["year"] = df["date"].dt.year
df["month"] = df["date"].dt.month
```

---

# 🧠 11. Imputation Techniques

## Simple:

* Mean
* Median
* Mode

## Advanced:

* Forward fill
* Backward fill

```python
df.fillna(method="ffill", inplace=True)
```

---

# 🏗 12. Building Cleaning Pipelines

## Modular Approach

```python
def clean_data(df):
    df = df.copy()
    # cleaning steps
    return df
```

## Benefits:

* Reusable
* Maintainable
* Scalable

---

# 📋 13. Reporting & Logging

Track cleaning:

```python
report = {
    "missing_values": df.isnull().sum().to_dict(),
    "duplicates": df.duplicated().sum()
}
```

---

# ⚠️ 14. Real-World Considerations

## 14.1 Don’t Assume

* Negative ≠ always error
* Missing ≠ always remove

## 14.2 Always Ask:

* Why is data wrong?
* What does it represent?

---

# 🚀 15. Best Practices

* Always work on a copy
* Keep raw data unchanged
* Validate after every step
* Document your decisions
* Think business context, not just code

---

# 🧭 Final Summary

You now understand:

✅ Missing data handling
✅ Duplicate removal
✅ String cleaning
✅ Numerical cleaning
✅ Date handling
✅ Email validation
✅ Merging datasets
✅ Data validation
✅ Pipeline building
✅ Real-world thinking

---

# 🎯 Next Step

After data cleaning:

➡️ Exploratory Data Analysis (EDA)
➡️ Visualization
➡️ Business Insights
➡️ Dashboarding

---

This guide is your **complete revision sheet** for data cleaning from beginner to advanced.
