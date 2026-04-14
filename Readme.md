# 💡 SmartSpend AI — NLP + ML Expense Classification Engine

## 📌 Overview

SmartSpend AI is an intelligent financial analysis engine that processes bank SMS messages to extract transaction details and classify expenses into meaningful categories using a hybrid NLP + Machine Learning approach.

This system enables users to automatically understand their spending patterns without manual tracking.

---

## 🚀 Features

* 🔍 Extracts structured data from raw SMS:

  * Amount
  * Merchant
  * Transaction Type (Credit/Debit)

* 🧠 Classifies transactions into categories:

  * Food
  * Travel
  * Shopping
  * Bills
  * Entertainment
  * Health
  * Services
  * Finance

* ⚡ Hybrid Intelligence:

  * Rule-based NLP extraction
  * ML-based classification (TF-IDF + Logistic Regression)
  * Context-aware fallback (uses full SMS if merchant is unknown)

* 📊 High Accuracy:

  * Achieves ~96% accuracy on test dataset

---

## 🧠 System Architecture

```
SMS Input
   ↓
NLP Extraction (Regex-based)
   ↓
Merchant / Amount / Type
   ↓
ML Classification (TF-IDF + Logistic Regression)
   ↓
Final Output (Category + Structured Data)
```

---

## 🛠️ Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn
* TF-IDF Vectorizer
* Logistic Regression
* Regex (NLP preprocessing)

---

## 📂 Dataset

* Custom-generated dataset (~1200+ rows)
* Balanced across 8 categories
* Includes real-world merchant variations and noisy text patterns

---

## ⚙️ Model Details

* **Vectorizer**: TF-IDF (n-grams: 1,2)
* **Model**: Logistic Regression
* **Train/Test Split**: 80/20
* **Evaluation Metrics**:

  * Accuracy: ~96%
  * F1 Score: ~0.96

---

## 🔧 Installation

```bash
git clone https://github.com/your-username/smartspend-ai.git
cd smartspend-ai
pip install -r requirements.txt
```

---

## ▶️ Usage

### 1. Load Model

```python
import joblib

model = joblib.load("model.pkl")
vectorizer = joblib.load("vectorizer.pkl")
```

---

### 2. Process SMS

```python
result = process_sms("Rs. 499 debited for NETFLIX subscription")

print(result)
```

### Output:

```json
{
  "amount": 499.0,
  "merchant": "Netflix",
  "type": "debit",
  "category": "Entertainment"
}
```

---

## 🔍 Example Inputs

* `INR 1,999 spent at AMAZON INDIA`
* `Rs. 1850 paid towards electricity bill`
* `Rs. 278 debited via UPI to UBER`

---

## 🧠 Key Innovation

Unlike traditional rule-based systems, this project uses a **hybrid approach**:

* If merchant is extracted → classify using merchant
* If merchant is unknown → classify using full SMS context

This significantly improves accuracy on real-world noisy data.

---

## 🚧 Future Improvements

* 🔐 Secure API integration
* 📱 Android SMS integration
* 📊 Dashboard with real-time insights
* 🤖 Upgrade to deep learning models (BERT)
* 🌍 Multilingual support

---

## 👨‍💻 Author

Developed as a FinTech + NLP project demonstrating real-world machine learning application.

---

## ⭐ Contribution

Feel free to fork, improve, and build upon this project!
