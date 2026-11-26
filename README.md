
<div align="center">

# 🧠 PrescientIQ

### AI-Powered Predictive Management System

**Predict the Future. Understand Risks. Make Smarter Decisions.**

[![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://mongodb.com)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)

</div>

---

## 🚀 About PrescientIQ

PrescientIQ is an AI-powered predictive management platform designed to help organizations make smarter decisions using machine learning, predictive analytics, forecasting, risk analysis, and intelligent recommendations.

The platform combines a modern web dashboard, backend APIs, database integration, and a dedicated machine learning service.

Its objective is to transform operational data into actionable intelligence.

## ✨ Core Features

### 📊 Intelligent Dashboard
- Management KPI monitoring.
- Business performance analytics.
- Interactive visualizations.
- Operational insights.
- 3D neural visualization.

### 🤖 AI & Machine Learning
- Demand prediction.
- Risk prediction.
- Resource requirement prediction.
- Anomaly detection.
- Team performance prediction.
- Future forecasting.

### 📈 Predictive Analytics
- Historical trend analysis.
- Performance monitoring.
- Resource utilization analysis.
- Workload analysis.
- Predictive recommendations.

### 🚨 Risk Monitoring
- Risk identification.
- Anomaly detection.
- Performance alerts.
- Risk-based recommendations.

### 👥 Team Management
- Team performance tracking.
- Resource monitoring.
- Team analytics.
- Performance predictions.

### 🔐 Security
- JWT authentication.
- Role-based authorization.
- Protected API endpoints.
- Password hashing.

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, Tailwind CSS |
| Routing | React Router |
| Visualization | Recharts, Three.js |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| ML Service | Python, FastAPI |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Model Storage | Joblib |
| Deployment | Vercel and API hosting |

## 🏗️ System Architecture

```mermaid
flowchart TD
 A[User] --> B[React Frontend]
 B --> C[Node.js Express Backend]
 C --> D[(MongoDB Database)]
 C --> E[Python FastAPI ML Service]
 E --> F[Machine Learning Models]
 F --> G[Predictions and Insights]
 G --> C
 C --> B
 B --> H[Analytics Dashboard]
```

## 📂 Project Structure

```text
prescientIQ/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── routes/
│   ├── controllers/
│   ├── models/
│   └── package.json
│
├── ml-service/
│   ├── models/
│   ├── main.py
│   └── requirements.txt
│
├── vercel.json
├── package-lock.json
└── README.md
```

*Adjust individual file names and folders to match the actual implementation.*

## ⚙️ Installation & Setup

### Prerequisites

- Node.js
- npm
- Python 3.10+
- MongoDB

### 1. Clone Repository

```bash
git clone https://github.com/Malik4896/prescientIQ.git
cd prescientIQ
```

### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

### 3. Backend Setup

Open another terminal:

```bash
cd backend
npm install
npm run dev
```

### 4. ML Service Setup

Open another terminal:

```bash
cd ml-service
pip install -r requirements.txt
uvicorn main:app --reload
```

Configure the environment variables and service URLs according to the actual application configuration.

## 🔮 Future Enhancements

- Advanced forecasting models.
- Improved predictive accuracy.
- Real-time data processing.
- Enhanced AI assistant.
- Advanced risk intelligence.
- Cloud-based ML model deployment.
- Automated decision support.

## 🌐 Deployment

The application uses a separate frontend, backend, and ML service architecture.

Deployment requires:
- Frontend hosting.
- Backend API hosting.
- MongoDB connection.
- ML service hosting.
- Correct environment variable configuration.

## 👨‍💻 Developer

**Abdul Malik B J**

GitHub: [@Malik4896](https://github.com/Malik4896)

Project: [PrescientIQ](https://github.com/Malik4896/prescientIQ)

---

<div align="center">

### ⭐ Building Intelligence Into Every Decision.

**Powered by AI • Machine Learning • Predictive Analytics**

</div>
