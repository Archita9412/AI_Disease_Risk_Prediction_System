# AI-Based Early Disease Risk Prediction System

A full-stack application designed to predict disease risk using ensemble machine learning techniques. The system integrates modern web technologies with predictive analytics to provide meaningful health insights based on user inputs.

---

## Project Overview

This application utilizes multiple machine learning models—Logistic Regression, Random Forest, and Support Vector Machine—combined through ensemble learning to improve prediction accuracy. It enables users to input health parameters and receive real-time risk assessments along with recommendations.

---

## Tech Stack

### Frontend

* React.js with TypeScript
* Tailwind CSS
* React Router
* Recharts
* jsPDF

### Backend

* Node.js with Express.js
* MongoDB
* JSON Web Token (JWT) Authentication
* bcrypt for password hashing

### Machine Learning

* Python with Flask API
* scikit-learn
* pandas
* numpy

---

## Project Structure

```
project/
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/
│   │   │   ├── context/
│   │   │   ├── pages/
│   │   │   ├── utils/
│   │   │   ├── App.tsx
│   │   │   └── routes.tsx
│   │   └── styles/
│   └── package.json
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── server.js
└── ml-model/
    ├── app.py
    ├── model.py
    ├── requirements.txt
    └── trained_models/
```

---

## Features

### Frontend

* Responsive user interface
* Dark mode support
* Multi-page navigation
* User authentication (login and signup)
* Protected routes
* Interactive prediction form with validation
* Real-time prediction results
* PDF report generation
* Dashboard with data visualization
* Prediction history tracking

### Core Functionality

* JWT-based authentication
* Ensemble-based disease prediction
* Risk categorization (High, Moderate, Low)
* Personalized recommendations
* Prediction storage and analytics

---

## Getting Started

### Clone Repository

```bash
git clone https://github.com/Archita9412/AI_Disease_Risk_Prediction_System.git
cd AI-Disease_Risk_Prediction-System
```

---

## Backend Setup

```bash
cd backend
npm install
node server.js
```

Ensure MongoDB is running locally or provide a connection string in `.env`.

---

## Machine Learning API Setup

```bash
cd ml-model
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python train_model.py
python app.py
```

---

## Frontend Setup

```bash
cd frontend
npm install
npm start
```

---

## API Endpoints

### Authentication

```
POST /api/auth/signup
POST /api/auth/login
```

### Prediction

```
POST /api/predict
GET /api/history/:userId
```

### ML API

```
POST /predict
GET /health
```

---

## Deployment

### Frontend

Deploy using Vercel.

### Backend

Deploy using Render or similar cloud platforms.

### Machine Learning API

Deploy using Render, Railway, or Docker.

### Database

Use MongoDB Atlas for cloud database hosting.

---

## Security Features

* Password hashing with bcrypt
* JWT-based authentication
* Protected routes
* Input validation
* Environment variable configuration

---

## Future Enhancements

* Email verification
* Password reset functionality
* Additional health parameters
* Advanced analytics and trends
* Multi-language support
* Mobile application

---

## Academic Context

This project demonstrates:

* Full-stack development
* Machine learning integration
* API design and implementation
* Authentication and security practices
* Data visualization techniques
* Scalable system architecture

---

## License

This project is intended for educational purposes.

---

## Disclaimer

This system is for informational use only and does not replace professional medical advice. Users should consult qualified healthcare professionals for medical concerns.

---

## Author

Developed as a full-stack machine learning project integrating predictive analytics with modern web technologies.
