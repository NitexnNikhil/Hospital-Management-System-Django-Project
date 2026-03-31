# Hospital Management System Django Project

A role-based hospital management web application built with Django and MySQL. The project includes separate flows for admins, doctors, and patients, along with appointment booking, patient management, medical history tracking, and basic website content management.

## Features

- Admin dashboard for managing doctor specializations, doctors, registered users, and website details
- Doctor registration and doctor dashboard
- Patient registration and patient dashboard
- Appointment booking, approval, cancellation, and history tracking
- Doctor-side patient records and medical history management
- Search and reporting screens for doctors, appointments, and date-based records
- Profile update and password change functionality

## Tech Stack

- Python
- Django 5.0.2
- MySQL / MariaDB
- `mysqlclient`
- Pillow
- HTML, CSS, JavaScript, Bootstrap-style templates

## Project Structure

```text
Hospital-Management-System-Django-Project/
├── Installation-Guide.docx
├── README.md
├── SQL File/
│   └── hmspythondb.sql
└── hms/
    ├── hospital/
    │   ├── manage.py
    │   ├── dasapp/
    │   ├── docappsystem/
    │   ├── media/
    │   ├── static/
    │   └── templates/
    └── venv/
```

## User Roles

- Admin can manage specializations, doctors, patient accounts, reports, and website content.
- Doctors can register, view appointments, add patients, and maintain medical histories.
- Patients can register, book appointments, view appointment history, and manage their profile.

## Getting Started

### 1. Open the Django project

The Django app is inside the `hms/hospital` folder:

```bash
cd hms/hospital
```

### 2. Create a virtual environment

The repository already contains an old `hms/venv` folder from the original setup, but creating a fresh virtual environment is recommended.

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows:

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

There is no `requirements.txt` file in this project, so install the main dependencies manually:

```bash
pip install django==5.0.2 mysqlclient==2.2.4 pillow
```

### 4. Configure the database

The default database configuration in `hms/hospital/docappsystem/settings.py` is:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'hmspythondb',
        'USER': 'root',
        'PASSWORD': '',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```

Update those values if your local MySQL setup uses a different username, password, or port.

### 5. Import the provided database dump

Create the database:

```sql
CREATE DATABASE hmspythondb;
```

Then import the SQL file. From the `hms/hospital` directory:

```bash
mysql -u root hmspythondb < "../../SQL File/hmspythondb.sql"
```

If you prefer a GUI workflow, you can also import `SQL File/hmspythondb.sql` using phpMyAdmin or XAMPP, which matches the original installation guide.

### 6. Alternative clean setup

If you do not want to use the sample SQL dump, you can start with migrations instead:

```bash
python manage.py migrate
python manage.py createsuperuser
```

If you choose this route, you will need to create your own doctors, specializations, and website content records manually before the full UI is useful.

### 7. Run the development server

```bash
python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000/
```

## Demo Credentials

The following demo accounts are referenced in the bundled installation guide and work with the provided SQL dump.

Note: the custom login page authenticates with **email + password**.

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@gmail.com` | `Test@123` |
| Doctor | `john12@gmail.com` | `Test@123` |
| Patient | `amit123@gmail.com` | `Test@123` |

## Important Paths

- Django project root: `hms/hospital`
- App code: `hms/hospital/dasapp`
- Project settings and role-based views: `hms/hospital/docappsystem`
- Templates: `hms/hospital/templates`
- Static files: `hms/hospital/static`
- Media uploads: `hms/hospital/media`
- Database dump: `SQL File/hmspythondb.sql`

## Notes

- The application uses a custom user model: `dasapp.CustomUser`.
- The main application login screen is available at `/login`.
- The landing page is available at `/`.
- Uploaded profile images are stored under the `media/profile_pic` area.
