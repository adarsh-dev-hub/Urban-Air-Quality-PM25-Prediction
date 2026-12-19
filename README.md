# Urban Air Quality & PM2.5 Prediction and Analysis

## Project Overview

This Machine Learning project analyzes urban air pollution
and predicts PM2.5 concentrations using historical data.

## Dataset

- Dataset: Beijing PM2.5
- Source: UCI Machine Learning Repository
- Period: 2010–2014
- Original Records: 43824
- Cleaned Records: 41757
- Target: PM2.5

This is a Beijing air-quality case study, not an Indian dataset.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Google Colab

## Machine Learning Algorithms

1. Linear Regression
2. Decision Tree Regression
3. Random Forest Regression

## Model Performance

| Model | MAE | RMSE | R2 Score |
|---|---:|---:|---:|
| Random Forest | 46.0659 | 67.1443 | 0.4928 |\n| Linear Regression | 52.8557 | 73.3594 | 0.3946 |\n| Decision Tree | 56.1759 | 86.2645 | 0.1628 |\n

## Best Model

Random Forest

## Sample Prediction

Predicted PM2.5: 55.16 µg/m³

## Project Visualizations

### 1. PM2.5 Distribution
![PM2.5 Distribution](https://github.com/adarsh-dev-hub/Urban-Air-Quality-PM25-Prediction/raw/main/visualizations/pm25_distribution.png)

### 2. PM2.5 Time Series
![PM2.5 Time Series](https://github.com/adarsh-dev-hub/Urban-Air-Quality-PM25-Prediction/raw/main/visualizations/pm25_time_series.png)

### 3. Monthly Pollution Analysis
![Monthly Pollution](https://github.com/adarsh-dev-hub/Urban-Air-Quality-PM25-Prediction/raw/main/visualizations/monthly_pollution.png)

### 4. Hourly Pollution Analysis
![Hourly Pollution](https://github.com/adarsh-dev-hub/Urban-Air-Quality-PM25-Prediction/raw/main/visualizations/hourly_pollution.png)

### 5. Correlation Heatmap
![Correlation Heatmap](https://github.com/adarsh-dev-hub/Urban-Air-Quality-PM25-Prediction/raw/main/visualizations/correlation_heatmap.png)

### 6. PM2.5 vs Temperature
![PM2.5 vs Temperature](https://github.com/adarsh-dev-hub/Urban-Air-Quality-PM25-Prediction/raw/main/visualizations/pm25_vs_temperature.png)

### 7. Wind Direction Analysis
![Wind Direction](https://github.com/adarsh-dev-hub/Urban-Air-Quality-PM25-Prediction/raw/main/visualizations/wind_direction.png)

### 8. Model Comparison
![Model Comparison](https://github.com/adarsh-dev-hub/Urban-Air-Quality-PM25-Prediction/raw/main/visualizations/model_comparison.png)

### 9. Actual vs Predicted PM2.5
![Actual vs Predicted](https://github.com/adarsh-dev-hub/Urban-Air-Quality-PM25-Prediction/raw/main/visualizations/actual_vs_predicted.png)
## Project Structure

- data/
- models/
- visualizations/
- model_comparison.csv
- prediction_results.csv
- project_summary.txt
- README.md
- requirements.txt

## How to Run

1. Open Google Colab.
2. Upload the Beijing PM2.5 dataset ZIP file.
3. Run the project notebook.
4. Review the visualizations and model performance.

## Evaluation Metrics

- MAE: Mean Absolute Error
- RMSE: Root Mean Squared Error
- R2: Coefficient of Determination

## Limitations

- Uses historical Beijing air-quality data.
- Predictions are estimates, not real-time measurements.
- Performance depends on historical data patterns.
- Not intended for official pollution monitoring.

## Author

Adarsh

## Dataset License

CC BY 4.0
