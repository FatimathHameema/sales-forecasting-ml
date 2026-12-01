# Sales Forecasting System

A machine learning-based web application developed as an undergraduate research project to predict sales using the BigMart sales dataset. The system provides a web interface for generating sales predictions and exploring results, with an AI-powered assistant to help users understand the forecasting process.

## Project Overview

Accurate sales forecasting can help businesses make informed decisions about inventory, planning, and resource allocation. This project explores machine learning techniques for predicting sales and presents the results through a web-based application.

The project compares multiple models and uses the Random Forest model as the final forecasting model based on its performance across the evaluation metrics tested.

## Features

- Sales prediction using a trained machine learning model
- Web-based interface built with Flask
- Comparison of forecasting models
- Results and prediction data handled through CSV files
- AI-powered assistant integrated with the Gemini API
- Dashboard for viewing forecasting results

## Models Evaluated

The following approaches were explored:

- Random Forest
- Decision Tree
- Hybrid Random Forest–Decision Tree model
- XGBoost

Models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² score

Random Forest was selected as the final model based on the evaluation conducted in this project.

## Technologies Used

- **Programming language:** Python
- **Web framework:** Flask
- **Machine learning:** scikit-learn, XGBoost
- **Data processing:** Pandas, NumPy
- **Frontend:** HTML, CSS, JavaScript
- **AI integration:** Google Gemini API
- **Data format:** CSV

## Project Structure

```text
sales-forecasting-system/
├── README.md
├── app.py
├── model.pkl
├── feature_names.pkl
├── predictions.csv
├── requirements.txt
├── sc.sav
├── test.csv
├── train.csv
├── templates/
└── static/
```

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd sales-forecasting-system
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

macOS/Linux:

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the Gemini API

```bash
# Windows PowerShell
$env:GEMINI_API_KEY="your-api-key"
```

```bash
# macOS/Linux
export GEMINI_API_KEY="your-api-key"
```

### 5. Run the application

```bash
python app.py
```

Open the local address shown in the terminal to access the application.

## Dataset

The project uses the BigMart sales dataset for model development and evaluation. Refer to the project files or dataset source for details about the features and preprocessing applied.

## Research Report

This project is also documented in the following academic research paper:

**Harnessing Advanced Algorithms for Sales Forecasting**  
Fatimath Hameema Sherin  
[Zenodo record](https://doi.org/10.5281/zenodo.24624340)

## Future Improvements

- Evaluate the model on additional datasets
- Explore further feature engineering and model optimisation
- Improve the usability and accessibility of the dashboard
- Expand the AI assistant's support for interpreting forecasting results

## Author

**Fatimath Hameema Sherin**

Computer Science graduate interested in artificial intelligence, machine learning, and computer vision.

## Disclaimer

This project was developed for academic purposes. Forecasts are model-generated estimates and should not be treated as guaranteed sales outcomes.
