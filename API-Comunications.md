# API Documentation - Risaralda EcoTourism

---

## Base URL

### Development
http://localhost:8000/api

### Production
https://sgallevo.dev/

---

## Authentication

The API uses **Laravel Sanctum** for token-based authentication via Bearer tokens.

### Required Headers for Protected Routes

```http
Authorization: Bearer {token}
Accept: application/json
Content-Type: application/json
```

---

## Public Endpoints
- Auth
- Places
- Categories
- Contacts

### 1. User Registration

**POST** `/api/register`

**Request Body:**

```json
{
  "name": "user123",
  "email": "user@example.com",
  "password": "password123",
  "password_confirmation": "password123"
}
```

**Successful Response (201):**

```json
{
  "message": "User successfully registered",
  "user": {
    "id": 1,
    "name": "user123",
    "email": "user@example.com",
    "registration_date": "2025-01-01T00:00:00.000000Z",
    "is_admin": false
  },
  "token": "1|xxxxxxxxxxxx",
  "token_type": "Bearer",
  "expires_in": 2592000
}
```

---

### 2. Login

**POST** `/api/login`

**Request Body (username):**

```json
{
  "name": "user123",
  "password": "password123"
}
```

**OR (email):**

```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Successful Response (200):**

```json
{
  "message": "Login successful",
  "user": { ... },
  "token": "1|xxxxxxxxxxxx",
  "token_type": "Bearer",
  "expires_in": 2592000
}
```

---

### 3. Get All Places

**GET** `/api/places`

**Query Parameters:**

* `category_id` (optional): Filter by category
* `search` (optional): Search by name or description

**Response:**

```json
[
  {
    "id": 1,
    "name": "Natural Park",
    "description": "...",
    "location": "...",
    "image": "...",
    "average_rating": 4.5,
    "reviews_count": 10,
    "categories": [...]
  }
]
```

---

### 4. Get Single Place

**GET** `/api/places/{id}`

**Response:**

```json
{
  "place": { ... },
  "average_rating": 4.5,
  "reviews_count": 10
}
```

---

### 5. Get All Categories

**GET** `/api/categories`

### 6. Get Category by ID

**GET** `/api/categories/{id}`

### 7. Get Reviews for a Place

**GET** `/api/places/{placeId}/reviews`

---

### 8. Send Message

**POST** `/api/messages`

**Request Body:**

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "subject": "Inquiry",
  "message": "Contact message"
}
```

---

### 9. Submit Contact Form

**POST** `/api/contacts`

**Request Body:**

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "3001234567",
  "message": "Full contact message"
}
```

**Successful Response (201):**

```json
{
  "message": "Message sent successfully. We will contact you shortly.",
  "data": {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "3001234567",
    "created_at": "2025-12-16T04:17:11.000000Z"
  }
}
```

**Note:** If the user is authenticated, their `user_id` will be stored automatically.

---

## Protected Endpoints (Token Required)
- Auth
- Profile
- Reservations
- Reviews
- Favorites

### Authentication

#### Verify Token

**GET** `/api/verify-token`

#### Get Current User

**GET** `/api/user`

#### Logout

**POST** `/api/logout`

#### Logout All Sessions

**POST** `/api/logout-all`

---

### User Profile

#### Get Profile

**GET** `/api/profile`

#### Update Profile

**PUT** `/api/profile`

```json
{
  "name": "new_name",
  "email": "new@email.com"
}
```

#### Change Password

**PUT** `/api/profile/password`

```json
{
  "current_password": "current_password",
  "new_password": "new_password",
  "new_password_confirmation": "new_password"
}
```

---

### Reservations

#### Get My Reservations

**GET** `/api/reservations/my`

#### Get All Reservations (Admin)

**GET** `/api/reservations`

#### Create Reservation

**POST** `/api/reservations`

```json
{
  "place_id": 1,
  "visit_date": "2025-12-25",
  "visit_time": "14:00",
  "people": 2,
  "contact_phone": "3001234567",
  "comments": "Additional comments",
  "total_price": 50000
}
```

#### Get Reservation

**GET** `/api/reservations/{id}`

#### Update Reservation

**PUT** `/api/reservations/{id}`

#### Delete Reservation

**DELETE** `/api/reservations/{id}`

---

### Reviews

#### Create Review

**POST** `/api/reviews`

```json
{
  "place_id": 1,
  "rating": 5,
  "comment": "Excellent place"
}
```

#### Delete Review

**DELETE** `/api/reviews/{id}`

---

### Favorites

#### Get Favorites

**GET** `/api/favorites`

#### Add to Favorites

**POST** `/api/favorites`

```json
{
  "place_id": 1
}
```

#### Remove from Favorites

**DELETE** `/api/favorites/{placeId}`

---

### Contacts (Admin)

#### Get All Contacts

**GET** `/api/contacts`

#### Get Contact by ID

**GET** `/api/contacts/{id}`

**Response Example:**

```json
[
  {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "3001234567",
    "message": "Full message...",
    "user_id": null,
    "created_at": "2025-12-16T04:17:11.000000Z",
    "user": null
  }
]
```

---

### Places (Admin)

#### Create Place

**POST** `/api/places`

```json
{
  "name": "New Place",
  "description": "...",
  "location": "...",
  "image": "...",
  "categories": [1, 2]
}
```

#### Update Place

**PUT** `/api/places/{id}`

#### Delete Place

**DELETE** `/api/places/{id}`

---

### Categories (Admin)

#### Create Category

**POST** `/api/categories`

```json
{
  "name": "Adventure",
  "description": "...",
  "icon": "🏔️"
}
```

#### Update Category

**PUT** `/api/categories/{id}`

#### Delete Category

**DELETE** `/api/categories/{id}`

---

### Payments (Draft)

#### Get Payments

**GET** `/api/payments`

#### Create Payment

**POST** `/api/payments`

```json
{
  "reservation_id": 1,
  "amount": 50000,
  "payment_method": "transfer"
}
```

---

## HTTP Status Codes

* `200` → Success
* `201` → Created
* `401` → Unauthorized
* `403` → Forbidden
* `404` → Not Found
* `422` → Validation Error
* `500` → Server Error

---

## Validation Errors

```json
{
  "message": "The provided data is invalid.",
  "errors": {
    "field": ["Error message"]
  }
}
```

---

## Important Notes

1. Tokens expire after **30 days**
2. Admin routes require `is_admin: true`
3. Dates must use **ISO 8601 format** (`YYYY-MM-DD`)
4. Time must use **24-hour format** (`HH:mm`)
5. Payment system is a **draft** and not fully implemented

---
