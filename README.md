# 🏠 House Price Prediction API

A Machine Learning-powered REST API built with **FastAPI** that predicts California house prices using a **Random Forest Regressor** model trained on the California Housing dataset.

---

## 📌 Project Overview

This project trains a machine learning model on the California Housing dataset and exposes it as a production-ready REST API. Given house features like median income, house age, number of rooms, etc., the API returns a predicted price with a confidence range.

**Example Output:**
```json
{
  "predict_price": "$440688",
  "predicted_price_short": "$4.41 hundred thousands",
  "fidemce range": "$401,688 to $479,688"
}
```

---

## 🗂️ Project Structure

```
House Price API/
│
├── train.py                  # ML model training script
├── main.py                   # FastAPI application
├── explore.py                # Data exploration script
├── house_model.joblib        # Saved trained model
├── house_features.joblib     # Saved feature names
├── venv/                     # Python virtual environment
└── README.md
```

---

## 🧠 Model Details

| Property         | Value                    |
|-----------------|--------------------------|
| Algorithm        | Random Forest Regressor  |
| Dataset          | California Housing       |
| Train/Test Split | 80% / 20%               |
| Estimators       | 100                      |
| Random State     | 42                       |
| Avg. Error       | ~$39,000                 |

**Features Used:**

| Feature      | Description                        |
|-------------|-------------------------------------|
| `MedInc`     | Median income in block group        |
| `HouseAge`   | Median house age in block group     |
| `AveRooms`   | Average number of rooms             |
| `AveBedrms`  | Average number of bedrooms          |
| `Population` | Block group population              |
| `AveOccup`   | Average number of household members |
| `Latitude`   | Block group latitude                |
| `Longitude`  | Block group longitude               |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- pip

### 1. Clone the repository

```bash
git clone https://github.com/Ayush1824/House-Prediction-Model.git
cd House-Prediction-Model
```

### 2. Create and activate virtual environment

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Train the model

```bash
python train.py
```

This will generate `house_model.joblib` and `house_features.joblib` in the project root.

### 5. Run the API

```bash
uvicorn main:app --reload
```

API will be live at: `http://127.0.0.1:8000`

---

## 📡 API Endpoints

### `GET /`
Returns basic API info.

**Response:**
```json
{
  "message": "California house prediction api",
  "status": "active",
  "endpoint": "send POST request to /predict"
}
```

---

### `GET /health`
Returns model health and status.

**Response:**
```json
{
  "status": "running",
  "model": "RandomForestRegressor",
  "features": ["MedInc", "HouseAge", ...],
  "avg_error": "$39,000"
}
```

---

### `POST /predict`
Predicts house price based on input features.

**Request Body:**
```json
{
  "MedInc": 100,
  "HouseAge": 20,
  "AveRooms": 4,
  "AveOccup": 5,
  "AveBedrms": 5,
  "Population": 900,
  "Latitude": 32,
  "Longitude": -125
}
```

**Response:**
```json
{
  "predict_price": "$440688",
  "predicted_price_short": "$4.41 hundred thousands",
  "fidemce range": "$401,688 to $479,688"
}
```

---

## 📖 Interactive API Docs

FastAPI provides built-in interactive documentation:

- **Swagger UI:** [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
- **ReDoc:** [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)

---

## 📦 Requirements

Create a `requirements.txt` with:

```
fastapi
uvicorn
scikit-learn
pandas
joblib
```

Or generate it automatically:
```bash
pip freeze > requirements.txt
```

---

## 🛠️ Tech Stack

- **Python** — Core language
- **scikit-learn** — Machine learning
- **FastAPI** — Web framework
- **Uvicorn** — ASGI server
- **Pandas** — Data handling
- **Joblib** — Model serialization

---

## 📊 Training Output

When you run `train.py`, you'll see:

```
Total records: 20640
Average error: $39,000
```

---

## 📝 .gitignore (Recommended)

Add a `.gitignore` to avoid committing unnecessary files:

```
venv/
__pycache__/
*.pyc
.env
```

> **Note:** The `.joblib` model files (`house_model.joblib`, `house_features.joblib`) **should be committed** to the repo so the API works without retraining.

---

## 👤 Author

**Ayush**
- GitHub: [@Ayush1824](https://github.com/Ayush1824)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
