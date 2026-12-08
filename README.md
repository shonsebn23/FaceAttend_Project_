# 🎓 FaceAttend – Smart Student Attendance Management System

**FaceAttend** is a face recognition-based student attendance management system developed using Python Flask and MySQL. It automates student attendance through camera-based face recognition while providing academic management, faculty monitoring, attendance reports and student dashboards.

The system helps educational institutions reduce manual attendance processing, improve accuracy and maintain organized academic attendance records.

## 🚀 Key Features

### 🔐 Authentication & Security
- Secure login system with password hashing.
- Role-based access control.
- Separate Admin, Faculty and Student portals.
- CSRF protection.
- Secure session management.

### 👨‍💼 Admin Module
- Manage students and faculty members.
- Add, edit, activate and deactivate student accounts.
- Manage courses, semesters and subjects.
- Organize academic years and sections.
- Assign faculty members.
- Manage student academic records.
- Track student placement and lifecycle history.

### 👨‍🏫 Faculty Module
- Faculty dashboard.
- Manage attendance sessions.
- Review and confirm attendance.
- Monitor student attendance records.
- Generate attendance reports.
- Handle attendance correction requests.

### 👨‍🎓 Student Module
- Student dashboard.
- View attendance records.
- Check attendance by semester, month and date.
- View attendance history.
- Submit attendance correction requests.
- Track academic placement history.

### 📸 Face Recognition Attendance
- Camera-based face detection and recognition.
- Face enrolment and matching using YuNet and SFace.
- Face embedding storage.
- Unknown-face handling.
- Automated entry and exit recording.
- Duplicate attendance prevention.
- Attendance session management.

### 📊 Reports & Analytics
- Attendance reports.
- CSV and PDF report generation.
- Attendance correction workflow.
- Student attendance monitoring.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML, CSS, JavaScript |
| Database | MySQL |
| Face Detection | OpenCV, YuNet |
| Face Recognition | SFace |
| Authentication | Flask-Login / Secure password hashing |
| Testing | Pytest |
| Version Control | Git & GitHub |
| CI/CD | GitHub Actions |

## 🏗️ System Architecture

FaceAttend follows a modular Flask application architecture.

- **Frontend:** User interfaces for Admin, Faculty and Students.
- **Backend:** Flask routes, authentication and business logic.
- **Database:** MySQL for academic information, face embeddings and attendance records.
- **Face Recognition Engine:** Processes facial data for student identification.
- **Reporting Module:** Generates attendance reports and correction records.

## 📂 Project Structure

```text
FaceAttend/
│
├── app.py
├── config.py
├── db.py
├── init_db.py
├── requirements.txt
├── requirements-dev.txt
├── .env.example
├── .gitignore
│
├── routes/
│   ├── __init__.py
│   └── main.py
│
├── templates/
│
├── static/
│   ├── css/
│   └── js/
│
├── database/
│   ├── schema.sql
│   └── seed.sql
│
├── docs/
│   ├── DEPLOYMENT.md
│   ├── DEMO.md
│   └── PRESENTATION.md
│
└── tests/
```

*Note: The structure above represents the documented core project layout; additional modules and test files may be present in the repository.*

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

```bash
cd FaceAttend
```

### 2. Create a Virtual Environment

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux:**

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

For development and testing:

```bash
pip install -r requirements-dev.txt
```

### 4. Configure Environment Variables

Create a local `.env` file using the example:

**Windows:**

```powershell
Copy-Item .env.example .env
```

**macOS / Linux:**

```bash
cp .env.example .env
```

Configure your MySQL credentials and application settings in `.env`.

Example:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=YOUR_MYSQL_PASSWORD
DB_NAME=faceattend

SECRET_KEY=YOUR_SECRET_KEY
FLASK_DEBUG=0
```

Use the actual variable names defined in your `.env.example` if they differ.

**Important:** Never upload your `.env` file or actual database credentials to GitHub.

### 5. Initialize the Database

Make sure your MySQL server is running.

Execute:

```bash
python init_db.py
```

This initializes the FaceAttend database and applies the required database migrations.

### 6. Create the First Administrator

Run:

```bash
flask --app app create-admin
```

Enter the administrator name, email and password when prompted.

### 7. Start the Application

```bash
python app.py
```

Open your browser:

```text
http://127.0.0.1:5000
```

## 🧪 Testing

FaceAttend includes automated unit, component, integration and system tests.

Run the complete test suite:

```bash
pytest
```

Run tests with coverage:

```bash
pytest --cov=. --cov-report=term-missing
```

Run system tests separately:

```bash
pytest tests/system -q
```

GitHub Actions is configured to run automated tests on pushes to the main branch and pull requests targeting main.

## 📚 Documentation

Additional project documentation:

- `docs/DEPLOYMENT.md` – Deployment instructions.
- `docs/DEMO.md` – Demo setup and verification.
- `docs/PRESENTATION.md` – Project presentation and limitations.

## 🔮 Future Enhancements

- Mobile application integration.
- Advanced attendance analytics and visualization.
- Email and push notifications.
- Cloud deployment and centralized data management.
- Enhanced face recognition performance under different lighting conditions.
- More advanced academic performance and attendance insights.

## 🎯 Project Objective

The main objective of FaceAttend is to modernize traditional attendance management by integrating face recognition technology with a centralized academic management system.

It provides a structured platform for administrators, faculty members and students while making attendance recording and monitoring more efficient.

## 👨‍💻 Developer

**Shon Sebastian**

MCA Student | Python Developer | Full-Stack Development Enthusiast

GitHub: [@shonsebn23](https://github.com/shonsebn23)

---

⭐ If you find this project interesting, consider giving the repository a star!

**FaceAttend – Making Student Attendance Smarter with Face Recognition.**
