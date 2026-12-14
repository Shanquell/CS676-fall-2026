# COVID-19 Time-Series Forecasting in Europe

## Project Overview

This project analyzes and forecasts COVID-19 cases in European countries using World Health Organization (WHO) data from 2020–2022. The analysis identifies trends, seasonal patterns, and changes in reported cases.

Three forecasting models were developed and compared:

- Baseline Forecasting Model
- Autoregressive Integrated Moving Average (ARIMA)
- Holt-Winters Exponential Smoothing

The objective was to determine which forecasting method most accurately predicts short-term changes in COVID-19 cases.

## Why I Chose This Project

I chose this project because COVID-19 had a major impact on global public health, and forecasting can help researchers understand how infectious diseases change over time.

This project allowed me to apply time-series analysis to real-world health data and examine whether forecasting models can predict short-term changes in COVID-19 cases. Accurate forecasting could support public health surveillance, resource allocation, and disease prevention strategies.

## Technologies and Tools Used

| Technology | Purpose |
|------------|---------|
| Python | Programming and statistical analysis |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Statsmodels | Time-series analysis and forecasting |
| Scikit-learn | Model performance evaluation |
| WHO COVID-19 Dataset | Public health data source |

### Statistical and Analytical Methods

- Exploratory Data Analysis (EDA)
- Time-Series Analysis
- Seasonal Decomposition
- Baseline Forecasting
- ARIMA Modeling
- Holt-Winters Exponential Smoothing
- Chronological Train-Test Split
- Model Performance Evaluation

### Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

## Dataset

The dataset was obtained from the World Health Organization (WHO) and contains reported COVID-19 cases.

- **Source:** World Health Organization (WHO)
- **Geographic Region:** Europe
- **Study Period:** 2020–2022
- **Frequency:** Weekly
- **Target Variable:** Confirmed COVID-19 Cases

WHO COVID-19 Dashboard: https://data.who.int/dashboards/covid19

## How to Run/Reproduce This Project

### Step 1: Install Python

Download and install Python from:

https://www.python.org/downloads/

### Step 2: Download the Repository

Clone or download this GitHub repository to your local computer.

### Step 3: Download the Dataset

Download the WHO COVID-19 dataset and place it in the appropriate project directory.

Ensure that the dataset filename and file path match those specified in the Python script.

### Step 4: Install Required Libraries

Open Windows PowerShell or a terminal and run:

```bash
pip install pandas numpy matplotlib statsmodels scikit-learn
```

### Step 5: Run the Project

Navigate to the project directory and execute the analysis file:

```bash
python main.py
```

### Step 6: Review the Results

The program performs the following tasks:

1. Loads the WHO COVID-19 dataset.
2. Filters observations to European countries from 2020–2022.
3. Cleans and prepares the time-series data.
4. Performs exploratory data analysis.
5. Examines trends and seasonal patterns.
6. Creates an 80/20 chronological train-test split.
7. Develops the baseline forecasting model.
8. Trains the ARIMA model.
9. Trains the Holt-Winters exponential smoothing model.
10. Calculates MAE and RMSE for model comparison.
11. Generates forecast visualizations.

## Results and Conclusions

### Model Performance

| Model | Performance | Key Finding |
|-------|-------------|-------------|
| Baseline | Best | Produced the lowest forecasting errors |
| ARIMA | Second Best | Generated smoother forecasts but struggled with sudden changes |
| Holt-Winters Exponential Smoothing | Lowest | Produced the largest forecasting errors |

The baseline model produced the lowest forecasting errors and performed better than ARIMA and exponential smoothing.

ARIMA generated smoother forecasts but had difficulty capturing sudden changes in reported COVID-19 cases. Holt-Winters exponential smoothing produced the largest forecasting errors.

### Key Findings

- COVID-19 cases demonstrated strong short-term persistence.
- Reported infections exhibited significant volatility.
- Traditional time-series models struggled to predict sudden pandemic waves.
- More complex forecasting models did not necessarily outperform simpler baseline methods.
- Structural changes limited forecasting accuracy.

### Conclusion

Traditional time-series forecasting models had difficulty predicting sudden pandemic waves and structural changes in COVID-19 cases.

The superior performance of the baseline model highlights the importance of comparing advanced statistical models against simpler forecasting methods before selecting a final model.

This project demonstrates the application of statistical modeling, time-series forecasting, and predictive analytics to public health surveillance.

## Future Improvements

Future research could improve forecasting accuracy through:

- ARIMA hyperparameter tuning
- Seasonal ARIMA (SARIMA)
- Seasonal ARIMA with Exogenous Variables (SARIMAX)
- Machine learning forecasting models
- Deep learning models such as Long Short-Term Memory (LSTM)
- Time-series cross-validation
- Incorporation of vaccination rates
- Incorporation of population mobility patterns
- Evaluation of government policies and public health interventions
- Consideration of emerging COVID-19 variants

## Skills Demonstrated

- Python Programming
- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- Statistical Analysis
- Time-Series Forecasting
- Predictive Modeling
- Model Development and Evaluation
- Data Visualization
- Public Health Data Analysis
- Epidemiological Surveillance
- Analytical Problem-Solving

## Acknowledgments

The World Health Organization (WHO) for providing publicly available COVID-19 surveillance data used in this project.
