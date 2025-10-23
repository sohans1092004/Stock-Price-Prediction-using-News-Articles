# Stock Price Prediction Using News Sentiment and LSTM Networks

## Overview
This project focuses on predicting stock price movements by integrating historical Dow Jones data with financial news sentiment.  
A hybrid LSTM-based deep learning model was designed to capture both temporal dependencies in price data and market sentiment derived from daily news headlines.  

By incorporating sentiment-driven textual data, the model achieved a 3–4% improvement in forecasting accuracy compared to a price-only baseline.

---

## Project Architecture

### 1. Data Collection
- Historical stock data sourced from the **Kaggle DJIA dataset**.  
- Daily financial news headlines obtained from the **Combined News DJIA dataset**.  
- Additional live news headlines scraped from sources such as **BBC News** using `BeautifulSoup` and `requests`.

### 2. Data Preprocessing
- Concatenated top daily news headlines into a single text block per day.  
- Applied **Latent Semantic Analysis (LSA)** summarization using the `sumy` library to extract key information.  
- Cleaned and normalized text by removing punctuation, special symbols, and redundant spaces.  
- Generated sentiment scores using **VADER** from the `nltk.sentiment` module.

### 3. Feature Engineering
- Created daily sentiment features representing aggregated market tone.  
- Constructed 60-day price sequences for time-series input to the model.  
- Combined numeric (price) and textual (sentiment) features to enhance predictive performance.

### 4. Model Development
- **Stock-only Model:** LSTM network using sequential price data.  
- **News-only Model:** Bidirectional LSTM with Attention mechanism for textual sentiment modeling.  
- **Hybrid Model:** Combined LSTM outputs with sentiment features for multimodal prediction.

### 5. Evaluation
- **Loss Function:** Mean Squared Error (MSE)  
- **Performance Metric:** Mean Absolute Error (MAE)  
- Integration of news sentiment improved accuracy by 3–4% compared to baseline results.

---

## Technologies and Tools

- **Programming Language:** Python  
- **Deep Learning Frameworks:** TensorFlow, Keras  
- **NLP Libraries:** spaCy, Sumy, NLTK (VADER)  
- **Data Processing:** Pandas, NumPy  
- **Web Scraping:** BeautifulSoup, Requests  
- **Visualization:** Matplotlib, Seaborn  

---

## Key Results

- Developed an end-to-end LSTM-based forecasting system combining numerical and textual data sources.  
- Demonstrated the influence of financial news sentiment on stock market trends.  
- Achieved measurable improvement in predictive accuracy (3–4%) over price-only models.  

---

To run this project, you need to set up a Python environment and install the required libraries.

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/sohans1092004/duplicate-question-pairs.git](https://github.com/sohans1092004/duplicate-question-pairs.git)
    ```

2.  **Navigate to the project directory:**
    ```bash
    cd duplicate-question-pairs
    ```

3.  **Install the necessary packages:**
    ```bash
    pip install -r requirements.txt
    ```

## Future Enhancements

- Incorporate transformer-based models (e.g., **BERT**) for advanced sentiment extraction.  
- Expand the framework to **intraday stock prediction** using streaming data.  
- Develop an **interactive visualization dashboard** for real-time forecasting.

