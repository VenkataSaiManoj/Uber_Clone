# 🚖 Ride Sharing API

This repository provides a backend service for a ride-sharing platform.  
It includes authentication, ride fare calculation, and session management for **Users** and **Captains**.

---

## 📑 Table of Contents
- [Features](#features)
- [Authentication](#authentication)
- [API Endpoints](#api-endpoints)
  - [User Routes](#user-routes)
    - [Register User](#post-usersregister)
    - [Login User](#post-userslogin)
    - [Get User Profile](#get-usersprofile)
    - [Logout User](#get-userslogout)
  - [Captain Routes](#captain-routes)
    - [Register Captain](#post-captainsregister)
    - [Login Captain](#post-captainlogin)
    - [Get Captain Profile](#get-captainprofile)
    - [Logout Captain](#get-captainlogout)
  - [Ride Routes](#ride-routes)
    - [Get Fare Estimate](#get-rideget-fare)
- [Validation Rules](#validation-rules)
- [Error Handling](#error-handling)

---

## ✨ Features
- Secure **User** and **Captain** authentication (JWT + bcrypt).
- Role-based session handling.
- Profile retrieval and logout with token blacklisting.
- Ride fare estimation powered by Google Maps Distance Matrix API.
- Supports **car** and **motorcycle** vehicle types.

---

## 🔑 Authentication
- JWT token required for protected routes.
- Token can be passed via:
  - **Authorization Header** → `Bearer <token>`
  - **Cookie** → `token`
- Tokens are blacklisted on logout.

---

## 📌 API Endpoints

---

### 👤 User Routes

#### **POST /users/register**
Register a new user.

**Request Body**
```json
{
  "fullname": { "firstname": "John", "lastname": "Doe" },
  "email": "john.doe@example.com",
  "password": "password123"
}
```

**Success Response (201)**
```json
{
  "token": "your-auth-token",
  "user": {
    "_id": "user-id",
    "fullname": { "firstname": "John", "lastname": "Doe" },
    "email": "john.doe@example.com"
  }
}
```

---

#### **POST /users/login**
Authenticate existing user.

**Request Body**
```json
{
  "email": "john@example.com",
  "password": "secret123"
}
```

**Success Response (200)**
```json
{
  "token": "jwt-token",
  "user": {
    "_id": "65f1a2...",
    "fullname": { "firstname": "John", "lastname": "Doe" },
    "email": "john@example.com"
  }
}
```

---

#### **GET /users/profile**
Get authenticated user profile.

**Success Response (200)**
```json
{
  "_id": "user-id",
  "fullname": { "firstname": "John", "lastname": "Doe" },
  "email": "john.doe@example.com"
}
```

---

#### **GET /users/logout**
Logout user and blacklist token.

**Success Response (200)**
```json
{ "message": "Logout successfully" }
```

---

### 🚖 Captain Routes

#### **POST /captains/register**
Register a new captain with vehicle details.

**Request Body**
```json
{
  "fullname": { "firstname": "Alice", "lastname": "Smith" },
  "email": "alice@example.com",
  "password": "securePass",
  "vehicle": {
    "color": "Black",
    "plate": "ABC1234",
    "capacity": 4,
    "vehicleType": "car"
  }
}
```

**Success Response (201)**
```json
{
  "token": "jwt-token",
  "captain": {
    "_id": "captain-id",
    "fullname": { "firstname": "Alice", "lastname": "Smith" },
    "email": "alice@example.com",
    "vehicle": {
      "color": "Black",
      "plate": "ABC1234",
      "capacity": 4,
      "vehicleType": "car"
    }
  }
}
```

---

#### **POST /captain/login**
Login a captain.

**Request Body**
```json
{
  "email": "alice@example.com",
  "password": "securePass"
}
```

---

#### **GET /captain/profile**
Retrieve captain profile.

**Success Response (200)**
```json
{
  "_id": "captain-id",
  "fullname": { "firstname": "Alice", "lastname": "Smith" },
  "email": "alice@example.com",
  "vehicle": { "color": "Black", "plate": "ABC1234", "capacity": 4, "vehicleType": "car" }
}
```

---

#### **GET /captain/logout**
Logout captain and blacklist token.

**Success Response (200)**
```json
{ "message": "Logout successfully" }
```

---

### 🚕 Ride Routes

#### **GET /ride/get-fare**
Calculate estimated fare.

**Query Params**
- `pickup` (string, min 3 chars)  
- `destination` (string, min 3 chars)

**Success Response (200)**
```json
{
  "car": 12.5,
  "motorcycle": 8.3
}
```

---

## ✅ Validation Rules
- **Email**: must be valid format.  
- **Password**: min 6 characters.  
- **Name fields**: min 3 characters.  
- **Vehicle**:
  - `color`: min 3 chars
  - `plate`: min 3 chars
  - `capacity`: ≥1
  - `vehicleType`: `car` | `motorcycle`

---

## ❌ Error Handling

**400 Bad Request**
```json
{
  "errors": [
    { "msg": "Invalid Email", "param": "email", "location": "body" }
  ]
}
```

**401 Unauthorized**
```json
{ "message": "Unauthorized" }
```

**500 Internal Server Error**
```json
{ "message": "Internal server error" }
```

---

## 🛠️ Tech Stack
- **Backend**: Node.js, Express  
- **Auth**: JWT, bcrypt  
- **DB**: MongoDB  
- **CI/CD**: Docker, GitHub Actions  
- **Maps API**: Google Distance Matrix  

---

## 🚀 Getting Started

```bash
# Clone repo
git clone https://github.com/your-username/ridesharing-api.git

# Install dependencies
npm install

# Run dev server
npm run dev
```
