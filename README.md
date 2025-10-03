# AI Model for Air Quality Index (AQI) Analysis
A machine learning project that predicts Air Quality Index (AQI) based on various pollutant parameters using Random Forest Regression.

# 📋 Project Overview
This project analyzes air quality data and builds a predictive model to estimate AQI values based on four key pollutant indices:

SOi (Sulfur Dioxide Index)

Noi (Nitrogen Dioxide Index)

Rpi (Respirable Particulate Matter Index)

SPMi (Suspended Particulate Matter Index)

# 🚀 Features
Data Preprocessing: Handles missing values and cleans the dataset

AQI Calculation: Computes individual pollutant indices and overall AQI

Machine Learning: Implements Random Forest Regressor for prediction

Interactive Prediction: Allows users to input pollutant values and get AQI predictions

Visualization: Provides scatter plots for model performance analysis

# 📊 Dataset
The dataset contains air quality measurements with the following key columns:

so2, no2, rspm, spm - Pollutant concentrations

state, location - Geographical information

Calculated indices: SOi, Noi, Rpi, SPMi

Target variable: AQI

# 🛠️ Installation
1. Clone the repository:
   git clone https://github.com/yourusername/air-quality-prediction.git
   cd air-quality-prediction

2. Install required packages:
   pip install pandas numpy scikit-learn matplotlib seaborn
   
# 💻 Usage
1. Run the main script:
   python aqi_prediction.py

2. For interactive prediction:
The script will prompt for input values:
a) Enter the value of SOI: 25
b) Enter the value of NOI: 40
c) Enter the value of RPI: 60
d) Enter the value of SPM: 80

# Output example:
Predicted Value: 125.6
AIR Quality is predicated as --> Poor

# 📈 Model Performance
Algorithm: Random Forest Regressor
Evaluation Metrics:
R-squared (R2) Score
Root Mean Square Error (RMSE)
AQI Categories:
Good (0-50)
Moderate (51-100)
Poor (101-200)
Unhealthy (201-300)
Very Unhealthy (301-400)
Hazardous (>400)

# 🏗️ Project Structure
air-quality-prediction/
│
├── data.csv                 # Dataset file
├── aqi_prediction.py        # Main Python script
├── README.md                # Project documentation
└── requirements.txt         # Dependencies (optional)

# 🔧 Dependencies
pandas
numpy
scikit-learn
matplotlib
seaborn

# 🤝 Contributing
Fork the project
Create your feature branch (git checkout -b feature/AmazingFeature)
Commit your changes (git commit -m 'Add some AmazingFeature')
Push to the branch (git push origin feature/AmazingFeature)
Open a Pull Request

# 📝 License
This project is licensed under the MIT License - see the LICENSE file for details.

# 👥 Authors
Your Name - Initial work

# 🙏 Acknowledgments
Dataset source and contributors
Scikit-learn documentation
Open-source community
