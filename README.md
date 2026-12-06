# Attend-Guidan
Web-based attendance management system with separate Faculty, Student, and Admin login using Flask, HTML, CSS, Bootstrap, and MySQL.
Add the student ,admin page . 
the backend is used python flask,python fastAPI
the database sql.

Project Structure :-
```
Attend-Guidan/
│
├── app.py
├── config.py
├── requirements.txt
├── README.md
│
├── database/
│   ├── attend_guidan.sql
│   └── db_connection.py
│
├── backend/
│   ├── __init__.py
│   │
│   ├── auth.py
│   ├── admin.py
│   ├── faculty.py
│   ├── student.py
│   ├── attendance.py
│   └── reports.py
│
├── admin/
│   ├── dashboard.html
│   ├── add_faculty.html
│   ├── remove_faculty.html
│   ├── add_student.html
│   ├── remove_student.html
│   ├── create_class.html
│   ├── create_batches.html
│   ├── create_timetable.html
│   │
│   └── css/
│       └── admin_style.css
│
├── faculty/
│   ├── dashboard.html
│   ├── mark_attendance.html
│   ├── report.html
│   │
│   └── css/
│       └── faculty_style.css
│
├── student/
│   ├── dashboard.html
│   ├── attendance_percentage.html
│   │
│   └── css/
│       └── student_style.css
│
├── templates/
│   ├── login.html
│   ├── base.html
│   └── error.html
│
├── static/
│   ├── css/
│   │   └── login_style.css
│   │
│   ├── js/
│   │   ├── admin.js
│   │   ├── faculty.js
│   │   └── student.js
│   │
│   └── images/
│       └── logo.png
│
└── utils/
    ├── decorators.py
    └── helpers.py
```