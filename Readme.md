# 🎓 College Event Feedback Analysis – Internship Project

## 📌 Project Overview
This project analyzes **college event feedback** collected through student surveys to understand **satisfaction levels**, identify common issues, and suggest improvements.

The project uses **Python for data cleaning and sentiment analysis** and presents insights through charts and summaries suitable for internship and academic evaluation.

---

## 🎯 Objectives
- Clean and preprocess raw survey feedback data
- Analyze student satisfaction using ratings
- Perform sentiment analysis on textual feedback
- Identify strengths and areas for improvement
- Generate actionable insights for event organizers

---

## 🧰 Tools & Technologies
- **Python (Pandas, NumPy)** – Data cleaning and preprocessing  
- **TextBlob / VADER** – Sentiment analysis  
- **Matplotlib / Seaborn** – Data visualization  
- **Google Colab** – Development environment  
- **Google Forms (CSV)** – Data source  

---

## 🗂️ Dataset Description
The feedback dataset includes:
- Event Name  
- Student Rating (1–5 scale)  
- Feedback Text  
- Suggestions  
- Submission Date  

---

## 🐍 Data Cleaning Using Python
Python is used to clean and prepare survey data before analysis.

### Cleaning Steps:
- Remove duplicate responses
- Handle missing or empty feedback
- Standardize column names
- Convert rating values to numeric format
- Clean and normalize text data

### Sample Python Code
```python
import pandas as pd

df = pd.read_csv("college_event_feedback.csv")

# Remove duplicates
df = df.drop_duplicates()

# Standardize column names
df.columns = df.columns.str.lower().str.replace(" ", "_")

# Handle missing values
df = df.dropna(subset=["rating", "feedback_text"])

# Convert ratings to numeric
df["rating"] = pd.to_numeric(df["rating"], errors="coerce")

# Clean text
df["feedback_text"] = df["feedback_text"].str.strip()

```
## 🧠 Sentiment Analysis

Sentiment analysis is performed on student feedback to classify responses as Positive, Neutral, or Negative.

**Sentiment Logic:**

```python
from textblob import TextBlob

def get_sentiment(text):
    polarity = TextBlob(text).sentiment.polarity
    if polarity > 0:
        return "Positive"
    elif polarity < 0:
        return "Negative"
    else:
        return "Neutral"

df["sentiment"] = df["feedback_text"].apply(get_sentiment)

```

## 📊 Analysis & Visualizations

Rating distribution analysis

Sentiment breakdown of feedback

Event-wise satisfaction comparison

Common issues highlighted from negative feedback

## 📦 Deliverables

Cleaned feedback dataset

Python script / notebook

Sentiment analysis results

Visual insights and summary

Project documentation

## 💡 Key Insights

Overall student satisfaction level

Events with highest and lowest ratings

Recurring positive themes

Key problem areas needing improvement

## 🚀 How to Run the Project

Export feedback responses from Google Forms (CSV)

Load data into Google Colab or local Python environment

Run data cleaning and sentiment analysis scripts

Generate charts and summaries

Present findings in report format

## 🔮 Future Enhancements

Topic modeling on feedback text

Automated feedback classification

Dashboard-based reporting

Multi-event comparison analysis

## 👤 Author

Jitesh
Data Analyst | Python | NLP