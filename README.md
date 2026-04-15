# E-Learning Platform

A Flask-based e-learning platform built with modular blueprints, user authentication, course management, quizzes, discussion forums, and certificate generation.

## Project Overview

This project is a web application for online learning that supports:
- User registration and login
- Role-based access for students, instructors, and admins
- Course creation, enrollment, and content delivery
- Video and document uploads for course content
- Quiz creation, attempts, grading, and certificate generation
- Discussion forums per course
- Admin user and course management

## Key Features

- Flask application using blueprints for modular architecture
- SQLite database with SQLAlchemy ORM
- User authentication via Flask-Login
- Data migrations with Flask-Migrate / Alembic
- CSRF protection using Flask-WTF
- File uploads for course assets stored in `static/uploads`
- Automatic seed data creation on first startup

## Project Structure

```
app.py
certificate.py
config.py
forms.py
models.py
recommendations.py
utils.py
blueprints/
    admin.py
    auth.py
    courses.py
    dashboard.py
    discussion.py
    init.py
    instructor.py
    quiz.py
static/
    css/
        style.css
    js/
        main.js
    uploads/
templates/
    admin_courses.html
    admin_users.html
    base.html
    certificate.html
    course_create.html
    course_detail.html
    courses.html
    dashboard.html
    discussion_create.html
    discussion.html
    discussions.html
    edit_course.html
    index.html
    instructor_dashboard.html
    login.html
    profile.html
    quiz_create.html
    quiz_result.html
    quiz.html
    register.html
    take_quiz.html
    upload_quiz.html
instance/
migrations/
    alembic.ini
    env.py
    README
    versions/
data/
    courses.csv
```

## File Purpose

- `app.py` - Main application factory and route registration
- `config.py` - Application configuration and environment settings
- `models.py` - Database models and relationships
- `certificate.py` - Certificate generation logic
- `forms.py` - Flask-WTF form definitions
- `recommendations.py` - Recommendation logic for courses (if used)
- `utils.py` - Helper utilities
- `blueprints/` - Modular route handlers by feature
- `static/` - Static assets and upload storage
- `templates/` - Jinja2 HTML templates
- `instance/` - SQLite database file location
- `migrations/` - Alembic migration configuration and version history
- `data/` - Seed course data CSV file

## Dependencies

Install the dependencies before running the project.

```powershell
python -m venv venv
venv\Scripts\Activate.ps1
pip install Flask Flask-SQLAlchemy Flask-Login Flask-Migrate Flask-WTF
```

If you use pip on Windows with cmd.exe instead of PowerShell, use:

```cmd
venv\Scripts\activate
```

## Setup and Execution

1. Clone or copy the repository to your local machine.
2. Open a terminal in the project root.
3. Create and activate a virtual environment:

   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

4. Install required packages:

   ```powershell
   pip install Flask Flask-SQLAlchemy Flask-Login Flask-Migrate Flask-WTF
   ```

5. Create the database and run the app:

   ```powershell
   python app.py
   ```

6. Open the browser at:

   ```text
   http://127.0.0.1:5000/
   ```

## Initial Data and Default Accounts

On first startup, the app will automatically create:
- SQLite database at `instance/app.db`
- Default admin user:
  - Email: `admin@example.com`
  - Username: `admin`
  - Password: `adminpass`
- Default instructor user:
  - Username: `testuser`
  - Password: `testpassword`
- Default course categories
- Sample course data imported from `data/courses.csv`

## Notes

- Uploaded files are saved under `static/uploads`.
- If `instance/app.db` already exists, the app attempts to run pending Alembic migrations.
- For production, change `SECRET_KEY` in `config.py` and use a production-ready database.
- To reset the database, stop the app, delete `instance/app.db`, and restart.

## Running Migrations

If you need to manage migrations manually:

```powershell
flask db init
flask db migrate -m "message"
flask db upgrade
```

> Note: `app.py` already configures `Flask-Migrate` and will apply migrations at startup when the database exists.

## Contact

For enhancements or troubleshooting, inspect the blueprints in the `blueprints/` folder and the database models in `models.py`.
