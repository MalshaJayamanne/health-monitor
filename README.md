# 🩺 MediCare Assist — AI Health Risk Monitor

A full-stack machine learning application that predicts health risks for **Diabetes**, **Stroke**, and **Heart Disease** using trained ML models, served via a FastAPI backend and a modern Next.js frontend.

---

## 📁 Project Structure

```
health-monitor/
├── backend/             # FastAPI REST API
│   ├── main.py          # API entrypoint with all prediction endpoints
│   ├── explore_models.py
│   ├── test_api.py
│   └── verify_models.py
├── frontend/            # Next.js 16 + TypeScript UI
│   ├── src/
│   │   ├── app/
│   │   │   ├── page.tsx          # Dashboard / Home
│   │   │   ├── predict/
│   │   │   │   ├── diabetes/     # Diabetes prediction form
│   │   │   │   ├── stroke/       # Stroke prediction form
│   │   │   │   └── heart/        # Heart disease prediction form
│   │   │   ├── bmi/              # BMI calculator
│   │   │   └── analytics/        # Analytics dashboard
│   │   └── components/
│   │       ├── layout/           # Navbar, Sidebar, etc.
│   │       └── predict/          # Prediction form components
├── models/              # Trained ML model files (.pkl)
├── notebooks/           # Jupyter notebooks (training & EDA)
│   ├── diabetes.ipynb
│   ├── heart.ipynb
│   └── stroke.ipynb
├── processed-data/      # Cleaned & feature-engineered datasets
└── raw-data/            # Original source datasets
```

---

## 🤖 ML Models

| Disease   | Algorithm         | Preprocessing                          |
|-----------|-------------------|----------------------------------------|
| Diabetes  | XGBoost           | Raw features + BMI/Age feature engineering |
| Stroke    | XGBoost           | ColumnTransformer (imputer + OHE + scaler) |
| Heart     | Random Forest     | Preprocessor → StandardScaler → Model |

---

## Getting Started

### Prerequisites

- Python 3.10+
- Node.js 18+
- pip & npm

### 1. Backend Setup

```bash
# From the project root
cd backend

# Create and activate virtual environment
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

# Install dependencies
pip install fastapi uvicorn joblib pandas numpy scikit-learn xgboost

# Start the API server
uvicorn main:app --reload
```

### 2. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Start the development server
npm run dev
```

---

## Running the App

| Service       | URL                          |
|---------------|------------------------------|
| Frontend      | http://localhost:3000         |
| Backend API   | http://127.0.0.1:8000        |
| API Docs (Swagger) | http://127.0.0.1:8000/docs |

> **Note:** Both the backend and frontend must be running simultaneously for the app to function.

---

## API Endpoints

| Method | Endpoint              | Description                      |
|--------|-----------------------|----------------------------------|
| GET    | `/`                   | API health check                 |
| POST   | `/predict/diabetes`   | Predict diabetes risk            |
| POST   | `/predict/stroke`     | Predict stroke risk              |
| POST   | `/predict/heart`      | Predict heart disease risk       |

All prediction endpoints return:
```json
{
  "prediction": 0,
  "probability": 0.23,
  "risk_level": "Low",
  "confidence": 0.77,
  "recommendations": ["..."]
}
```

---

## Tech Stack

**Backend**
- [FastAPI](https://fastapi.tiangolo.com/) — REST API framework
- [scikit-learn](https://scikit-learn.org/) — ML preprocessing pipelines
- [XGBoost](https://xgboost.readthedocs.io/) — Gradient boosting models
- [Pandas / NumPy](https://pandas.pydata.org/) — Data handling
- [Joblib](https://joblib.readthedocs.io/) — Model serialization

**Frontend**
- [Next.js 16](https://nextjs.org/) — React framework with App Router
- [TypeScript](https://www.typescriptlang.org/) — Type safety
- [Tailwind CSS v4](https://tailwindcss.com/) — Utility-first styling
- [Framer Motion](https://www.framer.com/motion/) — Animations
- [Recharts](https://recharts.org/) — Data visualization
- [React Hook Form + Zod](https://react-hook-form.com/) — Form validation
- [Axios](https://axios-http.com/) — HTTP client

---
User Interface
![alt text](1.png) 

![alt text](2.png) 

![alt text](3.png) 

![alt text](4.png) 

![alt text](5.png) 

![alt text](6.png) 

![alt text](7.png) 

![alt text](8.png) 

![alt text](9.png) 

![alt text](10.png) 

![alt text](11.png) 

![alt text](12.png)


This project is for educational and research purposes only. Not intended for medical diagnosis.
