# 🎓 Learning Management System - Amirthan Murugan
## Complete Django LMS with Professional 3D Frontend

Admin: **Amirthan Murugan**
Email: **amirthan@lms.com**

### Project Overview
This is a complete, production-ready Learning Management System built with:
- **Backend**: Django REST Framework with PostgreSQL
- **Frontend**: HTML/CSS/JavaScript with Professional 3D Design
- **Database**: PostgreSQL (Production Ready)
- **Authentication**: JWT Token-based

### Features
✅ User Registration & Authentication
✅ Course Management (Create, Edit, Delete)
✅ Assessment System (MCQ, True/False, Short Answer)
✅ Progress Tracking with Real-time Updates
✅ Certificate Generation
✅ Discussion Forum
✅ Admin Dashboard
✅ Professional 3D Design Interface
✅ Fully Responsive Mobile Design
✅ Production-Ready Deployment

### Quick Start

**Backend Setup:**
```bash
cd backend-django
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

**Frontend Setup:**
```bash
cd frontend
# Open index.html with Live Server or
python -m http.server 3000
```

### Admin Credentials
- **Username**: amirthan
- **Email**: amirthan@lms.com
- **Password**: admin123

### Database
- **Engine**: PostgreSQL
- **Database**: lms_amirthan_db
- **User**: lms_user
- **Password**: lms_password_secure_2024

### API Endpoints
- Register: `POST /api/users/register/`
- Login: `POST /api/users/token/`
- Courses: `GET/POST /api/courses/`
- Assessments: `GET/POST /api/assessments/`
- Learning: `GET/POST /api/learning/`
- Progress: `GET/POST /api/progress/`
- Discussions: `GET/POST /api/discussions/`

### Access URLs
- Frontend: http://localhost:3000
- Backend API: http://localhost:8000/api
- Admin Panel: http://localhost:8000/admin
- API Docs: http://localhost:8000/api/docs/

### Project Structure
```
LMS-AMIRTHAN-MURUGAN/
├── backend-django/
│   ├── lms/
│   ├── apps/
│   │   ├── users/
│   │   ├── courses/
│   │   ├── assessments/
│   │   ├── learning/
│   │   ├── progress/
│   │   └── discussions/
│   ├── manage.py
│   └── requirements.txt
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   ├── courses.html
│   ├── profile.html
│   ├── css/
│   │   ├── style.css
│   │   ├── 3d-design.css
│   │   ├── animations.css
│   │   ├── dashboard.css
│   │   └── responsive.css
│   ├── js/
│   │   ├── app.js
│   │   ├── auth.js
│   │   ├── api.js
│   │   └── utils.js
│   └── lib/
│
└── docs/
    ├── SETUP_GUIDE.md
    ├── API_DOCUMENTATION.md
    └── DATABASE_SCHEMA.md

```

### Support
For issues or questions, contact: amirthan@lms.com

### License
MIT License © 2024 Amirthan Murugan

---

**Download all files from the branches available in this repository!**
