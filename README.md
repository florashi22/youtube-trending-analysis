# YouTube Trending Videos Analysis

A complete machine learning pipeline analyzing YouTube trending videos to optimize promotion budget allocation and maximize ROI.

## Business Problem

Determine which video categories to invest promotion budget in for maximum return on investment, based on historical trending data and predictive analytics.

## Executive Summary

We analyzed historical YouTube trending data to determine how to allocate promotion budget for maximum ROI.

### Key Insight:
**The first 7 days after publishing represent the highest-leverage investment window.**

### What this means:
- Budget should be deployed early, not evenly over time
- Hybrid content strategies significantly outperform single-category approaches
- Predictive models can guide investment decisions with ~80% accuracy

### Recommendation:
Shift from reactive promotion to **predictive, front-loaded investment strategy**


## Promotion Budget Allocation Framework

We propose a simple decision rule for maximizing ROI:

**Invest if:**
- Video is within 0–7 days of publishing
- Category shows upward trend in forecast
- Content falls into high-performing hybrid clusters

### Priority Order:
1. Early-stage videos (highest impact)
2. Hybrid content (highest ROI multiplier)
3. Trending categories (future growth)

If only one factor can be optimized: prioritize **early engagement window**

## Key Findings

- **Early performance is critical:** 75–80% of trending videos peak within the first 7 days  
  Budget should be front-loaded to maximize early momentum

- **Hybrid content dominates ROI:** Multi-category videos outperform single-category by 260%  
  Allocate budget toward cross-category content strategies

- **Predictability is achievable:** Models reach 81% classification accuracy  
  Enables scalable, automated investment decisions

- **Trend cycles are forecastable:** Time series models identify category growth patterns  
  Allows proactive budget allocation before trends peak

## Project Overview

This project implements a complete data science workflow:

1. **Exploratory Data Analysis** - Understand data patterns and distributions
2. **Data Preprocessing** - Outlier detection and removal using statistical methods
3. **Clustering Analysis** - Discover hidden video patterns using K-Means and Word2Vec
4. **Classification** - Auto-categorize videos with Logistic Regression, Random Forest, and XGBoost
5. **Time Series Forecasting** - Predict future trends using ARIMA and LSTM
6. **LLM Integration** - Generate engagement content using LangChain and HuggingFace

## Tech Stack

- **Languages:** Python 3.8+
- **Data Analysis:** Pandas, NumPy
- **Machine Learning:** Scikit-learn, XGBoost
- **Deep Learning:** TensorFlow/Keras (LSTM)
- **NLP:** Gensim (Word2Vec), LangChain, HuggingFace Transformers
- **Time Series:** Statsmodels (ARIMA)
- **Visualization:** Matplotlib, Seaborn

## Project Structure

```
youtube-trending-analysis/
├── notebooks/           # Jupyter notebooks (01-06)
│   ├── 01_EDA.ipynb
│   ├── 02_Data_Preprocessing.ipynb
│   ├── 03_Clustering.ipynb
│   ├── 04_Classification.ipynb
│   ├── 05_Time_Series_Forecasting.ipynb
│   └── 06_LLM_Attempts.ipynb
├── data/               # Dataset (download separately)
├── src/                # Reusable utility modules
├── results/            # Saved plots and models
└── README.md
```

## Getting Started

### Prerequisites
- Python 3.8 or higher
- Virtual environment (recommended)

### Installation

```bash
# Clone repository
git clone https://github.com/yourusername/youtube-trending-analysis.git
cd youtube-trending-analysis

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Download Data

1. Download dataset from [Kaggle](https://www.kaggle.com/datasets/datasnaek/youtube-new)
2. Place `USvideos.csv` in the `data/` folder

### Run Notebooks

Open notebooks in order using Jupyter or VS Code:

```bash
jupyter notebook notebooks/01_EDA.ipynb
```

## Results Summary

| Model | Task | Accuracy/Performance |
|-------|------|---------------------|
| Random Forest | Classification | 75% |
| XGBoost | Classification | 81% |
| ARIMA | Time Series | Outperforms Linear Regression |
| LSTM | Time Series | Captures complex patterns |
| K-Means | Clustering | Discovers 5 hidden patterns |

## Business Recommendations

### 1. Front-load Promotion Spend
- Allocate 70–80% of budget within first 7 days
- Rationale: majority of trending success occurs early

### 2. Invest in Hybrid Content Strategy
- Encourage creators to combine categories (e.g., Gaming + Viral)
- Expected uplift: ~2.6x performance

### 3. Implement Predictive Budget Allocation
- Use classification + time series models to guide spend
- Shift from reactive → data-driven investment

### 4. Build a Trend Monitoring System
- Continuously track category momentum
- Reallocate budget dynamically based on forecasts

## Proposed Experiments (A/B Testing)

### Experiment 1: Early Promotion Timing
- Hypothesis: Investing within first 48 hours increases trending probability
- Metric: Trending rate, total views

### Experiment 2: Hybrid vs Single Category Content
- Hypothesis: Hybrid content drives higher engagement
- Metric: Watch time, engagement rate

### Experiment 3: Title Optimization
- Hypothesis: Optimized titles improve click-through rate
- Metric: CTR, average view duration

## Skills needed
- Exploratory Data Analysis & Statistical Analysis
- Feature Engineering & Data Preprocessing
- Supervised Learning (Classification & Regression)
- Unsupervised Learning (Clustering)
- Time Series Forecasting
- Deep Learning (LSTM Neural Networks)
- Natural Language Processing (Word2Vec)
- Large Language Model Integration (LangChain)

