# Day 8 – Express.js Error Handling & Request Validation

## 🎯 Learning Objectives

Today I learned how to handle errors and validate incoming requests in Express.js.

Topics covered:

1. What is Error Handling?
2. Why Do We Need Error Handling?
3. Types of Errors in Express.js
4. try...catch in Express.js
5. Centralized Error-Handling Middleware
6. Understanding next(error)
7. Request Validation
8. Handling Invalid Request Data
9. Async Error Handling
10. Mini Project – User Registration API

---

## 1. What is Error Handling?

Error handling means identifying errors in an application and responding properly instead of allowing unexpected behavior.

Example:

```js
if (!user) {
  return res.status(404).json({
    success: false,
    message: 'User not found'
  });
}
```

**Benefits:**
- Prevents unexpected application behavior.
- Returns meaningful error messages.
- Improves API reliability.
- Helps developers debug problems.

## 2. Why Do We Need Error Handling?

Without error handling, an application may crash or return unexpected responses.

Example:

```js
const user = undefined;

console.log(user.name);
```

This causes a TypeError because we are trying to access a property of undefined.

Correct approach:

```js
if (!user) {
  return res.status(404).json({
    success: false,
    message: 'User not found'
  });
}
```

**Benefits:**
- Better user experience.
- Easier debugging.
- Improved application reliability.
- Better security.

## 3. Types of Errors in Express.js

| Error Type | Example | Handling |
|---|---|---|
| Operational Error | User not found | 404 |
| Programmer Error | Accessing undefined property | Fix the bug |
| System Error | Database connection failure | Appropriate 5xx response |

## 4. try...catch in Express.js

`try...catch` is used to catch errors and handle them without leaving them unhandled.

Example:

```js
app.get('/users/:id', (req, res) => {
  try {
    const user = users.find(
      (u) => u.id === Number(req.params.id)
    );

    if (!user) {
      return res.status(404).json({
        success: false,
        message: 'User not found'
      });
    }

    res.status(200).json({
      success: true,
      data: user
    });

  } catch (error) {
    res.status(500).json({
      success: false,
      message: 'Internal Server Error'
    });
  }
});
```

## 5. Centralized Error-Handling Middleware

Centralized error handling allows us to handle errors from different routes in one place.

Example:

```js
const errorHandler = (err, req, res, next) => {
  console.error(err.stack);

  res.status(err.statusCode || 500).json({
    success: false,
    message: err.message || 'Internal Server Error'
  });
};

export default errorHandler;
```

Important points:

- Error middleware has four parameters.
- It must be registered after routes.
- It handles errors passed through next(error).

## 6. Understanding next(error)

There are two important ways to use next().

| next() | next(error) |
|---|---|
| Continues normal middleware flow | Passes control to error middleware |
| Used for normal execution | Used when an error occurs |

Example:

```js
app.get('/users', (req, res, next) => {
  const error = new Error('Unable to fetch users');
  error.statusCode = 500;

  next(error);
});
```

## 7. Request Validation

Request validation means checking whether incoming client data is correct before processing it.

Example:

```js
app.post('/users', (req, res) => {
  const { name, email, password } = req.body;

  if (!name || !email || !password) {
    return res.status(400).json({
      success: false,
      message: 'All fields are required'
    });
  }

  if (!email.includes('@')) {
    return res.status(400).json({
      success: false,
      message: 'Invalid email address'
    });
  }

  if (password.length < 6) {
    return res.status(400).json({
      success: false,
      message: 'Password must be at least 6 characters'
    });
  }

  res.status(201).json({
    success: true,
    message: 'User registered successfully'
  });
});
```

## 8. Handling Invalid Request Data

We can collect multiple validation errors in an array.

Example:

```js
const errors = [];

if (!name || name.trim() === '') {
  errors.push('Name is required');
}

if (!email || !email.includes('@')) {
  errors.push('Valid email is required');
}

if (!Number.isInteger(age) || age <= 0) {
  errors.push('Age must be a positive integer');
}

if (errors.length > 0) {
  return res.status(400).json({
    success: false,
    errors
  });
}
```

Important JavaScript methods:

| Method | Purpose |
|---|---|
| trim() | Removes surrounding whitespace |
| includes() | Checks whether a string contains a value |
| Number.isInteger() | Checks whether a value is an integer |
| push() | Adds an item to an array |
| length | Returns the number of array elements |

## 9. Async Error Handling

Async/await is commonly used when working with MongoDB and other asynchronous operations.

Example:

```js
app.get('/users', async (req, res, next) => {
  try {
    const users = await User.find();

    res.status(200).json({
      success: true,
      data: users
    });

  } catch (error) {
    next(error);
  }
});
```

**Express 4 vs Express 5**

- Express 4: Forward rejected async errors using next(error) or an async wrapper.
- Express 5: Automatically forwards rejected route-handler Promises to error middleware.

---

# 10. Mini Project – User Registration API

## Project Structure

```text
day-8/
│
├── app.js
├── routes/
│   └── userRoutes.js
├── controllers/
│   └── userController.js
├── middleware/
│   └── errorHandler.js
└── package.json
```

## Step 1: app.js

```js
import express from 'express';

import userRoutes from './routes/userRoutes.js';
import errorHandler from './middleware/errorHandler.js';

const app = express();

app.use(express.json());

// User routes
app.use('/api/users', userRoutes);

// Home route
app.get('/', (req, res) => {
  res.send('Day 8 API is running successfully!');
});

// 404 middleware
app.use((req, res, next) => {
  const error = new Error('Route not found');
  error.statusCode = 404;

  next(error);
});

// Centralized error handler
app.use(errorHandler);

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

## Step 2: routes/userRoutes.js

```js
import express from 'express';

import {
  registerUser,
  getUsers
} from '../controllers/userController.js';

const router = express.Router();

router.post('/register', registerUser);

router.get('/', getUsers);

export default router;
```

## Step 3: controllers/userController.js

```js
let users = [];

export const registerUser = async (req, res, next) => {
  try {
    const { name, email, password } = req.body;

    const errors = [];

    // Name validation
    if (!name || name.trim() === '') {
      errors.push('Name is required');
    }

    // Email validation
    if (!email || !email.includes('@')) {
      errors.push('Valid email is required');
    }

    // Password validation
    if (!password || password.length < 6) {
      errors.push('Password must be at least 6 characters');
    }

    // Return validation errors
    if (errors.length > 0) {
      const error = new Error('Validation failed');
      error.statusCode = 400;
      error.errors = errors;

      throw error;
    }

    // Check duplicate email
    const existingUser = users.find(
      (user) => user.email === email
    );

    if (existingUser) {
      const error = new Error('Email already registered');
      error.statusCode = 409;

      throw error;
    }

    // Create new user
    const newUser = {
      id: users.length + 1,
      name,
      email,
      password
    };

    users.push(newUser);

    res.status(201).json({
      success: true,
      message: 'User registered successfully',
      data: {
        id: newUser.id,
        name: newUser.name,
        email: newUser.email
      }
    });

  } catch (error) {
    next(error);
  }
};

// Get all users
export const getUsers = async (req, res, next) => {
  try {
    res.status(200).json({
      success: true,
      data: users.map(({ password, ...user }) => user)
    });

  } catch (error) {
    next(error);
  }
};
```

## Step 4: middleware/errorHandler.js

```js
const errorHandler = (err, req, res, next) => {

  // Log unexpected server errors
  if (err.statusCode >= 500 || !err.statusCode) {
    console.error('Server Error:', err.stack);
  }

  res.status(err.statusCode || 500).json({
    success: false,
    message: err.message || 'Internal Server Error',
    errors: err.errors || undefined
  });
};

export default errorHandler;
```

---

## Postman Testing

### Test 1: Register User

**Method:** POST

**URL:** `http://localhost:3000/api/users/register`

Body → raw → JSON:

```json
{
  "name": "Rahul",
  "email": "rahul@gmail.com",
  "password": "123456"
}
```

Expected status: `201 Created`

### Test 2: Invalid Registration

**Method:** POST

**URL:** `http://localhost:3000/api/users/register`

```json
{
  "name": "",
  "email": "abc",
  "password": "123"
}
```

Expected status: `400 Bad Request`

### Test 3: Duplicate Email

Register the same email twice.

Expected status: `409 Conflict`

### Test 4: Get All Users

**Method:** GET

**URL:** `http://localhost:3000/api/users`

Expected status: `200 OK`

### Test 5: Invalid Route

**Method:** GET

**URL:** `http://localhost:3000/unknown`

Expected status: `404 Not Found`

### Test 6: Home Route

**Method:** GET

**URL:** `http://localhost:3000/`

Expected response:

```text
Day 8 API is running successfully!
```

---

## Important HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

---

## Day 8 Interview Questions

1. What is error handling in Express.js?
2. Why do we need error handling?
3. What are operational errors?
4. What is the difference between operational and programmer errors?
5. What is try...catch?
6. What is centralized error handling?
7. How many parameters does error-handling middleware have?
8. What is the difference between next() and next(error)?
9. What is request validation?
10. Why should we validate data on the server?
11. What is the difference between HTTP 400, 404 and 500?
12. How do we handle asynchronous errors in Express?
13. What is the difference between Express 4 and Express 5 async error handling?
14. Why should passwords never be stored as plain text?

---

## Important Notes for Real MERN Applications

This mini project uses an in-memory array to practice Express concepts.

In a production MERN application:

- Store users in MongoDB using Mongoose.
- Hash passwords using bcrypt.
- Validate email and password using a validation library.
- Never return passwords in API responses.
- Use environment variables for sensitive configuration.
- Use centralized error handling.
- Add authentication using JWT when appropriate.

---

## Day 8 Completion Checklist

- [x] Error Handling
- [x] Importance of Error Handling
- [x] Types of Errors
- [x] try...catch
- [x] Centralized Error Middleware
- [x] next(error)
- [x] Request Validation
- [x] Invalid Request Handling
- [x] Async Error Handling
- [x] User Registration API Mini Project
- [x] Postman Testing

---

## Course Progress

| Day | Topic | Status |
|---|---|---|
| Day 1–3 | Node.js Fundamentals | Completed |
| Day 4 | Express.js Fundamentals | Completed |
| Day 5 | Express Middleware | Completed |
| Day 6 | Router, Controllers & MVC | Completed |
| Day 7 | REST API & CRUD | Completed |
| Day 8 | Error Handling & Validation | Completed |
| Day 9 | MongoDB Fundamentals | Next |

**Progress: 8 / 45 Days Completed**

### My Day 8 Learning Summary

Today I learned how to handle errors in Express.js, validate incoming request data, use try...catch, forward errors with next(error), and create centralized error-handling middleware.

I also built a User Registration API with validation, duplicate email checking, and Postman testing.
