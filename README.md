# Sentiment Project

## Overview

This project compares VADER, NLTK + Naive Bayes, and a Claude zero-shot LLM on IMDb movie reviews.

## Repository Layout

```text
sentiment-project/
  README.md
  requirements.txt
  prompts.md
  data/
  notebooks/
    01_data.ipynb
    02_vader.ipynb
    03_classic_ml.ipynb
    04_llm.ipynb
    05_compare.ipynb
  results/
    metrics.csv
      charts/
```

## Setup

```bash
pip install -r requirements.txt
```

Create a `.env` file and set:

```env
ANTHROPIC_API_KEY=your_api_key_here
```

## Running the Project

1. Run `notebooks/01_data.ipynb`.
2. Run `notebooks/02_vader.ipynb`.
3. Run `notebooks/03_classic_ml.ipynb`.
4. Run `notebooks/04_llm.ipynb`.
5. Run `notebooks/05_compare.ipynb`.
