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

<img width="1920" height="1080" alt="Screenshot (268)" src="https://github.com/user-attachments/assets/ee997e54-8bab-4cda-b610-503878f2f3d3" />
<img width="1920" height="1080" alt="Screenshot (269)" src="https://github.com/user-attachments/assets/37725fb7-4341-407b-a371-36c616704284" />
<img width="1920" height="1080" alt="Screenshot (270)" src="https://github.com/user-attachments/assets/803a3507-2907-4dc6-9625-2bb0127305c9" />
<img width="1920" height="1080" alt="Screenshot (271)" src="https://github.com/user-attachments/assets/edb03093-f23b-4c96-ae3e-d628a8b1829d" />
<img width="1920" height="1080" alt="Screenshot (272)" src="https://github.com/user-attachments/assets/c58140c8-c73a-4c8a-8a47-e9588fa7ed3d" />
<img width="1920" height="1080" alt="Screenshot (273)" src="https://github.com/user-attachments/assets/88f7b782-c9e0-44e4-97db-80ba76b70057" />
<img width="1920" height="1080" alt="Screenshot (274)" src="https://github.com/user-attachments/assets/f8a3f74b-579a-4e4d-b6ff-03ec1263b54f" />
<img width="1920" height="1080" alt="Screenshot (275)" src="https://github.com/user-attachments/assets/000f1f1a-87ea-45a5-a7df-a4559edf255b" />
<img width="1920" height="1080" alt="Screenshot (276)" src="https://github.com/user-attachments/assets/42879339-0c0a-41d8-b2b9-c7248f7f5049" />
<img width="1920" height="1080" alt="Screenshot (277)" src="https://github.com/user-attachments/assets/433f4e5d-bfdb-4df4-99db-0ab97e2f207e" />
<img width="1920" height="1080" alt="Screenshot (278)" src="https://github.com/user-attachments/assets/abbe9330-4efe-4932-9542-f069451e3992" />
<img width="1920" height="1080" alt="Screenshot (279)" src="https://github.com/user-attachments/assets/139bc0c3-5581-498b-888d-455ed6f336c6" />
<img width="1920" height="1080" alt="Screenshot (280)" src="https://github.com/user-attachments/assets/99ba4574-608d-4a30-acee-39561cb9c8eb" />
<img width="1920" height="1080" alt="Screenshot (281)" src="https://github.com/user-attachments/assets/1e5c5d70-f350-4f42-a393-0e1b3f2b7f6b" />
<img width="1920" height="1080" alt="Screenshot (267)" src="https://github.com/user-attachments/assets/d35a9054-e90c-48c3-b721-ee4fabcdcd31" />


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

