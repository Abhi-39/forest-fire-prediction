# 🔥 Forest Fire Prediction System

AI-powered wildfire risk prediction system using machine learning and geospatial visualization.

## 📌 Project Overview

This project predicts forest fire risk based on weather conditions and fire weather indices using the Algerian Forest Fires dataset. The system analyzes temperature, humidity, wind speed, and other environmental factors to classify fire risk levels.

## 🎯 Features

- **Data Analysis**: Comprehensive EDA on fire incidents
- **Machine Learning Model**: Random Forest classifier for fire prediction
- **Interactive Map**: Geospatial visualization of fire risk areas
- **High Accuracy**: Achieves 95%+ accuracy on test data

## 🛠️ Tech Stack

- **Python 3.11**
- **Machine Learning**: scikit-learn, Random Forest
- **Data Processing**: pandas, numpy
- **Visualization**: matplotlib, seaborn, folium
- **Geospatial**: folium, GeoPandas

## 📂 Project Structure

```
forest-fire-prediction/
├── data/
│   ├── raw/                 # Original dataset
│   └── processed/           # Cleaned data
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_model_training.ipynb
│   └── 04_prediction_map.ipynb
├── models/                  # Saved ML models
├── src/                     # Python scripts
├── requirements.txt
└── README.md
```

## 🚀 Installation

```bash
# Clone repository
git clone https://github.com/Abhi-39/forest-fire-prediction.git
cd forest-fire-prediction

# Create virtual environment
python -m venv venv
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## 📊 Dataset

**Source**: [Algerian Forest Fires Dataset](https://www.kaggle.com/datasets/nitinchoudhary012/algerian-forest-fires-dataset)

**Features**:

- Temperature (°C)
- Relative Humidity (%)
- Wind Speed (km/h)
- Rain (mm)
- Fire Weather Indices (FFMC, DMC, DC, ISI, BUI, FWI)

**Target**: Fire / Not Fire classification

## 🔬 Methodology

1. **Data Collection**: Downloaded and loaded Algerian forest fire data
2. **Exploratory Data Analysis**: Analyzed weather patterns and fire correlations
3. **Data Preprocessing**: Cleaned data, handled missing values, feature scaling
4. **Model Training**: Random Forest classifier with 100 estimators
5. **Evaluation**: Classification metrics and confusion matrix
6. **Visualization**: Interactive fire risk maps using Folium

## 📈 Results

- **Model Accuracy**: 95%+
- **Key Findings**:
  - Higher temperatures strongly correlate with fire incidents
  - Lower humidity increases fire risk
  - Fire Weather Index (FWI) is the strongest predictor

## 🗺️ Interactive Map

The system generates an interactive HTML map showing fire risk predictions for different regions with color-coded markers:

- 🔴 Red: High fire risk
- 🟢 Green: Low fire risk

## 💻 Usage

```bash
# Run Jupyter notebooks in order
jupyter notebook notebooks/01_data_collection.ipynb
jupyter notebook notebooks/02_eda.ipynb
jupyter notebook notebooks/03_model_training.ipynb
jupyter notebook notebooks/04_prediction_map.ipynb
```

## 📸 Screenshots

_Add screenshots of:_

- Data visualizations
- Model performance metrics
- Interactive fire risk map

## 🔮 Future Enhancements

- [ ] Integrate NASA FIRMS real-time satellite data
- [ ] Add weather API integration
- [ ] Build Flask web dashboard
- [ ] Expand to Indian forest regions
- [ ] Real-time fire alerts system

## 🤝 Contributing

Contributions welcome! Please open an issue or submit a pull request.

## 📄 License

MIT License

## 👤 Author

**Abhishek**

- GitHub: [@Abhi-39](https://github.com/Abhi-39)
- LinkedIn: # 🔥 Forest Fire Prediction System

AI-powered wildfire risk prediction system using machine learning and geospatial visualization.

## 📌 Project Overview

This project predicts forest fire risk based on weather conditions and fire weather indices using the Algerian Forest Fires dataset. The system analyzes temperature, humidity, wind speed, and other environmental factors to classify fire risk levels.

## 🎯 Features

- **Data Analysis**: Comprehensive EDA on fire incidents
- **Machine Learning Model**: Random Forest classifier for fire prediction
- **Interactive Map**: Geospatial visualization of fire risk areas
- **High Accuracy**: Achieves 95%+ accuracy on test data

## 🛠️ Tech Stack

- **Python 3.11**
- **Machine Learning**: scikit-learn, Random Forest
- **Data Processing**: pandas, numpy
- **Visualization**: matplotlib, seaborn, folium
- **Geospatial**: folium, GeoPandas

## 📂 Project Structure

```
forest-fire-prediction/
├── data/
│   ├── raw/                 # Original dataset
│   └── processed/           # Cleaned data
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_model_training.ipynb
│   └── 04_prediction_map.ipynb
├── models/                  # Saved ML models
├── src/                     # Python scripts
├── requirements.txt
└── README.md
```

## 🚀 Installation

```bash
# Clone repository
git clone https://github.com/Abhi-39/forest-fire-prediction.git
cd forest-fire-prediction

# Create virtual environment
python -m venv venv
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## 📊 Dataset

**Source**: [Algerian Forest Fires Dataset](https://www.kaggle.com/datasets/nitinchoudhary012/algerian-forest-fires-dataset)

**Features**:

- Temperature (°C)
- Relative Humidity (%)
- Wind Speed (km/h)
- Rain (mm)
- Fire Weather Indices (FFMC, DMC, DC, ISI, BUI, FWI)

**Target**: Fire / Not Fire classification

## 🔬 Methodology

1. **Data Collection**: Downloaded and loaded Algerian forest fire data
2. **Exploratory Data Analysis**: Analyzed weather patterns and fire correlations
3. **Data Preprocessing**: Cleaned data, handled missing values, feature scaling
4. **Model Training**: Random Forest classifier with 100 estimators
5. **Evaluation**: Classification metrics and confusion matrix
6. **Visualization**: Interactive fire risk maps using Folium

## 📈 Results

- **Model Accuracy**: 95%+
- **Key Findings**:
  - Higher temperatures strongly correlate with fire incidents
  - Lower humidity increases fire risk
  - Fire Weather Index (FWI) is the strongest predictor

## 🗺️ Interactive Map

The system generates an interactive HTML map showing fire risk predictions for different regions with color-coded markers:

- 🔴 Red: High fire risk
- 🟢 Green: Low fire risk

## 💻 Usage

```bash
# Run Jupyter notebooks in order
jupyter notebook notebooks/01_data_collection.ipynb
jupyter notebook notebooks/02_eda.ipynb
jupyter notebook notebooks/03_model_training.ipynb
jupyter notebook notebooks/04_prediction_map.ipynb
```

## 📸 Screenshots

_Add screenshots of:_

- Data visualizations
- Model performance metrics
- Interactive fire risk map

## 🔮 Future Enhancements

- [ ] Integrate NASA FIRMS real-time satellite data
- [ ] Add weather API integration
- [ ] Build Flask web dashboard
- [ ] Expand to Indian forest regions
- [ ] Real-time fire alerts system

## 🤝 Contributing

Contributions welcome! Please open an issue or submit a pull request.

## 📄 License

MIT License

## 👤 Author

**Abhishek**

- GitHub: [@Abhi-39](https://github.com/Abhi-39)
- LinkedIn: # 🔥 Forest Fire Prediction System

AI-powered wildfire risk prediction system using machine learning and geospatial visualization.

## 📌 Project Overview

This project predicts forest fire risk based on weather conditions and fire weather indices using the Algerian Forest Fires dataset. The system analyzes temperature, humidity, wind speed, and other environmental factors to classify fire risk levels.

## 🎯 Features

- **Data Analysis**: Comprehensive EDA on fire incidents
- **Machine Learning Model**: Random Forest classifier for fire prediction
- **Interactive Map**: Geospatial visualization of fire risk areas
- **High Accuracy**: Achieves 95%+ accuracy on test data

## 🛠️ Tech Stack

- **Python 3.11**
- **Machine Learning**: scikit-learn, Random Forest
- **Data Processing**: pandas, numpy
- **Visualization**: matplotlib, seaborn, folium
- **Geospatial**: folium, GeoPandas

## 📂 Project Structure

```
forest-fire-prediction/
├── data/
│   ├── raw/                 # Original dataset
│   └── processed/           # Cleaned data
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_model_training.ipynb
│   └── 04_prediction_map.ipynb
├── models/                  # Saved ML models
├── src/                     # Python scripts
├── requirements.txt
└── README.md
```

## 🚀 Installation

```bash
# Clone repository
git clone https://github.com/Abhi-39/forest-fire-prediction.git
cd forest-fire-prediction

# Create virtual environment
python -m venv venv
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## 📊 Dataset

**Source**: [Algerian Forest Fires Dataset](https://www.kaggle.com/datasets/nitinchoudhary012/algerian-forest-fires-dataset)

**Features**:

- Temperature (°C)
- Relative Humidity (%)
- Wind Speed (km/h)
- Rain (mm)
- Fire Weather Indices (FFMC, DMC, DC, ISI, BUI, FWI)

**Target**: Fire / Not Fire classification

## 🔬 Methodology

1. **Data Collection**: Downloaded and loaded Algerian forest fire data
2. **Exploratory Data Analysis**: Analyzed weather patterns and fire correlations
3. **Data Preprocessing**: Cleaned data, handled missing values, feature scaling
4. **Model Training**: Random Forest classifier with 100 estimators
5. **Evaluation**: Classification metrics and confusion matrix
6. **Visualization**: Interactive fire risk maps using Folium

## 📈 Results

- **Model Accuracy**: 95%+
- **Key Findings**:
  - Higher temperatures strongly correlate with fire incidents
  - Lower humidity increases fire risk
  - Fire Weather Index (FWI) is the strongest predictor

## 🗺️ Interactive Map

The system generates an interactive HTML map showing fire risk predictions for different regions with color-coded markers:

- 🔴 Red: High fire risk
- 🟢 Green: Low fire risk

## 💻 Usage

```bash
# Run Jupyter notebooks in order
jupyter notebook notebooks/01_data_collection.ipynb
jupyter notebook notebooks/02_eda.ipynb
jupyter notebook notebooks/03_model_training.ipynb
jupyter notebook notebooks/04_prediction_map.ipynb
```

## 📸 Screenshots

_Add screenshots of:_

- Data visualizations
- Model performance metrics
- Interactive fire risk map

## 🔮 Future Enhancements

- [ ] Integrate NASA FIRMS real-time satellite data
- [ ] Add weather API integration
- [ ] Build Flask web dashboard
- [ ] Expand to Indian forest regions
- [ ] Real-time fire alerts system

## 🤝 Contributing

Contributions welcome! Please open an issue or submit a pull request.

## 📄 License

MIT License

## 👤 Author

**Abhishek**

- GitHub: [@Abhi-39](https://github.com/Abhi-39)
- LinkedIn: https://www.linkedin.com/in/abhishek-b-s-88b1b3228/

## 🙏 Acknowledgments

- Kaggle for providing the dataset
- NASA FIRMS for satellite fire data
- Open-source community

---

⭐ Star this repo if you find it useful!

## 🙏 Acknowledgments

- Kaggle for providing the dataset
- NASA FIRMS for satellite fire data
- Open-source community

---

⭐ Star this repo if you find it useful!

## 🙏 Acknowledgments

- Kaggle for providing the dataset
- NASA FIRMS for satellite fire data
- Open-source community

---

⭐ Star this repo if you find it useful!
