# Usage Instructions

# Instructions for Using React + Laravel

---

## Created/Modified Files

### New files:

1. **`resources/js/react/services/api.js`** – API service with Axios configured
2. **`resources/js/react/context/AuthContext.jsx`** – Authentication context
3. **`resources/js/react/components/ProtectedRoute.jsx`** – Component for protected routes
4. **`resources/js/react/examples/PlacesExample.jsx`** – Usage example

### Modified files:

1. **`resources/js/app.js`** – Added AuthProvider
2. **`resources/js/react/login/page.jsx`** – Updated to use the API
3. **`resources/js/react/App.jsx`** – Updated to use AuthContext
4. **`resources/js/react/components/Header2/Header2.jsx`** – Added logout functionality
5. **`config/sanctum.php`** – CORS configured for React

---

## How It Works Now

### 1. Login/Register

* The user enters their credentials
* A request is sent to `/api/login` or `/api/register`
* The token is stored in `localStorage`
* The token is automatically attached to all requests

---

### 2. Automatic Authentication

* When the page loads, it checks if a token exists
* If the token is valid, the user remains authenticated
* If the token expires, it is cleared and the user is redirected to login

---

### 3. Protected Routes

* Protected routes verify if the user is authenticated
* If not authenticated, the user is redirected to login
* Admin permissions can be required using `requireAdmin={true}`

---

## How to Use in Your Components

### Basic example:

```jsx id="9y4cqx"
import { useAuth } from '../context/AuthContext';
import { placesService } from '../services/api';

function MyComponent() {
  const { user, isAuthenticated, logout } = useAuth();
  const [places, setPlaces] = useState([]);

  useEffect(() => {
    if (isAuthenticated) {
      placesService.getAll()
        .then(data => setPlaces(data))
        .catch(error => console.error(error));
    }
  }, [isAuthenticated]);

  return (
    <div>
      {isAuthenticated ? (
        <p>Hello, {user.name}!</p>
      ) : (
        <p>You are not authenticated</p>
      )}
    </div>
  );
}
```

---

## Available Services

All services are located in `resources/js/react/services/api.js`:

* **authService**: login, register, logout, verifyToken, getCurrentUser
* **placesService**: getAll, getById, create, update, delete
* **reservationsService**: getMyReservations, create, update, delete
* **reviewsService**: getByPlace, create, delete
* **favoritesService**: getAll, add, remove
* **categoriesService**: getAll, getById
* **profileService**: get, update, changePassword
* **messagesService**: send

---

## Testing the Application

1. **Start Laravel:**

```bash id="0njc0t"
php artisan serve
```

2. **Start Vite (in another terminal):**

```bash id="pq4e3m"
npm run dev
```

3. **Open your browser:**

* Go to `http://localhost:8000`
* Click on "Login"
* Try registering or logging in

---

## What Already Works

* API-based login
* API-based registration
* Logout
* Automatic token verification
* Protected routes
* Automatic token headers
* 401 error handling
* CORS configuration

---

## If Something Doesn't Work

1. **Check the browser console** (F12) for errors
2. **Verify the token in localStorage:**

```javascript id="8bchxl"
console.log(localStorage.getItem('token'));
```

3. **Check the API URL** in `resources/js/react/services/api.js`
4. **Ensure Laravel is running** on port 8000

---

## More Information

---
