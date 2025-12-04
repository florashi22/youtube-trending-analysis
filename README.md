# YouTube Trending Videos Analysis

A complete machine learning pipeline analyzing YouTube trending videos to optimize promotion budget allocation and maximize ROI.

## Business Problem

Determine which video categories to invest promotion budget in for maximum return on investment, based on historical trending data and predictive analytics.

## Key Findings

- **75-80%** of trending videos reach trending status within 7 days of publishing
- Hybrid content (Gaming-Dance-Viral) performs **260% better** than single-category content
- Classification models achieve **81% accuracy** in auto-categorizing videos
- Time series models successfully predict future category trends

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

1. **Focus promotion budget on videos 0-7 days after publishing** (optimal ROI window)
2. **Prioritize hybrid content** that crosses category boundaries (260% better performance)
3. **Use classification models** for auto-categorization and fraud detection
4. **Apply time series forecasting** to predict which categories will grow

## Skills needed
- Exploratory Data Analysis & Statistical Analysis
- Feature Engineering & Data Preprocessing
- Supervised Learning (Classification & Regression)
- Unsupervised Learning (Clustering)
- Time Series Forecasting
- Deep Learning (LSTM Neural Networks)
- Natural Language Processing (Word2Vec)
- Large Language Model Integration (LangChain)

