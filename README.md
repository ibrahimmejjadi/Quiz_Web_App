# Quiz Web App: Flask + SQLite

A role-based quiz web application built with Python and Flask.
Designed for classroom use: teachers manage students, students take quizzes.


---

## Features

- 3 role levels: Admin Full / Admin Mini / Student
- Students can take each quiz once (no retakes without admin reset)
- Answer choices are shuffled randomly each time
- Teachers (Admin Mini) view all student scores and pass/fail status
- Admin Full can create users, delete users, and reset scores
- 6 quizzes covering: Python, Pseudo-code, Flowcharts, SQL, HTML/CSS, Flask

---

## Screenshots

---

### Login Page
![Login Page](Img/1.png)

---

### Student Home - Quiz Selection
![Student Home](Img/2.png)
> Students see all available quizzes. Each quiz can only be taken once per student.

---

### Quiz Question Page
![Quiz Question](Img/3.png)
> Answer choices are shuffled randomly on each attempt to prevent memorization.

---

### Quiz Result Page
![Quiz Result](Img/4.png)
> Score is saved automatically to the SQLite database the moment the quiz ends.

---

### Admin Mini Panel - Teacher Score Overview
![Admin Mini](Img/5.png)
> Teachers see all student scores, quizzes completed, and pass/fail status.

---

### Student Detail Results - Per Quiz Breakdown
![Student Details](Img/6.png)
> Drill-down view showing each quiz a student attempted, their score, and the date taken.

---

### Admin Full Panel - User Management
![Admin Full](Img/7.png)
> Full admin can delete any user or reset their scores. All user data is stored in SQLite.

---

### Admin Full - Create New User Form
![Create User](Img/8.png)
> Admin can create new users and assign their role: User, Admin Mini, or Admin Full.

---

## Tech Stack

- Python 3
- Flask (web framework + routing + sessions)
- SQLite (database)
- Jinja2 (HTML templating)
- CSS (custom dark theme)

---

## How to Run

```bash
# 1. Clone the repo
git clone https://github.com/ibrahimmejjadi/Quiz_Web_App.git
cd Quiz_Web_App

# 2. Install Flask
pip install flask

# 3. Start the app
python app.py
```

Then open http://localhost:5000 in your browser.

The database (`quiz.sqlite`) is included, with the 6 quizzes and the test accounts below. To rebuild the quizzes from scratch, run `python Quiz_Create.py`.

---

## Test Accounts

Demo accounts for local testing only.

| Role       | Email                  | Password    |
|------------|------------------------|-------------|
| Admin Full | Ibrahim_quiz@admin     | admin123    |
| Admin Mini | teacher@quiz.com       | teacher123  |
| Student    | student@quiz.com       | student123  |

---

## Known Limitations

This is a school project. Known areas for improvement:
- Passwords are stored in plain text (should use hashing e.g. bcrypt)
- Some queries use f-strings instead of parameterized queries (SQL injection risk)
- The delete-user and reset-scores actions only check that someone is logged in, not that they are Admin Full
- The correct answer is sent to the browser in a hidden field, so a student could read it in the page source
- The Flask secret key is written in the code, and the app runs in debug mode on all network interfaces: run it on your own computer only
- No registration page (users created by admin only)

---

## 👨‍💻 Author

**Ibrahim Mejjadi**: Systems & Networks Student, CMC Tangier

🔗 LinkedIn: [linkedin.com/in/ibrahimmejjadi](https://linkedin.com/in/ibrahimmejjadi)

📧 Email: ibrahim.mejjadi@gmail.com
