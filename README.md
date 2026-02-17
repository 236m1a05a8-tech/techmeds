# Pulse Guard

MERN stack app for **blood pressure prediction** and **health status** from input parameters. Data is stored in MongoDB (and displayed as an array of assessments).

## Input parameters

- Age, Gender, Weight / BMI, Heart rate (Pulse)
- Previous BP readings (array)
- Physical activity level, Stress level, Sleep duration
- Lifestyle: smoking, diet, alcohol

## Output

- **Predicted BP** (Systolic / Diastolic) in mmHg
- **Health status**: Normal, Elevated, Stage 1 Hypertension, Stage 2 Hypertension

## Structure

```
pulse guard/
├── backend/           # Express + MongoDB
│   ├── config/        # DB connection
│   ├── controllers/   # Assessment create/list
│   ├── models/        # Assessment schema (with arrays)
│   ├── routes/        # /api/assessments
│   ├── utils/         # BP prediction logic
│   └── server.js
├── frontend/          # React (Vite)
│   └── src/
│       ├── api/       # assessmentApi
│       ├── components/ # Form, OutputCard, StoredList
│       └── App.jsx
└── package.json
```

## Setup

1. **MongoDB**  
   Have MongoDB running locally (e.g. `mongodb://127.0.0.1:27017`) or set `MONGO_URI` in `backend/.env`.

2. **Install dependencies** (no elevated permissions):

   ```bash
   cd "c:\Users\Lenovo\OneDrive\Desktop\pulse guard"
   npm run install:all
   ```

3. **Run backend** (port 5000):

   ```bash
   npm run backend
   ```

4. **Run frontend** (port 3000, proxies `/api` to backend):

   ```bash
   npm run frontend
   ```

5. Open **http://localhost:3000**, fill the form, submit. Output and stored assessments (array) appear below.

## API

- `POST /api/assessments` — submit inputs, returns predicted BP + health status and saves to DB.
- `GET /api/assessments` — returns array of all stored assessments.
