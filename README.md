# Seoul Bike Rental Prediction

A machine learning project to predict bike rental demand in Seoul using weather and temporal data.

## Project Overview

This project analyzes and predicts bike rental patterns in Seoul using historical data that includes weather conditions, temporal factors, and bike rental counts. The goal is to build a predictive model that can help bike sharing services optimize their operations.

## Dataset

**File:** `SeoulBikeData.csv`

The dataset contains bike rental data from Seoul with the following features:

### Features
- **Date**: Date of the record
- **Rented Bike Count**: Number of bikes rented (target variable)
- **Hour**: Hour of the day (0-23)
- **Temperature(°C)**: Temperature in Celsius
- **Humidity(%)**: Relative humidity percentage
- **Wind speed (m/s)**: Wind speed in meters per second
- **Visibility (10m)**: Visibility in units of 10 meters
- **Dew point temperature(°C)**: Dew point temperature
- **Solar Radiation (MJ/m2)**: Solar radiation
- **Rainfall(mm)**: Rainfall amount
- **Snowfall (cm)**: Snowfall amount
- **Seasons**: Season (Winter, Spring, Summer, Autumn)
- **Holiday**: Holiday status (Holiday, No Holiday)
- **Functioning Day**: Whether the bike rental system was functioning (Yes/No)

### Dataset Statistics
- **Size**: 8,760 records (1 year of hourly data)
- **Time Period**: December 2017 - November 2018
- **Target Variable**: Rented Bike Count (ranges from 0 to 3,556 bikes)

## Code Structure

### Main Notebook: `code.ipynb`

The Jupyter notebook contains the following sections:

1. **Data Loading and Exploration**
   - Import necessary libraries (numpy, matplotlib, pandas)
   - Load the Seoul bike data with proper encoding
   - Initial data exploration and visualization

2. **Data Preprocessing**
   - Feature selection (excluding Date column, using all other features except target)
   - Categorical encoding using OneHotEncoder for:
     - Seasons (Winter, Spring, Summer, Autumn)
     - Holiday status (Holiday, No Holiday)
   - Feature transformation using ColumnTransformer

3. **Feature Engineering**
   - One-hot encoding of categorical variables
   - Data type conversion and normalization
   - Feature matrix preparation

4. **Model Training**
   - Train-test split with stratification
   - Feature scaling using StandardScaler
   - XGBoost Regressor implementation
   - Model evaluation and performance metrics

5. **Results Visualization**
   - Actual vs predicted values comparison
   - Performance metrics analysis

## Key Insights from Data

- **Temporal Patterns**: Bike usage varies significantly by hour and season
- **Weather Impact**: Temperature, humidity, and weather conditions strongly influence rental patterns
- **Seasonal Trends**: Different seasons show distinct rental patterns
- **Holiday Effects**: Holiday status affects bike rental demand

## Technologies Used

- **Python 3.x**
- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computations
- **matplotlib**: Data visualization
- **scikit-learn**: Machine learning preprocessing and evaluation
  - `ColumnTransformer`: Feature preprocessing pipeline
  - `OneHotEncoder`: Categorical variable encoding
  - `StandardScaler`: Feature scaling
  - `train_test_split`: Data splitting
  - `LabelEncoder`: Target variable encoding
- **XGBoost**: Gradient boosting machine learning model
  - `XGBRegressor`: Main regression model

## Getting Started

### Prerequisites
```bash
pip install pandas numpy matplotlib scikit-learn xgboost jupyter
```

### Running the Project
1. Clone or download the project files
2. Ensure `SeoulBikeData.csv` is in the same directory as `code.ipynb`
3. Open Jupyter Notebook:
   ```bash
   jupyter notebook code.ipynb
   ```
4. Run all cells to execute the analysis

## Machine Learning Pipeline

### Data Preprocessing
1. **Categorical Encoding**: OneHotEncoder for columns 10 (Seasons) and 11 (Holiday)
2. **Feature Selection**: All features except Date and target variable
3. **Target Encoding**: LabelEncoder for 'Functioning Day' target variable
4. **Data Splitting**: 80-20 train-test split with stratification
5. **Feature Scaling**: StandardScaler normalization

### Model Implementation
- **Algorithm**: XGBoost Regressor
- **Type**: Gradient Boosting Machine Learning
- **Task**: Regression (predicting bike rental counts)

### Model Performance
- **Accuracy**: 99.83%
- **ROC AUC Score**: 0.983
- **Average Precision Score**: 0.999

The model shows excellent performance with very high accuracy and strong predictive capabilities.

## Future Enhancements

- [x] Model training and evaluation (XGBoost implemented)
- [ ] Feature importance analysis
- [ ] Time series forecasting
- [ ] Advanced visualization and insights
- [ ] Model deployment and API creation
- [ ] Cross-validation and hyperparameter tuning
- [ ] Comparison with other algorithms (Random Forest, Linear Regression)
- [ ] Model interpretability analysis

## File Structure
```
bike rental prediction/
├── code.ipynb              # Main analysis notebook
├── SeoulBikeData.csv       # Dataset
└── README.md              # Project documentation
```

## Contributing

Feel free to fork this project and submit pull requests for improvements or additional features.

## License

This project is open source and available under the MIT License.

---

*This project is part of a data science learning journey focusing on practical machine learning applications in urban mobility and transportation.*
