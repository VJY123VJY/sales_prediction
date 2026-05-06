# Crop Market Prediction

This project focuses on predicting crop sales/market trends across different states in India using various time-series forecasting and machine learning models.

## Project Structure

- `data/`: Contains the dataset and analysis files.
  - `data.xlsx`: The primary dataset containing sales records.
  - `crop_prediction_analysis.ipynb`: Jupyter notebook detailing data preprocessing, feature engineering, and model training.
  - `best_model.pkl`: The trained model exported for production use.
  - `requirements.txt`: Python dependencies required to run the project.

## Workflow

1. **Data Preprocessing**: 
   - Aggregating sales by date and state.
   - Handling missing values and ensuring continuous time series.
2. **Feature Engineering**:
   - Lag features (1, 7, and 30 days).
   - Rolling window statistics (7-day mean and standard deviation).
   - Time-based features (Day of the week, Month).
   - Holiday markers for India.
3. **Model Training & Comparison**:
   - XGBoost Regressor
   - SARIMAX (ARIMA)
   - Facebook Prophet
   - Long Short-Term Memory (LSTM) Neural Networks
4. **Evaluation**: Models are evaluated based on Root Mean Squared Error (RMSE) to identify the most accurate forecasting method.

## Getting Started

### Prerequisites

Ensure you have Python installed. It is recommended to use a virtual environment.

### Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```

### Running the Analysis

Open the Jupyter notebook to see the full analysis and model comparison:

```bash
jupyter notebook data/crop_prediction_analysis.ipynb
```

## Models Performance

The project evaluates multiple models. In current experiments, the **LSTM** and **XGBoost** models have shown the most promising results for this dataset.

---
*Developed for Crop Market Analysis and Forecasting.*
