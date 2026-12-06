# EDURAY — Online Learning Platform

**Learn Without Limits.** EDURAY is a full-stack e-learning platform where instructors create and run courses and students enroll, watch lessons, take timed quizzes, join live classes, ask questions, and earn downloadable certificates.

Built with **PHP**, **MySQL**, **Bootstrap 5** and **JavaScript**.

## Features

### 👩‍🎓 For Students
- **Account sign-up with email OTP verification**, plus secure login and password reset by email
- **Browse and enroll** in courses, with a personal **My Courses** dashboard
- **Video lessons** (YouTube embeds or uploaded video files) with **automatic progress tracking** that resumes where you left off
- **Timed quizzes** that auto-submit when time runs out, with scores saved per attempt
- **Live classes** scheduled through Google Meet links
- **Course Q&A**: ask questions under a course and get replies from the instructor
- **Community forum** for posts and answers across the platform
- **Learning roadmaps**: pick a career sector and a duration to get a month-by-month learning plan
- **Certificates**: unlocked automatically after finishing every video and quiz in a course, showing the quiz score and a unique certificate ID, and downloadable as a PDF
- **Profile** with photo upload

### 👨‍🏫 For Instructors
- Separate **instructor registration** and dashboard
- **Create and edit courses** with cover images, course codes and deadlines
- **Add lessons** by pasting a YouTube link or uploading MP4 / WebM / MOV files (up to 500 MB)
- **Build quizzes** with multiple-choice questions and time limits
- **Schedule live classes** (Google Meet)
- **Student performance**: see every enrolled student's progress, and review quiz answers question by question
- **Answer student questions**, sorted into answered and unanswered
- **Allow retakes**: reset a student's quiz attempts for a course

### 🛡️ For Admins
- Admin dashboard to manage **all courses, students and instructors**
- Add, edit and delete courses, videos, quizzes and live classes platform-wide

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP (sessions, role-based access) |
| Database | MySQL with prepared statements (mysqli) |
| Frontend | HTML, CSS, JavaScript, Bootstrap 5, Font Awesome |
| Email | PHPMailer (Gmail SMTP) for OTP and password reset emails |
| Certificates | html2canvas + jsPDF (in-browser PDF generation) |
| Security | `password_hash` / `password_verify`, prepared statements, OTP email verification |
| Local server | XAMPP (Apache + MySQL) |

## Database

Main tables: `users`, `courses`, `enrollments`, `videos`, `video_progress`, `quizzes`, `quiz_questions`, `quiz_attempts`, `quiz_answer_details`, `live_classes`, `course_questions`, `course_question_replies`, `community_posts`, `community_answers`, `roadmaps`.

## Project Structure

```
├── index.php                  # Home page
├── login.php / register.php   # Authentication (+ verify_otp.php, forgetpassword.php, reset_password.php)
├── courses.php                # Course catalog
├── my_courses.php             # Student dashboard
├── watch.php                  # Video player with progress tracking
├── attempt_quiz.php           # Timed quizzes
├── certificate.php            # Certificate generation and download
├── community.php              # Community forum
├── roadmap.php                # Career learning roadmaps
├── instructor_dashboard.php   # Instructor tools
├── admin_dashboard.php        # Admin tools
├── db.php                     # Database connection
├── includes/                  # Shared header, navbar, footer
├── src/                       # PHPMailer library
└── uploads/                   # Course covers, thumbnails, profile photos
```

## Run It Locally

1. Install [XAMPP](https://www.apachefriends.org/) and start **Apache** and **MySQL**.
2. Copy this folder into `xampp/htdocs/eduray`.
3. In **phpMyAdmin**, create a database named `eduray_portal2` and import the database file (`database.sql`).
4. Check the connection settings in `db.php`.
5. To send OTP and password-reset emails, add your own Gmail address and [app password](https://support.google.com/accounts/answer/185833) in `register.php` and `send_reset_link.php`. **Never commit real passwords to GitHub.**
6. Open `http://localhost/eduray` in your browser.

## Screenshots

<!-- Add screenshots here, for example:
![Home page](screenshots/home.png)
![Course player](screenshots/watch.png)
![Certificate](screenshots/certificate.png)
-->

## Author

**Ishmam Rahman Shuhan**
[Portfolio](https://ishmamrahman.github.io) · [LinkedIn](https://www.linkedin.com/in/ishmam-rahman-shuhan) · [GitHub](https://github.com/IshmamRahman)
