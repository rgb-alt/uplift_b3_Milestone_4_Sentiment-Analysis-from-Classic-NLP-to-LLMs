# Sentiment Project: IMDb Reviews from Classic NLP to an LLM

Written for: developers and reviewers opening this repo for the first time.

## Overview

This project compares three approaches to binary sentiment classification of IMDb movie reviews:

- **VADER**: a rule-based lexicon model (no training, no API).
- **NLTK + Naive Bayes**: a bag-of-words classifier trained on 40,000 reviews.
- **Claude Haiku (`claude-haiku-5-5`)**: zero-shot classification through the Anthropic API.

The question: when is a simple model good enough, and when does an LLM justify its extra cost and latency?

## Repository Layout

```text
sentiment-project/
  README.md
  requirements.txt
  prompts.md                 # Claude system prompt
  data/
    IMDB_Dataset.csv         # 50,000 labeled reviews (input)
    Sentiment_Analysis_IMDB_Dataset_with_claude.csv   # 300-review Claude output
  notebooks/
    01_data.ipynb
    02_vader.ipynb
    03_classic_ml.ipynb
    04_llm.ipynb
    05_compare.ipynb
  results/
    metrics.csv
    llm_cache.jsonl
    charts/
      accuracy_by_model.png
      macro_f1_by_model.png
```

## Dataset

- 50,000 reviews, 25,000 positive and 25,000 negative, no missing values.
- Labels are binary. The dataset has no neutral class.
- Cleaning (`clean_review`): decodes HTML entities, removes HTML tags, URLs, email addresses, `@mentions` and `#hashtags`, and most symbols. It keeps letters, digits, and `! ? . , ' : ; ( ) -`, so most emoticons are removed.

### Splits

- Stratified 80/20 train/test split, `random_state=42`: 40,000 train, 10,000 test.
- Evaluation sample: 300 reviews from the test split (150 per class), `random_state=42`. All three models are scored on these same 300 reviews.

## Setup

```bash
pip install -r requirements.txt
python -m nltk.downloader stopwords vader_lexicon
```

Create a `.env` file in `sentiment-project/` (it is not committed):

```env
ANTHROPIC_API_KEY=your_api_key_here
```

## Running the Project

Run the notebooks in order from the `notebooks/` folder:

1. `01_data.ipynb`
2. `02_vader.ipynb`
3. `03_classic_ml.ipynb`
4. `04_llm.ipynb`: calls the Claude API for each of the 300 reviews. This costs API credits.
5. `05_compare.ipynb`: builds the results table and charts.

## Method Details

### VADER

Each review gets a compound score from the VADER lexicon. The notebooks label it positive if the score is at least 0.05, negative if at most -0.05, and neutral otherwise. The neutral label is outside the binary ground truth, so neutral predictions count as errors.

### NLTK + Naive Bayes

- Tokenizer: NLTK `TweetTokenizer` (lowercase, long repeats shortened, handles removed).
- Negation: `mark_negation` tags words after "not" and similar words with `_NEG`.
- Stopwords: NLTK English stopwords, minus `no, nor, not, very, too, against` and `n't` forms.
- Features: presence of the 3,000 most frequent training tokens.
- Classifier: `NaiveBayesClassifier`, trained on the 40,000 training reviews. It outputs only positive or negative.

### Claude Haiku

- Model: `claude-haiku-5-5`, extended thinking disabled, `max_tokens=10`.
- System prompt: `prompts.md`. It asks for exactly one lowercase word: positive, neutral, or negative.
- Any reply that is not one of those three words is mapped to neutral.

## Results

### 300-review common sample

| Model | Accuracy | Macro-F1 (binary) | Sec / 1k predictions | Cost / 1k predictions |
|---|---:|---:|---:|---:|
| VADER | 0.700 | 0.692 | 2.31 | $0 |
| NLTK + Naive Bayes | 0.840 | 0.840 | 3.43 | $0 |
| Claude Haiku | 0.920 | 0.950 | 745.67 | $0.058 |

Notes:

- Speed is measured on this machine. Times vary with hardware and network. Claude calls run sequentially, one review at a time.
- Cost uses $0.10 per million input tokens and $0.50 per million output tokens, the list prices reported by third-party sources at the time of measurement. Check Anthropic's pricing page before budgeting.
- Claude's results vary between runs. A later re-run on the same 300 reviews gave 0.897 accuracy and 0.940 macro-F1.
- Hard-case accuracy has not been measured.

### Full 10,000-review test split

| Model | Accuracy | Macro-F1 (binary) |
|---|---:|---:|
| VADER (±0.05) | 0.694 | 0.688 |
| NLTK + Naive Bayes | 0.833 | 0.833 |

Claude was not run on the full test split.

## Key Findings

- Claude Haiku has the highest accuracy and macro-F1 on the 300-review sample, but it is about 200 times slower per prediction than Naive Bayes in this run and costs about $0.06 per 1,000 reviews.
- Naive Bayes is the best trade-off among the classic methods: it is much more accurate than VADER and costs nothing to run, but it needs labeled training data and only knows the vocabulary it was trained on.
- VADER needs no training data or API, but it is the least accurate of the three.

## Limitations

- **Small sample.** With 300 reviews, one review is about 0.33 percentage points. Differences of a few points are within noise.
- **Binary ground truth.** Human labels have no neutral class, so VADER and Claude's neutral answers count as errors.
- **One prompt, one run for the LLM.** Results depend on the prompt and can vary between runs. No prompt tuning or few-shot examples were tried.
- **Timing and prices** depend on the machine, network, and current API pricing.
