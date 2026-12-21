# ai-career-guidance-system
code for ai career guidance system
```python
from flask import Flask, render_template, request, redirect, session, flash
import sqlite3

from werkzeug.security import (
    generate_password_hash,
    check_password_hash
)

app = Flask(__name__)

app.secret_key = "replace-with-a-secure-random-secret"

DATABASE = "career.db"


# =====================================
# 1. DATABASE CONNECTION
# =====================================

def get_db():

    conn = sqlite3.connect(DATABASE)
    conn.row_factory = sqlite3.Row

    return conn


# =====================================
# 2. CREATE DATABASE TABLES
# =====================================

def create_tables():

    conn = get_db()

    conn.execute("""
        CREATE TABLE IF NOT EXISTS users (

            id INTEGER PRIMARY KEY AUTOINCREMENT,

            name TEXT NOT NULL,

            email TEXT UNIQUE NOT NULL,

            password TEXT NOT NULL

        )
    """)

    conn.execute("""
        CREATE TABLE IF NOT EXISTS assessments (

            id INTEGER PRIMARY KEY AUTOINCREMENT,

            user_id INTEGER NOT NULL,

            qualification TEXT NOT NULL,

            subject TEXT NOT NULL,

            skills TEXT NOT NULL,

            interests TEXT NOT NULL,

            marks REAL NOT NULL,

            career TEXT,

            courses TEXT,

            FOREIGN KEY(user_id) REFERENCES users(id)

        )
    """)

    conn.commit()
    conn.close()


# =====================================
# 3. HOME PAGE
# =====================================

@app.route("/")
def home():

    return render_template("index.html")


# =====================================
# 4. STUDENT REGISTRATION
# =====================================

@app.route("/register", methods=["GET", "POST"])
def register():

    if request.method == "POST":

        name = request.form.get("name", "").strip()

        email = request.form.get("email", "").strip().lower()

        password = request.form.get("password", "")

        if not name or not email or len(password) < 8:

            flash("Enter valid details. Password must have at least 8 characters.")

            return redirect("/register")

        hashed_password = generate_password_hash(password)

        conn = get_db()

        try:

            conn.execute(
                """
                INSERT INTO users (name, email, password)
                VALUES (?, ?, ?)
                """,

                (name, email, hashed_password)

            )

            conn.commit()

            flash("Registration successful! Please login.")

            return redirect("/login")

        except sqlite3.IntegrityError:

            flash("Email already registered.")

        finally:

            conn.close()

    return render_template("register.html")


# =====================================
# 5. STUDENT LOGIN
# =====================================

@app.route("/login", methods=["GET", "POST"])
def login():

    if request.method == "POST":

        email = request.form.get("email", "").strip().lower()

        password = request.form.get("password", "")

        conn = get_db()

        user = conn.execute(
            """
            SELECT * FROM users
            WHERE email = ?
            """,

            (email,)

        ).fetchone()

        conn.close()

        if user and check_password_hash(user["password"], password):

            session.clear()

            session["user_id"] = user["id"]

            session["name"] = user["name"]

            return redirect("/dashboard")

        flash("Invalid email or password.")

    return render_template("login.html")


# =====================================
# 6. AI CAREER RECOMMENDATION ENGINE
# =====================================

def recommend_career(subject, skills, interests):

    combined_text = (
        subject + " " + skills + " " + interests
    ).lower()

    career_data = {

        "Software Developer": {

            "keywords": [
                "computer",
                "programming",
                "coding",
                "technology",
                "problem solving",
                "python",
                "java"
            ],

            "courses": [
                "Python Programming",
                "Web Development",
                "Data Structures",
                "Software Engineering"
            ]

        },

        "Data Scientist": {

            "keywords": [
                "mathematics",
                "statistics",
                "data",
                "analysis",
                "logical thinking",
                "machine learning"
            ],

            "courses": [
                "Python for Data Science",
                "Statistics",
                "Machine Learning",
                "Data Analytics"
            ]

        },

        "Doctor": {

            "keywords": [
                "biology",
                "medical",
                "health",
                "science",
                "helping people"
            ],

            "courses": [
                "MBBS",
                "BDS",
                "Nursing",
                "Medical Laboratory Technology"
            ]

        },

        "Teacher": {

            "keywords": [
                "teaching",
                "education",
                "communication",
                "reading",
                "learning"
            ],

            "courses": [
                "Bachelor of Education",
                "Subject Specialization",
                "Communication Skills"
            ]

        },

        "Graphic Designer": {

            "keywords": [
                "design",
                "drawing",
                "creativity",
                "art",
                "visual"
            ],

            "courses": [
                "Graphic Design",
                "UI/UX Design",
                "Adobe Photoshop",
                "Visual Communication"
            ]

        },

        "Business Analyst": {

            "keywords": [
                "business",
                "management",
                "finance",
                "communication",
                "analysis"
            ],

            "courses": [
                "Business Analytics",
                "Microsoft Excel",
                "Power BI",
                "Project Management"
            ]

        },

        "Cybersecurity Analyst": {

            "keywords": [
                "security",
                "network",
                "computer",
                "technology",
                "problem solving"
            ],

            "courses": [
                "Networking Fundamentals",
                "Cybersecurity",
                "Ethical Hacking",
                "Information Security"
            ]

        }

    }

    results = []

    for career, details in career_data.items():

        score = 0

        for keyword in details["keywords"]:

            if keyword in combined_text:

                score += 1

        if score > 0:

            results.append({

                "career": career,

                "score": score,

                "courses": details["courses"]

            })

    results.sort(
        key=lambda item: item["score"],
        reverse=True
    )

    return results[:3]


# =====================================
# 7. STUDENT DASHBOARD
# =====================================

@app.route("/dashboard", methods=["GET", "POST"])
def dashboard():

    if "user_id" not in session:

        return redirect("/login")

    recommendations = []

    if request.method == "POST":

        qualification = request.form.get(
            "qualification", ""
        ).strip()

        subject = request.form.get(
            "subject", ""
        ).strip()

        skills = request.form.get(
            "skills", ""
        ).strip()

        interests = request.form.get(
            "interests", ""
        ).strip()

        try:

            marks = float(request.form.get("marks", ""))

        except (ValueError, TypeError):

            flash("Please enter valid academic marks.")

            return redirect("/dashboard")

        if (
            not qualification
            or not subject
            or not skills
            or not interests
            or not 0 <= marks <= 100
        ):

            flash("Please enter all details correctly.")

            return redirect("/dashboard")

        recommendations = recommend_career(
            subject,
            skills,
            interests
        )

        career_names = ", ".join(
            item["career"]
            for item in recommendations
        )

        course_names = "; ".join(
            course
            for item in recommendations
            for course in item["courses"]
        )

        conn = get_db()

        conn.execute(
            """
            INSERT INTO assessments
            (
                user_id,
                qualification,
                subject,
                skills,
                interests,
                marks,
                career,
                courses
            )

            VALUES (?, ?, ?, ?, ?, ?, ?, ?)
            """,

            (
                session["user_id"],
                qualification,
                subject,
                skills,
                interests,
                marks,
                career_names,
                course_names
            )
        )

        conn.commit()
        conn.close()

    return render_template(
        "dashboard.html",

        name=session["name"],

        recommendations=recommendations
    )


# =====================================
# 8. CAREER ASSESSMENT HISTORY
# =====================================

@app.route("/history")
def history():

    if "user_id" not in session:

        return redirect("/login")

    conn = get_db()

    assessments = conn.execute(
        """
        SELECT *
        FROM assessments
        WHERE user_id = ?
        ORDER BY id DESC
        """,

        (session["user_id"],)

    ).fetchall()

    conn.close()

    return render_template(
        "history.html",

        assessments=assessments,

        name=session["name"]
    )


# =====================================
# 9. LOGOUT
# =====================================

@app.route("/logout")
def logout():

    session.clear()

    flash("You have successfully logged out.")

    return redirect("/login")


# =====================================
# 10. RUN APPLICATION
# =====================================

if __name__ == "__main__":

    create_tables()

    app.run(
        host="127.0.0.1",
        port=5000,
        debug=True
    )
```
