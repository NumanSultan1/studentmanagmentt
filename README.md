# Student Management System

**A Laravel web app for running a small institute: courses, student enrollment, testimonials and an admin dashboard.**

Visitors can browse courses, the gallery and testimonials and send a contact message. Students sign up, enroll in courses and leave testimonials from their own dashboard. Admins manage students, courses, gallery images, testimonials and messages from a protected admin panel.

> 📸 _Screenshots coming soon. Add images to a `screenshots/` folder and link them here._

## ✨ Features

### Public site
- Home, About, Courses (with detail pages), Gallery, Testimonials and Contact pages
- Contact form that saves messages for the admin

### Students
- Register and log in (Laravel Breeze)
- Enroll in courses and view enrolled courses on a personal dashboard
- Submit testimonials
- Edit profile, including a profile photo

### Admin panel
- Dashboard with key numbers
- Full CRUD for students and courses
- Gallery uploads
- Feature or remove testimonials
- Read, mark and delete contact messages
- Admin-only routes protected by an `admin` middleware

## 🛠️ Tech Stack

| Area | Tools |
|---|---|
| Backend | PHP 8.3+, Laravel 13, Laravel Breeze |
| Frontend | Blade, Tailwind CSS, Alpine.js, Vite |
| Database | SQLite by default (MySQL works too) |
| DevOps | Docker, deployable to Render |

## 🗄️ Data Model
`users`, `students`, `courses`, `enrollments`, `gallery`, `testimonials`, `contact_messages`

## 🚀 Getting Started

### Prerequisites
PHP 8.3+, Composer, Node.js 18+

### Setup
```bash
git clone https://github.com/NumanSultan1/studentmanagmentt.git
cd studentmanagmentt

composer install
npm install

cp .env.example .env
php artisan key:generate

touch database/database.sqlite
php artisan migrate --seed
```

### Run
```bash
npm run dev          # in one terminal
php artisan serve    # in another
```
Open http://localhost:8000.

### Admin account
The seeder never uses a password from the code. Before running `php artisan migrate --seed`, set these in `.env`:

```env
ADMIN_EMAIL=you@example.com
ADMIN_PASSWORD=choose-a-strong-password
SEED_DEMO_DATA=true   # optional, local only: adds a demo student with a random password
```

If `ADMIN_PASSWORD` is empty on your own computer, the seeder creates the admin with a random password and prints it once in the terminal. In production it skips the admin until you set `ADMIN_PASSWORD`.

### With Docker
```bash
docker build -t student-management .
docker run -p 8080:80 -e ADMIN_EMAIL=you@example.com -e ADMIN_PASSWORD=your-strong-password student-management
```
The image runs with `APP_ENV=production` and `APP_DEBUG=false`. On Render, add `ADMIN_EMAIL` and `ADMIN_PASSWORD` as environment variables.

## 👤 Author
**Syed Numan Shah**, BS Computer Science, COMSATS University Islamabad (Wah Campus)
GitHub: [@NumanSultan1](https://github.com/NumanSultan1)
