## Project Structure

```
Laravel_Ecoturismo/
├── resources/
│   ├── js/
│   │   ├── app.js              # Main entry point
│   │   ├── App.jsx             # Legacy root component (can be removed)
│   │   └── react/
│   │       ├── App.jsx         # Main React component
│   │       ├── main.jsx        # Routing setup (no longer used)
│   │       ├── index.css       # Global styles
│   │       ├── components/     # Reusable components
│   │       ├── login/          # Login page
│   │       ├── profile/        # Profile page
│   │       ├── settings/       # Settings page
│   │       ├── places/         # Places page
│   │       ├── comments/       # Comments page
│   │       └── contact/        # Contact page
│   └── views/
│       └── app.blade.php       # Master view that mounts React
├── routes/
│   ├── web.php                 # Web routes (API + React fallback)
│   └── api.php                 # API routes
└── vite.config.js              # Vite configuration with React
```

---

## How It Works

### 1. **Master View** (`resources/views/app.blade.php`)

This is the ONLY Blade view served. It contains:

* The `<div id="root"></div>` where React is mounted
* The CSRF token for requests
* Authenticated user data injected as JavaScript

---

### 2. **Entry Point** (`resources/js/app.js`)

* Imports React and React Router
* Defines all application routes
* Mounts the React application into the `#root` div

---

### 3. **React Components** (`resources/js/react/`)

All JSX components are organized by functionality:

* `App.jsx` - Main page
* `login/page.jsx` - Login/Register
* `profile/page.jsx` - User profile
* `settings/Page.jsx` - Settings
* etc.

---

### 4. **Routes** (`routes/web.php`)

Routes are organized as follows:

1. **Authentication routes** (POST) - `/login`, `/register`, `/logout`
2. **API routes** (GET, POST, PUT, DELETE) - `/reservations`, `/favorites`, `/profile`, etc.
3. **React fallback** (GET) - All other routes serve `app.blade.php`

---
