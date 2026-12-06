# 🎬 IMDb Sentiment Analysis: From Classical NLP to Large Language Models

## Comparing VADER, Naive Bayes, and Claude Haiku for Sentiment Classification

This project explores the evolution of sentiment analysis by comparing three different approaches to Natural Language Processing (NLP):

- **Rule-Based Sentiment Analysis** using VADER
- **Classical Machine Learning** using NLTK Naive Bayes
- **Large Language Model (LLM)** sentiment classification using Anthropic Claude Haiku

Developed as part of **Uplift Code Camp Milestone 4**, this project evaluates the trade-offs between accuracy, simplicity, scalability, and cost across traditional NLP methods and modern LLMs.

> **Research Question:**  
> When is a simple sentiment analysis model good enough, and when does a Large Language Model justify its additional cost and complexity?

---

# 📖 Overview

Sentiment analysis is one of the most widely used NLP applications and plays a crucial role in:

- Customer feedback analysis
- Product and movie review platforms
- Social media monitoring
- Brand sentiment tracking
- Business intelligence and analytics

Using the IMDb Movie Review Dataset, this project compares multiple generations of sentiment analysis approaches and measures their ability to classify reviews as positive or negative.

The project proceeds from:

```text
Rule-Based NLP
      ↓
Classical Machine Learning
      ↓
Large Language Models
```

---

# 🎯 Project Objectives

- Explore rule-based sentiment analysis using VADER
- Build a supervised machine learning classifier using Naive Bayes
- Perform prompt-based classification using Claude Haiku
- Compare model performance using standard evaluation metrics
- Analyze strengths, weaknesses, and practical trade-offs
- Investigate the real-world value of Large Language Models for sentiment analysis

---

# 📊 Dataset

## IMDb Movie Reviews Dataset

The project uses the IMDb Movie Reviews dataset containing 50,000 manually labeled reviews.

### Dataset Summary

| Metric | Value |
|----------|----------:|
| Total Reviews | 50,000 |
| Positive Reviews | 25,000 |
| Negative Reviews | 25,000 |
| Missing Values | 0 |

### Dataset Features

| Column | Description |
|----------|-------------|
| review | Raw IMDb movie review text |
| sentiment | Human-labeled sentiment |

Sentiment labels:

```text
positive
negative
```

The dataset is balanced and suitable for supervised sentiment classification tasks.

---

# 🏗 Project Structure

```text
uplift_b3_Milestone_4/
│
├── README.md
├── requirements.txt
├── .env
│
├── data/
│   └── IMDB_Dataset.csv
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_vader_baseline.ipynb
│   ├── 03_naive_bayes.ipynb
│   ├── 04_claude_llm.ipynb
│   └── 05_model_comparison.ipynb
│
├── results/
│   ├── Sentiment_Analysis_IMDB_Dataset_with_claude.csv
│   ├── metrics.csv
│   └── charts/
│
└── assets/
```

---

# 🔍 Project Workflow

```text
IMDb Dataset
      ↓
Data Cleaning
      ↓
Exploratory Data Analysis
      ↓
VADER Sentiment Analysis
      ↓
Naive Bayes Classification
      ↓
Claude Haiku Classification
      ↓
Performance Comparison
      ↓
Error Analysis
```

---

# 📓 Notebook Breakdown

## 01_data_exploration.ipynb

### Purpose

Perform exploratory data analysis and understand dataset characteristics.

### Activities

- Dataset loading
- Data inspection
- Missing value analysis
- Class balance analysis
- Review length analysis
- Sample review inspection

---

## 02_vader_baseline.ipynb

### Purpose

Build the rule-based baseline model using VADER.

### Method

VADER uses a sentiment lexicon and predefined polarity scores.

Classification thresholds:

```text
Compound Score ≥ 0.2   → Positive
Compound Score ≤ -0.2  → Negative
Otherwise              → Neutral
```

### Advantages

✅ Fast

✅ No training required

✅ Zero cost

### Limitations

❌ Limited contextual understanding

❌ Struggles with sarcasm

❌ Poor handling of complex language

---

## 03_naive_bayes.ipynb

### Purpose

Train a classical machine learning sentiment classifier.

### Feature Engineering

- TweetTokenizer
- Negation marking
- Stop-word filtering
- Frequency-based feature extraction

Features were generated using:

```text
Top 3,000 Most Frequent Tokens
```

### Workflow

```text
Review
   ↓
Tokenization
   ↓
Negation Handling
   ↓
Feature Extraction
   ↓
Naive Bayes Classifier
```

### Advantages

✅ Learns from training data

✅ Better contextual understanding

✅ Lightweight deployment

### Limitations

❌ Requires training

❌ Vocabulary dependent

❌ Limited semantic reasoning

---

## 04_claude_llm.ipynb

### Purpose

Evaluate prompt-based sentiment classification using Claude Haiku.

### Approach

Claude is instructed to return exactly one label:

```text
positive
negative
neutral
```

Unexpected responses are normalized to:

```text
neutral
```

### Workflow

```text
Review
   ↓
Prompt Engineering
   ↓
Claude Haiku
   ↓
Sentiment Prediction
```

### Advantages

✅ Strong contextual understanding

✅ Better handling of nuanced language

✅ Minimal feature engineering

### Limitations

❌ Requires API access

❌ Higher cost

❌ Slower inference

---

## 05_model_comparison.ipynb

### Purpose

Compare all models and visualize results.

### Outputs

- Accuracy comparison
- Macro-F1 comparison
- Confusion matrices
- Error analysis
- Performance insights

---

# 🧹 Data Preprocessing

The text cleaning pipeline includes:

- HTML entity decoding
- HTML tag removal
- URL removal
- Email cleanup
- Mention removal
- Hashtag cleanup
- Text normalization

A cleaned version of the review text is stored as:

```python
clean_review
```

---

# 📈 Results

## Performance Summary

| Model | Accuracy | Macro-F1 |
|---------|---------:|---------:|
| VADER | 68.30% | 68.40% |
| NLTK Naive Bayes | 83.34% | 83.28% |
| Claude Haiku* | 92.00% | 95.00% |

\* Claude results were evaluated using a sample of 300 reviews.

---

# 📋 Results Table

| Model | Accuracy | Macro-F1 | Hard-Cases Accuracy | Sec / 1k Predictions | Cost / 1k Predictions |
|---------|---------:|---------:|---------:|---------:|---------:|
| VADER | 68.30% | 68.40% | Not Measured | Not Measured | $0 |
| NLTK Naive Bayes | 83.34% | 83.28% | Not Measured | Not Measured | ~$0 |
| Claude Haiku | 92.00%* | 95.00%* | Not Measured | Not Measured | API Usage Required |

---

# 🚀 Key Findings

### VADER

Best suited for:

- Rapid prototyping
- Real-time sentiment dashboards
- Cost-sensitive applications

---

### Naive Bayes

Best suited for:

- Traditional machine learning workflows
- Production-ready sentiment systems
- Balanced performance and cost

---

### Claude Haiku

Best suited for:

- High-accuracy sentiment classification
- Nuanced language understanding
- Complex review analysis

---

# 🧠 Error Analysis

### VADER Challenges

Common failure cases:

- Sarcasm
- Context-dependent sentiment
- Mixed opinions within a review
- Complex negation patterns

---

### Naive Bayes Challenges

Common failure cases:

- Unseen vocabulary
- Domain-specific expressions
- Long reviews containing both positive and negative opinions

---

### Claude Challenges

Common failure cases:

- Ambiguous reviews
- Borderline sentiment reviews
- Prompt sensitivity
- Variable LLM responses

---

# 💼 Business Applications

The techniques explored in this project can be applied to:

- Customer satisfaction analysis
- Product review intelligence
- Brand sentiment monitoring
- Social listening platforms
- Customer support analytics
- Market research
- Voice-of-customer programs

---

# 🛠 Technologies Used

## Programming & Development

- Python
- Jupyter Notebook

## Data Analysis

- Pandas
- NumPy

## Natural Language Processing

- NLTK
- VADER Sentiment
- TextBlob

## Machine Learning

- Naive Bayes
- Scikit-Learn

## Visualization

- Matplotlib
- Seaborn
- WordCloud

## Large Language Models

- Anthropic Claude Haiku
- Anthropic Python SDK

## Environment Management

- python-dotenv

---

# ⚙️ Installation

Install the required packages:

```bash
pip install pandas numpy matplotlib seaborn nltk textblob vaderSentiment wordcloud scikit-learn anthropic python-dotenv
```

Download NLTK resources:

```python
import nltk

nltk.download("stopwords")
```

---

# 🔐 Environment Variables

Create a `.env` file:

```env
ANTHROPIC_API_KEY=your_api_key_here
```

**Important:** Never commit API keys to source control.

---

# ▶️ How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/rgb-alt/uplift_b3_Milestone_4.git
cd uplift_b3_Milestone_4
```

### 2. Add the Dataset

Place:

```text
IMDB_Dataset.csv
```

inside the `data/` folder.

### 3. Run the Notebooks

Execute notebooks in order:

```text
01_data_exploration.ipynb

02_vader_baseline.ipynb

03_naive_bayes.ipynb

04_claude_llm.ipynb

05_model_comparison.ipynb
```

# 🏆 Conclusion

This project demonstrates the progression of sentiment analysis from rule-based systems to classical machine learning and modern Large Language Models.

The results show a clear improvement in sentiment classification performance:

```text
Claude Haiku
      ↑
Naive Bayes
      ↑
VADER
```

While Large Language Models provide the highest predictive performance, classical machine learning remains a compelling option when considering cost, deployment simplicity, and inference speed.

Ultimately, selecting the right approach depends on the business requirements, available resources, and the desired balance between performance and operational cost.

---
