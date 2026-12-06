# 🎬 IMDb Sentiment Analysis: From Classical NLP to Large Language Models

## Comparing VADER, Naive Bayes, and Claude Haiku for Sentiment Classification

This project explores the evolution of sentiment analysis by comparing three distinct approaches:

1. **Rule-Based NLP** using VADER
2. **Classical Machine Learning** using NLTK Naive Bayes
3. **Large Language Models (LLMs)** using Anthropic Claude Haiku

Completed as part of **Uplift Code Camp Milestone 4**, this project investigates an important practical NLP question:

> **When is a simple model good enough, and when does a Large Language Model justify its additional cost and complexity?**

---

## 📌 Project Overview

Sentiment analysis is widely used in:

- Customer feedback systems
- Product review platforms
- Social media monitoring
- Brand sentiment tracking
- Business intelligence applications

Using the IMDb Movie Review dataset, this project evaluates the performance of three generations of NLP techniques, ranging from traditional lexicon-based methods to modern Large Language Models.

The project compares:

| Tier | Approach | Model |
|--------|----------|----------|
| 1 | Rule-Based NLP | VADER |
| 2 | Classical Machine Learning | NLTK Naive Bayes |
| 3 | Large Language Model | Claude Haiku |

---

## 🎯 Project Objectives

- Build and evaluate a lexicon-based sentiment analyzer
- Train and evaluate a classical machine learning classifier
- Perform prompt-based sentiment classification using an LLM
- Compare model performance using standard evaluation metrics
- Analyze strengths, weaknesses, and trade-offs of each approach
- Explore when LLMs provide enough value to justify their increased cost

---

## 📊 Dataset

### IMDb Movie Reviews Dataset

The project uses the IMDb Movie Reviews dataset containing **50,000 manually labeled reviews**.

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
| review | Raw IMDb movie review |
| sentiment | Human-labeled sentiment |

Sentiment labels:

```text
positive
negative
```

The dataset is balanced and suitable for supervised sentiment classification.

---

## 🏗 Project Structure

```text
uplift_b3_Milestone_4/
├── README.md
├── requirements.txt
├── prompts.md
│
├── data/
│   └── Sentiment_Analysis_IMDB_Dataset.csv
│
├── notebooks/
│   ├── 01_data.ipynb
│   ├── 02_vader.ipynb
│   ├── 03_classic_ml.ipynb
│   ├── 04_llm.ipynb
│   └── 05_compare.ipynb
│
├── results/
│   ├── metrics.csv
│   ├── charts/
│   └── llm_cache.jsonl
│
└── .env
```

---

# 🔍 Methodology

## Notebook 1: Classical NLP Approaches

### Data Preprocessing

The review text undergoes several preprocessing steps:

- HTML entity decoding
- HTML tag removal
- URL removal
- Email cleanup
- Hashtag removal
- Mention removal
- Text normalization

A cleaned version of each review is stored in:

```python
clean_review
```

### Train/Test Split

The dataset is divided using a stratified 80/20 split:

```text
Training Reviews : 40,000
Testing Reviews  : 10,000
```

---

## 🟢 Model 1: VADER Sentiment Analysis

### Overview

VADER (Valence Aware Dictionary and Sentiment Reasoner) is a rule-based sentiment analyzer that uses predefined sentiment scores.

### Decision Thresholds

```text
Compound Score ≥ 0.2   → Positive
Compound Score ≤ -0.2  → Negative
Otherwise              → Neutral
```

### Advantages

✅ No training required

✅ Fast inference

✅ Easy to implement

✅ Zero operational cost

### Limitations

❌ Limited contextual understanding

❌ Struggles with sarcasm

❌ Less effective on long-form reviews

---

## 🔵 Model 2: NLTK Naive Bayes Classifier

### Feature Engineering

The classifier uses:

- TweetTokenizer
- Negation marking with `mark_negation`
- Stop-word filtering
- Frequency-based feature extraction

Features were built using:

```text
Top 3,000 Most Frequent Training Tokens
```

### Workflow

```text
Review Text
    ↓
Tokenization
    ↓
Negation Handling
    ↓
Feature Extraction
    ↓
Naive Bayes Classification
```

### Advantages

✅ Learns from training data

✅ Better contextual understanding than VADER

✅ Lightweight deployment

✅ No API cost

### Limitations

❌ Requires training data

❌ Vocabulary dependent

❌ Limited deep language understanding

---

# 🤖 Notebook 2: Claude Haiku Sentiment Classification

The second notebook evaluates a modern prompt-based Large Language Model approach using Anthropic Claude Haiku.

---

## Sampling Strategy

To reduce API costs, the notebook evaluates a subset of:

```text
300 Reviews
```

Sample generation:

```python
random_state = 1
```

---

## Prompt-Based Classification

Claude is instructed to return exactly one sentiment label:

```text
positive
negative
neutral
```

Any unexpected output is normalized to:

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

---

# 📈 Results

## Performance Comparison

| Model | Accuracy | Macro-F1 (Negative/Positive) |
|---------|---------:|---------:|
| VADER | 68.30% | 68.40% |
| NLTK Naive Bayes | 83.34% | 83.28% |
| Claude Haiku* | 92.00% | 95.00% |

\* Claude results were measured on a 300-review sample.

---

## Performance Improvement

### VADER → Naive Bayes

```text
+15.04% Accuracy Improvement
```

### Naive Bayes → Claude

```text
+8.66% Accuracy Improvement
```

### VADER → Claude

```text
+23.70% Accuracy Improvement
```

---

# 📋 Results Table

| Model | Accuracy | Macro-F1 | Hard-Cases Accuracy | Sec / 1k Predictions | Cost / 1k Predictions |
|---------|---------:|---------:|---------:|---------:|---------:|
| VADER | 68.30% | 68.40% | Not Measured | Not Measured | $0 |
| NLTK Naive Bayes | 83.34% | 83.28% | Not Measured | Not Measured | ~$0 |
| Claude Haiku | 92.00%* | 95.00%* | Not Measured | Not Measured | API Usage Required |

\* Calculated on a 300-review sample rather than the full test split.

---

# 🔬 Evaluation Notes

The milestone guideline recommends evaluating all models on the same 300-review test subset.

In this implementation:

- VADER was evaluated on the 10,000-review test split
- Naive Bayes was evaluated on the 10,000-review test split
- Claude Haiku was evaluated on a 300-review sample

Therefore, Claude's metrics should be interpreted as indicative rather than directly comparable.

---

# 🧠 Error Analysis

## Common VADER Failure Cases

- Sarcasm
- Context-dependent sentiment
- Mixed positive and negative opinions
- Complex sentence structures

Example:

```text
"The movie was terrible for an hour,
but the ending completely saved it."
```

---

## Common Naive Bayes Failure Cases

- Unseen vocabulary
- Domain-specific expressions
- Long reviews with conflicting sentiments
- Context requiring deeper semantic understanding

---

## Common Claude Failure Cases

- Ambiguous reviews
- Mixed sentiment reviews
- Prompt sensitivity
- Occasional neutral classifications for borderline cases

---

# 🚀 Key Findings

## VADER

Best for:

- Rapid prototyping
- Real-time monitoring
- Cost-sensitive applications

---

## Naive Bayes

Best for:

- Traditional machine learning workflows
- Production NLP systems
- Balanced performance and cost

---

## Claude Haiku

Best for:

- Highest sentiment classification accuracy
- Nuanced text interpretation
- Complex language understanding

---

# 💼 Business Applications

The techniques explored in this project can be applied to:

- Customer feedback analytics
- Product review platforms
- Brand sentiment monitoring
- Social media analysis
- Voice-of-customer initiatives
- Service desk ticket classification
- Market research

---

# 🛠 Technologies Used

## Programming

- Python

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

## Development Environment

- Jupyter Notebook
- Python Dotenv

---

# ⚙️ Installation

Install project dependencies:

```bash
pip install pandas numpy matplotlib seaborn nltk textblob vaderSentiment wordcloud scikit-learn anthropic python-dotenv
```

Download required NLTK resources:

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

Never commit API keys to GitHub or source control.

---

# ▶️ Running the Project

### Step 1

Place:

```text
IMDB_Dataset.csv
```

inside the project directory.

### Step 2

Run:

```text
01_classic_vader_naive_bayes.ipynb
```

This notebook:

- Cleans the dataset
- Trains the Naive Bayes model
- Evaluates VADER
- Produces evaluation metrics

### Step 3

Configure:

```env
ANTHROPIC_API_KEY
```

then run:

```text
02_claude_nlp.ipynb
```

This notebook:

- Sends reviews to Claude Haiku
- Performs prompt-based sentiment classification
- Compares Claude and VADER predictions
- Generates output files

Generated output:

```text
Sentiment_Analysis_IMDB_Dataset_with_claude.csv
```

---

# 🔮 Future Enhancements

- Evaluate all models on the same 300-review benchmark
- Create a curated hard-case dataset
- Record prediction latency metrics
- Measure LLM cost per 1,000 predictions
- Add Logistic Regression and SVM baselines
- Compare Claude, GPT, and Gemini
- Build an interactive Streamlit dashboard
- Deploy the project to a cloud environment

---

# 🏆 Conclusion

This project demonstrates the progression of sentiment analysis from traditional lexicon-based methods to machine learning and modern Large Language Models.

The results indicate:

```text
Claude Haiku
      ↑
Naive Bayes
      ↑
VADER
```

While Large Language Models achieve the highest classification accuracy, classical machine learning remains highly competitive when considering deployment simplicity, operational cost, and inference speed.

The most suitable solution ultimately depends on the specific business requirements, available resources, and accuracy expectations.
