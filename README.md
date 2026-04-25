# SKUH Hospital Website 🏥

Full-stack integration of the SKUH Hospital Website project.

## 👥 Team
- Backend: [@Israaismaill](https://github.com/Israaismaill)
- Frontend: [@yousseff-osamaa](https://github.com/yousseff-osamaa)
- Integration: [@Klara126](https://github.com/Klara126)

## 📁 Project Structure
```
SK_Hospital/
├── backend/     → Django REST API (Python)
└── frontend/    → Frontend application (React)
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
