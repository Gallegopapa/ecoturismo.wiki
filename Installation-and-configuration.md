# Prerequisites

* Git
* MySQL
* React (Vite)
* PHP
* Laravel

---

# Repository Cloning

Copy the repository URL created in Git:
https://github.com/Juanjo200701/Laravel_Ecoturismo.git

---

## Getting Started

### First Time (Installation)

```bash id="m3a7vl"
# Install dependencies
composer install
npm install

# Environment setup
copy .env.example .env
php artisan key:generate
php artisan migrate
```

---

### Start Servers

**Easiest option (single command):**

```bash id="8s3xk2"
npm run serve
```

**Or manually (two terminals):**

**Terminal 1:**

```bash id="6qxbn2"
php artisan serve
```

**Terminal 2:**

```bash id="v9d8kp"
npm run dev
```

---

### Open Browser

Go to:

```id="6j3rta"
http://localhost:8000
```

---

## What Changed?

* The frontend is now 100% React
* Validations are handled in the controllers (backend)
* `.blade.php` views are no longer needed (except `app.blade.php`)
* It is now a Single Page Application (SPA)

---