# Risaralda Ecoturismo
<img width="1919" height="500" alt="image" src="https://github.com/user-attachments/assets/2f8be0af-cd73-48f0-98ef-b23449d985aa" />

# Risaralda EcoTurismo

Web platform for the promotion and management of ecotourism destinations in Risaralda, Colombia.
Built with **Laravel 12 (Backend)** and **React 19 (Frontend)**.

---

## Table of Contents

* [[Features](https://chatgpt.com/c/69c81dd8-39cc-83e9-a2c9-b29780a708c2#-features)](#-features)
* [[Technologies](https://chatgpt.com/c/69c81dd8-39cc-83e9-a2c9-b29780a708c2#-technologies)](#-technologies)
* [[Requirements](https://chatgpt.com/c/69c81dd8-39cc-83e9-a2c9-b29780a708c2#-requirements)](#-requirements)
* [[Installation](https://chatgpt.com/c/69c81dd8-39cc-83e9-a2c9-b29780a708c2#-installation)](#-installation)
* [[Configuration](https://chatgpt.com/c/69c81dd8-39cc-83e9-a2c9-b29780a708c2#-configuration)](#-configuration)
* [[Usage](https://chatgpt.com/c/69c81dd8-39cc-83e9-a2c9-b29780a708c2#-usage)](#-usage)
* [[Project Structure](https://chatgpt.com/c/69c81dd8-39cc-83e9-a2c9-b29780a708c2#-project-structure)](#-project-structure)
* [[Documentation](https://chatgpt.com/c/69c81dd8-39cc-83e9-a2c9-b29780a708c2#-documentation)](#-documentation)
* [[API](https://chatgpt.com/c/69c81dd8-39cc-83e9-a2c9-b29780a708c2#-api)](#-api)
* [[Users and Roles](https://chatgpt.com/c/69c81dd8-39cc-83e9-a2c9-b29780a708c2#-users-and-roles)](#-users-and-roles)
* [[Authentication](https://chatgpt.com/c/69c81dd8-39cc-83e9-a2c9-b29780a708c2#-authentication)](#-authentication)
* [[Interactive Map](https://chatgpt.com/c/69c81dd8-39cc-83e9-a2c9-b29780a708c2#-interactive-map)](#-interactive-map)
* [[Important Notes](https://chatgpt.com/c/69c81dd8-39cc-83e9-a2c9-b29780a708c2#-important-notes)](#-important-notes)
* [[Contributing](https://chatgpt.com/c/69c81dd8-39cc-83e9-a2c9-b29780a708c2#-contributing)](#-contributing)
* [[License](https://chatgpt.com/c/69c81dd8-39cc-83e9-a2c9-b29780a708c2#-license)](#-license)
* [[Contact](https://chatgpt.com/c/69c81dd8-39cc-83e9-a2c9-b29780a708c2#-contact)](#-contact)

---

## Features

* **User Authentication**: Full registration, login, and session management using Laravel Sanctum
* **Places Management**: Complete CRUD for tourist destinations with categories, images, and geolocation
* **Reservation System**: Users can book visits to destinations
* **Reviews & Ratings**: Commenting and rating system for places
* **Favorites**: Users can save favorite locations
* **Interactive Map**: Map visualization using Leaflet
* **Admin Panel**: Full administration panel for managing users, places, and reservations
* **Contact Form**: Message system with database persistence
* **User Profile**: Profile management with avatar support
* **Responsive Design**: Mobile-friendly and adaptive UI

---

## Technologies

### Backend

* Laravel 12
* Laravel Sanctum (Token-based authentication)
* PHP 8.2+
* SQLite (MySQL/PostgreSQL supported)

### Frontend

* React 19
* React Router DOM 7
* Axios
* Leaflet & React-Leaflet
* Vite
* CSS3

---

## Requirements

* PHP 8.2+
* Composer
* Node.js 18+ and npm
* SQLite / MySQL / PostgreSQL

---

## Installation

### 1. Clone repository

```bash
git clone https://github.com/Juanjo200701/Laravel_Ecoturismo.git
cd Laravel_Ecoturismo
```

### 2. Install dependencies

```bash
composer install
npm install
```

### 3. Environment setup

```bash
cp .env.example .env
php artisan key:generate
```

### 4. Configure database (.env)

```env
DB_CONNECTION=sqlite
```

For MySQL/PostgreSQL:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ecoturismo
DB_USERNAME=root
DB_PASSWORD=
```

### 5. Create SQLite database (if used)

```bash
touch database/database.sqlite
```

### 6. Run migrations

```bash
php artisan migrate
```

### 7. Seed database (optional)

```bash
php artisan db:seed
```

---

## Configuration

```env
APP_NAME="Risaralda EcoTourism"
APP_URL=http://localhost:8000

SANCTUM_STATEFUL_DOMAINS=localhost:5173,127.0.0.1:5173

DB_CONNECTION=sqlite
```

Ensure `vite.config.js` matches your development URL.

---

## Usage

### Development Mode

Run both servers:

```bash
# Laravel
php artisan serve

# React (Vite)
npm run dev
```

Or:

```bash
npm run serve
```

Access:

```
http://localhost:8000
```

---

### Production

```bash
npm run build

php artisan config:cache
php artisan route:cache
php artisan view:cache
```

Configure Apache/Nginx to point to:

```
/public
```

---

## Project Structure

```
Laravel_Ecoturismo/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── API/
│   │   │   ├── Admin/
│   │   │   └── Auth/
│   │   └── Middleware/
│   └── Models/
├── database/
│   ├── migrations/
│   └── seeders/
├── resources/
│   ├── js/react/
│   │   ├── components/
│   │   ├── context/
│   │   ├── services/
│   │   ├── admin/
│   │   ├── places/
│   │   ├── login/
│   │   ├── contact/
│   │   └── map/
│   └── views/
├── routes/
│   ├── api.php
│   └── web.php
├── public/
└── vite.config.js
```

---

## Documentation

* `README.md` → Project overview
* `SETUP.md` → Installation guide
* `ARCHITECTURE.md` → System architecture
* `FLOW.md` → Application flows
* `API_DOCUMENTATION.md` → API reference
* `DATABASE.md` → Database schema

---

## API

Base URL:

```
/api
```

### Main Endpoints

```
POST   /api/register
POST   /api/login
GET    /api/places
GET    /api/places/{id}
POST   /api/reservations
POST   /api/contacts
```

---

## Users and Roles

### Regular User

* View places
* Make reservations
* Add reviews
* Save favorites
* Manage profile

### Administrator

* Full user capabilities
* Manage places and categories (CRUD)
* Manage users
* View all reservations
* Access contact messages

---

## Authentication

Uses Laravel Sanctum (token-based):

```
Authorization: Bearer {token}
```

* Token expiration: **30 days**

---

## Interactive Map

* Displays all places with coordinates
* Click markers for details
* Navigation to detail pages

---

## Important Notes

* Default DB: SQLite (configurable)
* Images stored in:

  ```
  storage/app/public/places/
  storage/app/public/profiles/
  ```
* Tokens stored in:

  ```
  personal_access_tokens
  ```
* CORS configured for development

---

## Contributing

```bash
git checkout -b feature/AmazingFeature
git commit -m "Add AmazingFeature"
git push origin feature/AmazingFeature
```

Then open a Pull Request.

---

## License

MIT License

---

## Contact

proyectoecoturismo2@gmail.com

---

## Version

**Version:** 1.0.0
**Last Updated:** February 2026

---



