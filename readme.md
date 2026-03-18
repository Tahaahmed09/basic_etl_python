# 🚀 Basic ETL Pipeline in Python

A simple and structured **ETL (Extract, Transform, Load) pipeline** built using Python.
This project extracts banking data from a web source, transforms it using exchange rates, and loads the processed data into a CSV file.

---

## 📌 Project Overview

This project demonstrates a real-world **data engineering workflow**:

* 🔍 Extract data from a website
* 🔄 Transform data using currency conversion
* 💾 Load processed data into a structured file
* 📝 Log all operations for tracking and debugging

---

## 🏗️ Project Structure

```
basic_etl_python/
│
├── input/
│   └── exchange_rate.csv        # Currency conversion rates
│
├── output/
│   └── transformed_rate.csv     # Final transformed dataset
│
├── logs/
│   └── code_logs.txt            # Execution logs
│
├── main.ipynb                  # Main ETL pipeline code
├── requirements.txt            # Project dependencies
└── .gitignore                  # Ignored files
```

---

## ⚙️ ETL Pipeline Breakdown

### 1️⃣ Extract

* Scrapes data from a Wikipedia archived page
* Uses **BeautifulSoup** and **pandas** to extract table data

### 2️⃣ Transform

* Reads exchange rates from CSV
* Converts USD values into multiple currencies:

  * PKR 🇵🇰
  * INR 🇮🇳
  * RMB 🇨🇳
  * SAR 🇸🇦
  * EUR 🇪🇺

### 3️⃣ Load

* Saves the transformed dataset into a CSV file

### 4️⃣ Logging

* Logs every step:

  * Extraction
  * Transformation
  * Loading

---

## 🧪 Technologies Used

* Python 🐍
* Pandas
* BeautifulSoup
* Requests

---

## 📂 Input Data Example

```
Currency,Rate
Pkr,279.02
Inr,92.42
Sar,3.75
Rmb,6.96
Eur,0.87
```

---

## ▶️ How to Run

### 1️⃣ Clone the repository

```
git clone https://github.com/your-username/basic_etl_python.git
cd basic_etl_python
```

### 2️⃣ Install dependencies

```
pip install -r requirements.txt
```

### 3️⃣ Run the project

```
python main.ipynb
```

---

## 📊 Output

The processed data will be saved in:

```
output/transformed_rate.csv
```

---

## 📝 Logs

Logs are stored in:

```
logs/code_logs.txt
```

Example log:

```
2026-03-18 12:00:01: Data Extracted Successfully
2026-03-18 12:00:02: Data Transformed Successfully
2026-03-18 12:00:03: Data Loaded Successfully
```

---

## 💡 Key Learnings

* Building a complete ETL pipeline
* Working with real-world web data
* Data transformation using Pandas
* Logging for debugging and monitoring

---

## 🚀 Future Improvements

* Add exception handling
* Use proper logging module instead of custom function
* Store data in database (PostgreSQL / MySQL)
* Automate pipeline using scheduler (Airflow / Cron)

---

## 👨‍💻 Author

Taha Ahmed

---

⭐ If you like this project, give it a star!
