
Travel Planner Full Project
==========================

Backend (FastAPI + MongoDB)
- Configure backend/.env from backend/.env.example (set MONGO_URI and JWT_SECRET)
- Install dependencies: python -m pip install -r backend/requirements.txt
- Run: python backend/app.py
- API base: http://localhost:8000/api

Frontend (React)
- cd frontend
- npm install
- npm start
- Frontend expects backend at http://localhost:8000

Notes:
- The backend uses GridFS to store uploaded images in MongoDB.
- To create an admin user, register normally and then set role to 'admin' in MongoDB or via an admin tool.
- The budget predictor will use models/budget_model.joblib if present; otherwise it falls back to rule-based computation.
