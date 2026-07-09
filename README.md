# 🔥 FIRE WEATHER INDEX (FWI) PREDICTOR

The **Fire Weather Index (FWI) Predictor** is a Machine Learning + Flask-based web application that predicts the Fire Weather Index (FWI), a crucial metric used to assess wildfire risk based on environmental conditions.

This project combines data science and web development to deliver real-time FWI predictions through an interactive and user-friendly web interface.

---

# 📌 OVERVIEW

The **Fire Weather Index (FWI)** measures fire danger using meteorological factors such as temperature, humidity, wind speed, rainfall, and fuel moisture indices.

This project uses a **Ridge Regression model** to predict FWI values, helping estimate fire risks under varying weather conditions.

---
## Features

- Predicts Fire Weather Index (FWI) using weather parameters.
- Performs data preprocessing and feature scaling before prediction.
- Uses a Ridge Regression model optimized through hyperparameter tuning.
- Provides real-time predictions through a Flask-based web application.

# 🤖 MACHINE LEARNING DETAILS

### **Algorithm Used**
- Ridge Regression (L2 Regularization)

### **Selected Input Features**
- Temperature  
- Relative Humidity (RH)  
- Wind Speed (Ws)  
- Rain  
- FFMC  
- DMC  
- DC  
- ISI  
- BUI  

### **Model Files**
- `ridge.pkl` — Trained Ridge Regression Model  
- `scaler.pkl` — StandardScaler used for preprocessing  

### **Model Performance Metrics**

| Metric | Value |
|--------|--------|
| Training R² Score | 0.97 |
| Testing R² Score | 0.96 |
| Testing MAE | 0.66 |
| Testing RMSE | 0.96 |
---

# 🖥️ TECH STACK

| Component | Technology |
|----------|------------|
| Programming Language | Python |
| Backend Framework | Flask |
| Frontend | HTML (Internal CSS) |
| ML Libraries | scikit-learn, pandas|
| Data Handling | pandas, openpyxl |
| Visualization | matplotlib |

---

# 📁 PROJECT STRUCTURE

```
FWI Project/
│
├── app.py                     # Main Flask backend
├── ridge.pkl                  # Trained ML model
├── scaler.pkl                 # StandardScaler for preprocessing
│
├── templates/
│   ├── index.html             # User input page
│   └── home.html              # Output page
│
├── fwi_prediction.ipynb             # Machine learning notebook
├── FWI Dataset.xlsx           # Original dataset
├── cleaned_fwi_dataset.csv    # Cleaned dataset
├── requirements.txt           # Dependencies
└── README.md                  # Documentation
```

---

# 🛠️ SETUP & USAGE INSTRUCTIONS

## 1️⃣ Download the Project Files

### Manual Method
Place these into a folder named **FWI Project**:
- `app.py`
- `ridge.pkl`
- `scaler.pkl`
- `templates/`
- Notebook + datasets

Open the folder in VS Code.

## Clone the Repository

```bash
git clone https://github.com/KunapaneniRupaSri/Fire-Weather-Index-Predictor.git
cd Fire-Weather-Index-Predictor
```

---

## 2️⃣ Create a Virtual Environment (Optional)

### Create:
```
python -m venv venv
```

### Activate:
#### Windows:
```
venv\Scripts\activate
```

#### Mac/Linux:
```
source venv/bin/activate
```

---

## 3️⃣ Install Required Libraries
```
pip install -r requirements.txt
```

---

## 4️⃣ Run the Flask Application
```
python app.py
```

You will see:
```
Running on http://127.0.0.1:5000/
```

---

## 5️⃣ Open the Application
Open your browser:

```
http://127.0.0.1:5000/
```

Enter parameters → click **Predict** → see FWI result.

---

## 6️⃣ Stop the Application
Press:
```
CTRL + C
```

