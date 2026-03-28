# Hospital Patient Readmission Risk Prediction Pipeline

A comprehensive machine learning pipeline for predicting hospital patient readmission risk. This project processes, analyzes, and models patient data to identify high-risk readmission cases, enabling proactive intervention and improved patient care.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Pipeline Stages](#pipeline-stages)
- [Data](#data)
- [Model](#model)
- [Output](#output)
- [Requirements](#requirements)
- [License](#license)

## Overview

Hospital readmission is a critical healthcare metric that impacts patient outcomes and healthcare costs. This project implements an end-to-end machine learning pipeline to:

1. **Ingest** raw patient data from CSV files
2. **Clean** and preprocess the data
3. **Analyze** statistical patterns and correlations
4. **Visualize** key insights interactively
5. **Train** a predictive model
6. **Generate** comprehensive reports

## Features

✅ **Automated Data Pipeline** - From raw data to predictions  
✅ **Statistical Analysis** - Correlation, hypothesis testing, skewness analysis  
✅ **Interactive Visualizations** - Plotly dashboards and matplotlib charts  
✅ **Machine Learning Model** - Logistic Regression for classification  
✅ **Comprehensive Reporting** - Excel and PDF reports with visualizations  
✅ **Logging & Monitoring** - Track pipeline execution with detailed logs  
✅ **Database Storage** - SQLite integration for data persistence  

## Project Structure

```
project-01-master/
├── main.py                      # Main pipeline orchestration
├── data_generation.py           # Generate sample/test data
├── scheduler.py                 # Task scheduling (future enhancement)
├── requirements.txt             # Python dependencies
├── README.md                    # This file
│
├── data/
│   ├── raw/                     # Raw input data
│   │   └── diabetic_data.csv
│   └── processed/               # Cleaned and processed data
│       ├── cleaned_data.csv
│       ├── correlations.csv
│       ├── summary_statistics.csv
│       ├── students.csv
│       └── hospital.db          # SQLite database
│
├── src/                         # Source code modules
│   ├── ingestion.py            # Data loading and database operations
│   ├── cleaning.py             # Data cleaning and preprocessing
│   ├── analysis.py             # Statistical analysis
│   ├── visualization.py        # Data visualization
│   ├── model.py                # ML model training and evaluation
│   ├── predict.py              # Prediction functionality
│   └── report.py               # Report generation
│
├── notebooks/
│   └── exploration.ipynb       # Data exploration notebook
│
├── reports/
│   └── dashboard.html          # Interactive dashboard
│
├── logs/
│   └── pipeline.log            # Execution logs
│
├── my_analysis/                # Analysis outputs
│   └── raw_data.xlsx           # Raw data export
│
└── venv/                        # Python virtual environment
```

## Installation

### Prerequisites
- Python 3.7 or higher
- pip package manager

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/hospital-readmission-prediction.git
   cd hospital-readmission-prediction
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   ```

3. **Activate virtual environment**

   **On Windows:**
   ```powershell
   .\venv\Scripts\Activate.ps1
   ```

   **On macOS/Linux:**
   ```bash
   source venv/bin/activate
   ```

4. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## Usage

### Run the Complete Pipeline

```bash
python main.py
```

This executes all pipeline stages in sequence:
- Phase 1: Data Ingestion
- Phase 2: Data Cleaning
- Phase 3: Statistical Analysis
- Phase 4: Visualization
- Phase 5: Model Training
- Phase 6: Report Generation

### Run Individual Modules

```bash
# Generate sample data
python data_generation.py

# Run specific analysis
python -c "from src.analysis import *; load_cleaned_data()"
```

### Make Predictions

```bash
python src/predict.py
```

## Pipeline Stages

### 1. **Data Ingestion** (`src/ingestion.py`)
- Loads raw CSV data from `data/raw/`
- Displays basic dataset information
- Saves data to SQLite database
- Exports raw data to Excel

### 2. **Data Cleaning** (`src/cleaning.py`)
- Replaces missing value markers (e.g., "?")
- Removes useless/irrelevant columns
- Handles missing values with appropriate strategies
- Cleans target variable
- Outputs clean dataset to CSV

### 3. **Statistical Analysis** (`src/analysis.py`)
- Descriptive statistics (mean, median, std dev)
- Correlation matrix analysis
- Hypothesis testing (chi-square, t-tests)
- Skewness and kurtosis analysis
- Generates summary statistics CSV

### 4. **Visualization** (`src/visualization.py`)
- Readmission rate by age groups
- Correlation heatmaps
- Medication distribution plots
- Time in hospital analysis
- Interactive Plotly dashboards

### 5. **Model Training** (`src/model.py`)
- Encodes categorical variables
- Scales numerical features
- Splits data (80% train, 20% test)
- Trains Logistic Regression classifier
- Evaluates with accuracy, confusion matrix, classification report
- Saves trained model as pickle file

### 6. **Report Generation** (`src/report.py`)
- Creates Excel reports with visualizations
- Generates PDF reports with findings
- Includes model performance metrics

## Data

### Input Data
- **Source**: `data/raw/diabetic_data.csv`
- **Format**: CSV
- **Target Variable**: Readmission status (binary)
- **Features**: Patient demographics, medical procedures, medications, etc.

### Output Data
- **Cleaned Data**: `data/processed/cleaned_data.csv`
- **Statistics**: `data/processed/summary_statistics.csv`
- **Correlations**: `data/processed/correlations.csv`
- **Database**: `data/processed/hospital.db`

## Model

### Algorithm
**Logistic Regression** - Binary classification to predict readmission risk

### Features
- Handles categorical and numerical variables
- L2 regularization to prevent overfitting
- Probability-based predictions

### Performance Metrics
- Accuracy Score
- Confusion Matrix
- Classification Report (Precision, Recall, F1-Score)

### Model Persistence
Trained model saved as `hospital_readmission_model.pkl` for future predictions

## Output

The pipeline generates:

1. **Logs**: `logs/pipeline.log` - Detailed execution logs
2. **Excel Reports**: Patient and model analysis reports
3. **PDF Reports**: Formatted reports with visualizations
4. **Dashboard**: Interactive HTML dashboard with Plotly
5. **Processed Data**: Clean CSV files and SQLite database
6. **Model**: Serialized pickle file for predictions

## Requirements

```
kaggle            # Dataset downloads
pandas            # Data manipulation
numpy             # Numerical computing
matplotlib        # Static visualizations
seaborn          # Statistical visualizations
plotly           # Interactive visualizations
scipy            # Scientific computing
statsmodels      # Statistical modeling
scikit-learn     # Machine learning
sqlalchemy       # Database ORM
openpyxl         # Excel file handling
reportlab        # PDF generation
schedule         # Task scheduling
jupyter          # Jupyter notebooks
ipykernel        # Jupyter kernel
```

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Author

Created for healthcare analytics and patient readmission risk prediction.

## Acknowledgments

- Dataset: Kaggle Hospital Readmission Dataset
- ML Libraries: scikit-learn, pandas, numpy
- Visualization: matplotlib, seaborn, plotly

---

**Last Updated**: March 2026

For questions or issues, please open an issue on GitHub.
