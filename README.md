# SKUH Hospital Website 🏥

Full-stack integration of the SKUH Hospital Website project.

## 👥 Team
israa , fajr , joyce , basmala , renad , nadine, menna , klara , youssef , abdelrahman , mohamed 

## 📁 Project Structure
```
SK_Hospital/
├── backend/     → Django REST API (Python)
└── frontend/    → Frontend application (Angular)
```

## ⚙️ Getting Started

### Backend
```bash
cd backend
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```
Backend runs on: http://localhost:8000

### Frontend
```bash
cd frontend
npm install
npm run dev
```
Frontend runs on: http://localhost:3000

## 🐳 Run with Docker
```bash
docker-compose up --build
```
