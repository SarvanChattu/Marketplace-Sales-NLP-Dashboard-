# Marketplace E-Commerce Sales Engine: Algorithmic Cleaning & BI Analytics

## 📊 Project Overview
This repository contains an end-to-end Data Analytics solution addressing complex data quality, marketplace taxonomy anomalies, and executive tracking requirements for an e-commerce furniture marketplace. 

The project is structured into a two-stage architecture:
1. **Data Engineering & NLP Pipeline (Python):** Resolving structural catalog cataloging failures using vector similarity text mining and granular regular expressions (Regex).
2. **Business Intelligence Engine (Power BI):** Transforming thousands of cleansed transactional records into an interactive, high-performance executive dashboard tracking KPIs, revenue distribution matrices, and seller productivity.

---

## 🛠️ Implemented Solutions & Technical Deep Dive

### 1. Algorithmic Taxonomy Alignment & Processing (NLP)
* **The Problem:** The raw marketplace file contained severe classification gaps and critical misclassifications in the product tracking layer (`Nature` column), rendering standard sales aggregations inaccurate.
* **The Solution:** Developed a text-similarity matching pipeline using a character-level **TF-IDF Vectorizer (ngram range 3-4)** combined with **Cosine Similarity calculations**. The script batch-transforms unstructured product titles and programmatically maps anomalous entries to the nearest valid established category taxonomy without changing structural records.

### 2. Tokenized Physical Attribute Extraction (Regex Engine)
* **The Problem:** Key business filter properties—specifically dimensional attributes (e.g., `140x190`) and design colors—were trapped inside long strings of unformatted text descriptions.
* **The Solution:** Engineered customized **Regular Expressions (Regex)** token parsing structures to systematically strip, standardize, and extract dimensions on the fly while running a tokenized lookup array to isolate specific French color metrics into independent analysis variables.

### 3. Executive Business Intelligence Dashboard (Power BI Suite)
* **Data Model Architecture:** Engineered an optimized Star-Schema data architecture connecting distinct transactional dimensions (Products, Categories, Timestamps, and Sellers).
* **Advanced Metrics Engineering (DAX):** Formulated robust DAX expressions to compute multi-tier performance filters, rolling margin shifts, average order parameters, and shipping cost variations.
* **UX/UI Visual Optimization:** Integrated intuitive analytical pathways, incorporating high-impact visual KPIs, dynamic filtering logic, and custom aesthetic color themes designed specifically to optimize executive reporting speed.

---

## 📦 Project Directory Architecture
```text
├── data/
│   ├── raw_ecommerce_sales.xlsb      # Original unformatted marketplace file
│   └── ecommerce_analysis_final.csv  # Cleansed algorithmic dataset output
├── notebooks/
│   └── DATA_CLEANING_ANALYSIS.ipynb  # End-to-end Python NLP & Regex script
└── dashboard/
    ├── SARVAN.CHATTU_NRICHER_CASE_STUDY.pbix  # Production Power BI Dashboard
    └── screenshots/                           # Core executive tracking view captures