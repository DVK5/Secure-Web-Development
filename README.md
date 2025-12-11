# 📚 Secure Student Management System (SSMS)

A modern, secure, and fully-featured web application for managing student records, academic modules, and grades with role-based access control.

## 🎯 Project Overview

The Secure Student Management System is a Flask-based application designed to streamline academic record management with a focus on security, usability, and professional design. The system supports two main user roles:

- **Administrators**: Manage students, modules, grades, and system operations
- **Students**: View personal information, enrolled modules, and academic performance

## ✨ Key Features

### 🔐 Security Features
- **Password Hashing**: PBKDF2:SHA256 encryption for all passwords
- **Session Management**: Secure session handling with Flask sessions
- **CSRF Protection**: Cross-Site Request Forgery protection
- **Input Validation**: Server-side validation for all user inputs
- **Role-Based Access Control**: Different permissions for admin and student roles
- **Secure Database**: SQLite with SQLAlchemy ORM

### 👨‍💼 Admin Features
- **Student Management**: View, create, edit, and delete student records
- **Module Management**: Manage course modules with descriptions and credits
- **Grade Management**: Assign and track grades for students
- **Dashboard**: System overview with statistics
- **Data Validation**: Form validation before database operations

### 👨‍🎓 Student Features
- **Dashboard**: Personalized academic overview
- **Profile Management**: View personal and academic information
- **Module Enrollment**: View enrolled modules
- **Grade Tracking**: Check grades and GPA calculation
- **Academic Statistics**: View enrollment and grade statistics

### 🎨 Frontend Features
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile
- **Modern UI/UX**: Beautiful gradient designs and smooth animations
- **Professional Styling**: CSS variables, animations, and transitions
- **Interactive Components**: Modals, alerts, forms, and data tables
- **Real-time Feedback**: Form validation and password strength indicators

## 📋 Tech Stack

### Backend
- **Framework**: Flask 3.x
- **Database**: SQLite with SQLAlchemy ORM
- **Password Hashing**: Werkzeug security utilities
- **Session Management**: Flask sessions
- **Templating**: Jinja2

### Frontend
- **Markup**: HTML5
- **Styling**: Custom CSS3 (950+ lines)
- **Scripting**: Vanilla JavaScript (570+ lines)
- **Layout**: Responsive CSS Grid and Flexbox
- **Icons**: Unicode emojis and symbols

### Development
- **Python Version**: 3.x
- **Package Manager**: UV (uv run)
- **Virtual Environment**: Python venv

## 📁 Project Structure

```
secure-student-management-system/
├── main.py                          # Application entry point
├── pyproject.toml                   # Project configuration
├── README.md                        # Project documentation (this file)
├── instance/                        # Runtime data
│   └── app.db                       # SQLite database
│
├── app/
│   ├── __init__.py                  # Application factory
│   ├── config.py                    # Configuration settings
│   ├── database.py                  # Database initialization
│   │
│   ├── models/                      # Data models
│   │   ├── user_model.py            # User model (admin/student)
│   │   ├── student_model.py         # Student profile data
│   │   ├── module_model.py          # Academic modules
│   │   ├── grade_model.py           # Student grades
│   │   └── enrollment_model.py      # Module enrollments
│   │
│   ├── routes/                      # Route handlers
│   │   ├── auth_routes.py           # Login, logout, register, home
│   │   ├── admin_routes.py          # Admin dashboard and CRUD
│   │   ├── student_routes.py        # Student dashboard and views
│   │   └── module_routes.py         # Module management
│   │
│   ├── security/                    # Security utilities
│   │   ├── auth_middleware.py       # Authentication middleware
│   │   ├── csrf_protection.py       # CSRF protection
│   │   ├── password_hashing.py      # Password utilities
│   │   └── validation.py            # Input validation
│   │
│   ├── utils/                       # Utility functions
│   │   ├── decorators.py            # Custom decorators
│   │   └── helpers.py               # Helper functions
│   │
│   ├── static/                      # Static assets
│   │   ├── css/
│   │   │   └── style.css            # Main stylesheet (950+ lines)
│   │   └── js/
│   │       └── main.js              # JavaScript utilities (570+ lines)
│   │
│   └── templates/                   # HTML templates
│       ├── layout.html              # Base template
│       ├── home.html                # Landing page
│       ├── login.html               # Login page
│       ├── register.html            # Student registration
│       │
│       ├── admin/                   # Admin templates
│       │   ├── dashboard.html       # Admin dashboard
│       │   ├── manage_students.html # Student management
│       │   ├── manage_modules.html  # Module management
│       │   └── manage_grades.html   # Grade management
│       │
│       └── student/                 # Student templates
│           ├── dashboard.html       # Student dashboard
│           ├── profile.html         # Student profile
│           ├── modules.html         # Enrolled modules
│           └── grades.html          # Grade tracking
```

## 🚀 Getting Started

### Prerequisites
- Python 3.8 or higher
- pip or UV package manager
- 100MB free disk space

### Installation

1. **Clone the repository** (or download the project)
```bash
cd secure-student-management-system
```

2. **Create virtual environment** (optional but recommended)
```bash
uv venv .venv
.venv\Scripts\activate  # On Windows
# or
source .venv/bin/activate  # On macOS/Linux
```

3. **Install dependencies**
```bash
uv sync

```


The database will be automatically created on first run.

### Running the Application

**Using UV (Recommended)**:
```bash
uv run run.py
```

```

The application will start at: **http://127.0.0.1:5000/**

### 🔐 Default Admin Credentials

After the first run, use these credentials to access the admin panel:

| Field | Value |
|-------|-------|
| **Email** | `admin@university.edu` |
| **Password** | `Admin@123` |
| **URL** | http://127.0.0.1:5000/login |
| **Dashboard** | http://127.0.0.1:5000/admin/dashboard |

**⚠️ Security Note**: Change the default password immediately in production environments.

## 📖 Usage Guide

### First Time Setup

1. **Access the home page**: http://127.0.0.1:5000/
2. **Create an admin account**: Contact system administrator
3. **Student Registration**: Click "Register" on login page
4. **Login**: Use your credentials to access the system

### User Roles

#### Administrator Access
- **URL**: http://127.0.0.1:5000/admin/dashboard
- **Features**:
  - View system statistics
  - Manage student records
  - Create and edit modules
  - Assign and manage grades
  - View system analytics

#### Student Access
- **URL**: http://127.0.0.1:5000/student/dashboard
- **Features**:
  - View personal dashboard
  - Check academic information
  - View enrolled modules
  - Check grades and GPA
  - Update profile information

### Creating Test Data

Run the initialization script to create sample data:
```bash
python -c "from app import create_app; app = create_app(); app.app_context().push(); from app.database import db; db.create_all()"
```

## 🔐 Security Implementation

### Authentication
- User credentials stored with PBKDF2:SHA256 hashing
- Session-based authentication
- Automatic logout on session expiration
- Password strength validation on registration

### Authorization
- Role-based access control (RBAC)
- Admin-only endpoints protected
- Student-specific data isolation
- Input validation on all forms

### Data Protection
- SQL injection prevention via SQLAlchemy ORM
- CSRF token validation (where applicable)
- Secure password requirements
- XSS prevention through Jinja2 templating

## 🎨 Design System

### Colors
- **Primary Gradient**: `#667eea` to `#764ba2` (Purple/Blue)
- **Success**: `#10b981` (Green)
- **Danger**: `#ef4444` (Red)
- **Warning**: `#f59e0b` (Amber)
- **Neutral**: `#1f2937` to `#f3f4f6` (Gray shades)

### Typography
- **Headers**: Bold, large font sizes (1.5rem - 2rem)
- **Body**: 1rem, readable line height (1.5)
- **Labels**: 0.875rem, uppercase, bold

### Components
- **Cards**: White background, rounded corners, subtle shadows
- **Buttons**: Gradient backgrounds, hover effects, smooth transitions
- **Forms**: Clear labels, focused states, validation messages
- **Tables**: Striped rows, hover effects, responsive design

## 📱 Responsive Breakpoints

- **Mobile**: < 480px (single column layouts)
- **Tablet**: 480px - 768px (two column layouts)
- **Desktop**: > 768px (full multi-column layouts)

## 🗄️ Database Schema

### Users Table
```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name VARCHAR(120) NOT NULL,
    email VARCHAR(120) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL  -- 'admin' or 'student'
);
```

### Students Table
```sql
CREATE TABLE students (
    id INTEGER PRIMARY KEY,
    user_id INTEGER FOREIGN KEY UNIQUE,
    student_number VARCHAR(50) UNIQUE NOT NULL,
    course VARCHAR(120) NOT NULL,
    year INTEGER NOT NULL  -- 1-4
);
```

### Modules Table
```sql
CREATE TABLE modules (
    id INTEGER PRIMARY KEY,
    code VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(120) NOT NULL,
    description TEXT,
    credits INTEGER NOT NULL
);
```

### Enrollments Table
```sql
CREATE TABLE enrollments (
    id INTEGER PRIMARY KEY,
    student_id INTEGER FOREIGN KEY,
    module_id INTEGER FOREIGN KEY,
    enrollment_date DATETIME
);
```

### Grades Table
```sql
CREATE TABLE grades (
    id INTEGER PRIMARY KEY,
    student_id INTEGER FOREIGN KEY,
    module_id INTEGER FOREIGN KEY,
    grade VARCHAR(2),  -- A, B, C, D, F
    points FLOAT,
    graded_date DATETIME
);
```

## 🔧 Configuration

Edit `app/config.py` to customize:

```python
# Database location
SQLALCHEMY_DATABASE_URI = 'sqlite:///instance/app.db'

# Session configuration
PERMANENT_SESSION_LIFETIME = 3600  # 1 hour

# Secret key for sessions
SECRET_KEY = 'your-secret-key'
```

## 📚 API Routes

### Authentication
- `GET /` - Home page
- `GET /login` - Login page
- `POST /login` - Process login
- `GET /register` - Student registration
- `POST /register` - Process registration
- `GET /logout` - Logout user

### Admin Routes
- `GET /admin/dashboard` - Admin dashboard
- `GET /admin/students` - List students
- `POST /admin/students` - Create student
- `GET /admin/modules` - List modules
- `POST /admin/modules` - Create module
- `GET /admin/grades` - Manage grades

### Student Routes
- `GET /student/dashboard` - Student dashboard
- `GET /student/profile` - Student profile
- `GET /student/modules` - Enrolled modules
- `GET /student/grades` - Student grades

## 🐛 Troubleshooting

### Database Connection Error
**Error**: `sqlite3.OperationalError: unable to open database file`

**Solution**: Create the `instance/` directory:
```bash
mkdir instance
```

### Template Not Found Error
**Error**: `jinja2.exceptions.TemplateNotFound`

**Solution**: Ensure all template files are in the correct `app/templates/` subdirectories.

### Port Already in Use
**Error**: `Address already in use`

**Solution**: Either stop the other process or change the port in `main.py`:
```python
app.run(host='127.0.0.1', port=5001, debug=True)
```

## 📝 File Descriptions

### Core Files

| File | Purpose |
|------|---------|
| `main.py` | Application entry point and server launcher |
| `app/__init__.py` | Flask app factory and initialization |
| `app/config.py` | Configuration settings and constants |
| `app/database.py` | Database connection and ORM setup |

### Models (app/models/)

| File | Purpose |
|------|---------|
| `user_model.py` | User authentication model (admin/student) |
| `student_model.py` | Student profile and academic info |
| `module_model.py` | Course module definitions |
| `grade_model.py` | Student grades and academic records |
| `enrollment_model.py` | Student module enrollments |

### Routes (app/routes/)

| File | Purpose |
|------|---------|
| `auth_routes.py` | Authentication, login, registration, home |
| `admin_routes.py` | Admin panel and CRUD operations |
| `student_routes.py` | Student dashboard and profile views |
| `module_routes.py` | Module management endpoints |

### Security (app/security/)

| File | Purpose |
|------|---------|
| `auth_middleware.py` | Authentication middleware |
| `csrf_protection.py` | CSRF token validation |
| `password_hashing.py` | Password hashing utilities |
| `validation.py` | Input validation functions |

### Frontend (app/static/)

| File | Purpose | Lines |
|------|---------|-------|
| `css/style.css` | Main stylesheet | 950+ |
| `js/main.js` | JavaScript utilities and classes | 570+ |

### Templates (app/templates/)

| File | Purpose |
|------|---------|
| `layout.html` | Base template with navigation |
| `home.html` | Landing page with features |
| `login.html` | User login form |
| `register.html` | Student registration form |
| `admin/dashboard.html` | Admin system overview |
| `admin/manage_students.html` | Student management interface |
| `admin/manage_modules.html` | Module management interface |
| `admin/manage_grades.html` | Grade management interface |
| `student/dashboard.html` | Student personal dashboard |
| `student/profile.html` | Student profile page |
| `student/modules.html` | Enrolled modules list |
| `student/grades.html` | Grade tracking page |

## 🎓 Features in Detail

### Dashboard Features

**Admin Dashboard**:
- Student count statistics
- Module count statistics
- Quick access links
- System overview
- Activity monitoring

**Student Dashboard**:
- Enrolled modules count
- Grades received count
- Current GPA display
- Year of study
- Quick navigation links
- Academic information summary

### Form Features

**Registration Form**:
- Full name input
- Email validation
- Student number (unique)
- Course/program selection
- Year of study (1-4)
- Password strength indicator
- Confirm password validation
- Real-time validation feedback

**Login Form**:
- Email input
- Password input
- Remember me option (optional)
- Forgot password link (optional)
- Clear error messages

### Data Management

**Student Management**:
- Add new students
- Edit student information
- View student details
- Search students
- Delete students
- Bulk operations

**Module Management**:
- Create course modules
- Edit module details
- View module information
- Manage module credits
- Delete modules

**Grade Management**:
- Assign grades to students
- Edit existing grades
- Calculate GPA
- Filter by module or student
- Grade scale reference

## 📊 Statistics and Analytics

### Available Metrics
- Total students
- Total modules
- Student GPA
- Grade distribution
- Enrollment statistics
- Module popularity
- Academic performance trends

## 🔄 Workflow Examples

### Student Registration Workflow
1. Click "Register" on home/login page
2. Fill registration form with personal details
3. Create secure password
4. Submit form
5. Receive confirmation
6. Login with credentials
7. Access dashboard

### Grade Assignment Workflow
1. Admin logs in
2. Navigate to "Manage Grades"
3. Select student and module
4. Enter grade (A-F)
5. Click save
6. Student can view updated grades

## 🌐 Deployment Considerations

### Production Checklist
- [ ] Change `SECRET_KEY` to random value
- [ ] Set `DEBUG = False`
- [ ] Use production database (PostgreSQL recommended)
- [ ] Enable HTTPS
- [ ] Set strong password requirements
- [ ] Configure email notifications
- [ ] Setup logging and monitoring
- [ ] Regular database backups
- [ ] User activity logging

### Environment Variables
```bash
FLASK_ENV=production
DATABASE_URL=postgresql://user:password@host/dbname
SECRET_KEY=your-secret-key-here
SESSION_TIMEOUT=3600
```

## 📞 Support & Maintenance

### Regular Maintenance Tasks
- Database backups (daily)
- Log file cleanup (weekly)
- Security updates (as needed)
- User access reviews (monthly)

### Common Maintenance Commands
```bash
# Backup database
cp instance/app.db instance/app.db.backup

# Reset database (development only)
rm instance/app.db

# Check Flask version
pip show flask
```

## 📄 License & Credits

**Secure Student Management System** - A modern educational management platform.

Built with:
- Flask Framework
- SQLAlchemy ORM
- Modern CSS & JavaScript
- Security best practices

## 🤝 Contributing

To contribute to this project:
1. Create a feature branch
2. Make your changes
3. Test thoroughly
4. Submit a pull request

## ⚠️ Important Notes

- This system is designed for educational/institutional use
- Always backup your database regularly
- Change default admin credentials in production
- Enable HTTPS for production deployments
- Keep all dependencies updated
- Review security settings periodically

## 📞 Contact & Support

For issues, questions, or suggestions:
- Check the troubleshooting section
- Review the documentation
- Contact your system administrator

---

**Last Updated**: December 6, 2025
**Version**: 1.0.0
**Status**: Production Ready
