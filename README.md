# AquaGuard AI

### Water Potability Prediction Using Machine Learning

AquaGuard AI is a **Machine Learning-based web application** that predicts whether a given water sample is **potable (safe for drinking) or not potable** based on various water quality parameters.

The project combines a trained Machine Learning model with a **Flask web application** to provide an easy-to-use interface for water quality prediction.

---

## Project By

**Prajwal C**

---

## Project Objective

The main objective of AquaGuard AI is to use Machine Learning to assist in identifying whether water is suitable for drinking based on its chemical and physical properties.

The system analyzes important water quality parameters and provides a prediction along with the model's confidence.

---

## Features

* Water potability prediction
* Machine Learning-based classification
* Multiple water quality parameters
* Prediction confidence score
* User-friendly web interface
* Real-time prediction using Flask
* Simple and responsive interface

---

## Input Parameters

The application uses the following parameters:

| Parameter       | Description                                  |
| --------------- | -------------------------------------------- |
| pH              | Acidity or alkalinity of water               |
| Hardness        | Concentration of calcium and magnesium salts |
| Solids          | Total dissolved solids                       |
| Chloramines     | Amount of chloramines present                |
| Sulfate         | Sulfate concentration                        |
| Conductivity    | Electrical conductivity of water             |
| Organic Carbon  | Organic carbon concentration                 |
| Trihalomethanes | Concentration of trihalomethanes             |
| Turbidity       | Cloudiness of water                          |

---

## Machine Learning

The Machine Learning model is trained using a **water potability dataset**.

### Workflow

```text
Water Quality Dataset
        ↓
Data Preprocessing
        ↓
Feature Selection
        ↓
Feature Scaling
        ↓
Model Training
        ↓
Model Evaluation
        ↓
Saved Model
        ↓
Flask Web Application
        ↓
Water Potability Prediction
```

The trained model and scaler are saved using **Joblib** and loaded by the Flask application during prediction.

---

## Technologies Used

### Programming Language

* Python

### Machine Learning

* Scikit-learn
* Pandas
* NumPy
* Joblib

### Web Development

* Flask
* HTML
* CSS

### Development Tools

* Visual Studio Code / Antigravity
* Git
* GitHub

---

## Project Structure

```text
AquaGuard-AI/
│
├── app.py
├── train_model.py
├── water_potability.csv
├── model.pkl
├── scaler.pkl
│
├── templates/
│   ├── index.html
│   └── result.html
│
├── static/
│   └── style.css
│
└── README.md
```

---

##  Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/AquaGuard-AI.git
```

### 2. Navigate to the Project

```bash
cd AquaGuard-AI
```

### 3. Create a Virtual Environment

```bash
python3 -m venv venv
```

### 4. Activate the Virtual Environment

#### macOS / Linux

```bash
source venv/bin/activate
```

#### Windows

```bash
venv\Scripts\activate
```

### 5. Install Required Libraries

```bash
pip install flask pandas numpy scikit-learn joblib
```

---

## Running the Application

Start the Flask application:

```bash
python3 app.py
```

The application will run locally at:

```text
http://127.0.0.1:5000
```

Open this URL in your web browser to access AquaGuard AI.

---

##  How It Works

1. The user enters the required water quality parameters.
2. The Flask application receives the input.
3. The input values are processed using the saved scaler.
4. The trained Machine Learning model analyzes the data.
5. The model predicts whether the water is potable.
6. The prediction and confidence score are displayed to the user.

---

## Important Note

AquaGuard AI is an **educational Machine Learning project** and should not be considered a replacement for certified laboratory water-quality testing.

The prediction depends on the quality and range of the input data and the dataset used to train the model.

---

##  Future Enhancements

* Integration with IoT-based water quality sensors
* Real-time water quality monitoring
* Cloud deployment
* Mobile application
* Interactive analytics dashboard
* Support for additional water quality parameters
* Improved model accuracy using larger datasets
* Historical prediction and monitoring

---

## Learning Outcomes

Through this project, the following concepts were explored:

* Data preprocessing
* Exploratory data analysis
* Feature scaling
* Machine Learning classification
* Model evaluation
* Model serialization using Joblib
* Flask application development
* HTML/CSS-based user interfaces
* Connecting Machine Learning models with web applications
* Git and GitHub version control

---

## Author

### Prajwal C

**AquaGuard AI — Water Potability Prediction Using Machine Learning**

---

## Acknowledgement

This project was developed as part of an academic Machine Learning project to explore the practical application of Machine Learning in water quality prediction.
