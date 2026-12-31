# Day 16 – User Authentication API

## Overview

Built a secure User Authentication API using Node.js, Express.js, MongoDB, Mongoose, bcrypt, and JWT.

The project supports user registration, login, password hashing, JWT authentication, protected routes, and role-based access control.

## Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- bcrypt
- JSON Web Token (JWT)
- Postman

## Project Structure

```text
day-16-authentication/
│
├── config/
│   └── db.js
│
├── models/
│   └── User.js
│
├── controllers/
│   └── authController.js
│
├── routes/
│   └── authRoutes.js
│
├── middleware/
│   ├── authMiddleware.js
│   └── roleMiddleware.js
│
├── .env
├── .gitignore
├── app.js
└── package.json
```

## 1. Authentication

Authentication verifies the identity of a user.

Example:

- User enters email and password.
- Backend checks the credentials.
- If valid, the user is authenticated.

## 2. Authorization

Authorization checks what an authenticated user is allowed to access.

Example:

- Normal user can view their profile.
- Admin can access admin-only routes.

## 3. User Registration

Registration creates a new user account.

Steps:

1. Receive name, email, and password.
2. Validate required fields.
3. Check whether the email already exists.
4. Hash the password using bcrypt.
5. Store the user in MongoDB.
6. Return a safe user response.

## 4. Password Hashing

Password hashing converts a plain-text password into a one-way hash before storing it.

```js
const hashedPassword = await bcrypt.hash(password, 12);
```

Compare password during login:

```js
const isMatch = await bcrypt.compare(password, user.password);
```

Important:

- Never store plain-text passwords.
- bcrypt automatically generates a salt.
- `12` represents the salt-rounds setting.
- `bcrypt.hash()` hashes passwords.
- `bcrypt.compare()` verifies passwords.

## 5. JSON Web Token (JWT)

JWT stands for JSON Web Token.

It is commonly used to authenticate users when accessing protected APIs.

Generate JWT:

```js
const token = jwt.sign({ userId: user._id }, process.env.JWT_SECRET, {
  expiresIn: "15m",
});
```

Verify JWT:

```js
const decoded = jwt.verify(token, process.env.JWT_SECRET);
```

JWT contains three parts:

```text
header.payload.signature
```

Types of tokens:

- Access Token: Used to access protected APIs.
- Refresh Token: Used to obtain a new access token after expiry.

## 6. JWT Authentication Middleware

Middleware verifies the JWT before allowing access to protected routes.

```js
const decoded = jwt.verify(token, process.env.JWT_SECRET);

req.user = decoded;

next();
```

Important:

- Missing token → 401 Unauthorized.
- Invalid token → 401 Unauthorized.
- Expired token → 401 Unauthorized.
- Valid token → Continue to the next handler.

## 7. Protected Routes

Protected routes require authentication.

Example:

```js
router.get("/profile", authenticateUser, getProfile);
```

Only authenticated users can access this route.

## 8. Role-Based Access Control (RBAC)

RBAC controls API access based on user roles.

Example roles:

| Role    | Permissions                   |
| ------- | ----------------------------- |
| User    | View profile and place orders |
| Admin   | Manage products and users     |
| Manager | Manage orders and reports     |

Example:

```js
router.delete("/:id", authenticateUser, authorizeRole("admin"), deleteProduct);
```

Only admins can delete products.

## 9. Authentication vs Authorization

| Authentication         | Authorization              |
| ---------------------- | -------------------------- |
| Verifies user identity | Checks user permissions    |
| Who are you?           | What can you access?       |
| Uses password or JWT   | Uses roles and permissions |
| Failure: 401           | Failure: 403               |

## 10. API Endpoints

Base URL:

```text
http://localhost:3000/api/auth
```

| Method | Endpoint    | Description                    |
| ------ | ----------- | ------------------------------ |
| POST   | `/register` | Register a new user            |
| POST   | `/login`    | Login user                     |
| GET    | `/profile`  | Get authenticated user profile |
| GET    | `/admin`    | Admin-only route               |

## 11. Postman Testing

### Register User

**POST** `/register`

```json
{
  "name": "Rahul",
  "email": "rahul@gmail.com",
  "password": "Rahul@123"
}
```

Expected status: `201 Created`

### Login User

**POST** `/login`

```json
{
  "email": "rahul@gmail.com",
  "password": "Rahul@123"
}
```

Expected status: `200 OK`

Copy the JWT token from the response.

### Get User Profile

**GET** `/profile`

Postman Authorization:

```text
Type: Bearer Token
Token: Paste your JWT
```

Expected status: `200 OK`

### Admin Route

**GET** `/admin`

- Admin user: `200 OK`
- Normal user: `403 Forbidden`
- Missing or invalid token: `401 Unauthorized`

## 12. HTTP Status Codes

| Status | Meaning               |
| ------ | --------------------- |
| 200    | OK                    |
| 201    | Created               |
| 400    | Bad Request           |
| 401    | Unauthorized          |
| 403    | Forbidden             |
| 404    | Not Found             |
| 409    | Conflict              |
| 500    | Internal Server Error |

## 13. Environment Variables

Create a `.env` file:

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
```

Never upload `.env` to GitHub.

## 14. Important Security Practices

- Never store plain-text passwords.
- Use bcrypt for password hashing.
- Keep JWT secrets in environment variables.
- Use token expiration.
- Never expose passwords or password hashes in API responses.
- Never trust roles provided by the frontend.
- Never allow public registration to create admin accounts.
- Validate user input.
- Use HTTPS in production.

## 15. Interview Questions

1. What is authentication?
2. What is authorization?
3. What is password hashing?
4. Why do we use bcrypt?
5. What is the difference between `bcrypt.hash()` and `bcrypt.compare()`?
6. What is JWT?
7. What are the three parts of JWT?
8. What is the difference between `jwt.sign()` and `jwt.verify()`?
9. What is JWT authentication middleware?
10. What is a protected route?
11. What is RBAC?
12. What is the difference between 401 and 403?
13. Why should passwords never be stored in plain text?
14. What is the difference between access tokens and refresh tokens?
15. Why should JWT secrets be stored in environment variables?

## 16. Run the Project

Install dependencies:

```bash
npm install
```

Start the server:

```bash
node app.js
```

Expected output:

```text
MongoDB connected
Server running on port 3000
```

---

## Day 16 Summary

Today I learned:

- User Authentication
- Authorization
- User Registration Flow
- Password Hashing with bcrypt
- JSON Web Token (JWT)
- JWT Authentication Middleware
- Protected Routes
- Role-Based Access Control (RBAC)
- Authentication vs Authorization
- Building a User Authentication API

**Project:** User Authentication API with Registration, Login, JWT, Protected Routes, and RBAC.

**Day 16 Completed!** 🚀
