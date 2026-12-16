# Day 6 – Express Router, Controllers & MVC Architecture

## 📚 Topics Covered

Today I learned how to organize an Express.js backend project using Express Router, Controllers, and MVC architecture.

### 1. Express Router

- Express Router helps organize routes into separate files.
- It makes the application cleaner and easier to maintain.
- Created using `express.Router()`.

Example:

```js
import express from 'express';

const router = express.Router();

router.get('/', (req, res) => {
  res.send('Users Page');
});

export default router;
```

### 2. Why Do We Use Express Router?

Without Express Router, all API routes would be written inside `app.js`.

Using Express Router:
- Keeps routes organized.
- Makes code reusable and maintainable.
- Separates user, product, order, and authentication routes.

### 3. Creating Separate Route Files

Example folder structure:

```text
backend/
├── app.js
└── routes/
    ├── userRoutes.js
    └── productRoutes.js
```

Mounting routes in `app.js`:

```js
app.use('/api/users', userRoutes);
app.use('/api/products', productRoutes);
```

### 4. Controllers

A Controller contains the logic for handling incoming requests and sending responses.

Example:

```js
export const getUsers = (req, res) => {
  res.status(200).json({
    success: true,
    message: 'All Users'
  });
};
```

### 5. Routes vs Controllers

| Routes | Controllers |
|---|---|
| Define API endpoints | Handle request logic |
| Connect URLs to functions | Process requests and responses |
| Use `router.get()` and `router.post()` | Use `req` and `res` |

Request flow:

```text
Client
  ↓
app.js
  ↓
Routes
  ↓
Controllers
  ↓
Response
```

### 6. Separating Controllers

Example folder structure:

```text
backend/
├── app.js
├── routes/
│   ├── userRoutes.js
│   └── productRoutes.js
└── controllers/
    ├── userController.js
    └── productController.js
```

### 7. Import and Export in Express

**Named Export:**

```js
export const getUsers = (req, res) => {
  res.send('All Users');
};
```

Import:

```js
import { getUsers } from './userController.js';
```

**Default Export:**

```js
const getProducts = (req, res) => {
  res.send('All Products');
};

export default getProducts;
```

Import:

```js
import getProducts from './productController.js';
```

### 8. MVC Architecture

MVC stands for:

- **Model:** Handles data and database operations.
- **View:** Handles the user interface.
- **Controller:** Handles request logic.

In a MERN backend API, React usually acts as the frontend View and receives JSON responses from Express.

Request flow:

```text
Client (React)
      ↓
    Routes
      ↓
  Controller
      ↓
    Model
      ↓
   Database
```

---

## 🛠️ Day 6 Practical Project – User Management API

### Project Description

Built a simple User Management API using Express.js, Router, and Controllers.

### Folder Structure

```text
backend/
├── app.js
├── routes/
│   ├── userRoutes.js
│   └── productRoutes.js
└── controllers/
    ├── userController.js
    └── productController.js
```

### API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/users` | Get all users |
| GET | `/api/users/:id` | Get a single user |
| POST | `/api/users` | Create a new user |
| GET | `/api/products` | Get all products |

### Technologies Used

- Node.js
- Express.js
- JavaScript ES Modules
- REST API

### Key Learnings

- Created separate Express Router files.
- Connected routes with controllers.
- Used named and default exports.
- Used `req.params` to access route parameters.
- Used `req.body` to receive request data.
- Used HTTP status codes such as 200, 201, and 404.
- Learned how MVC architecture organizes backend applications.

---

## 🎯 Day 6 Interview Questions

1. What is Express Router?
2. Why do we use Express Router?
3. What is a Controller?
4. What is the difference between Routes and Controllers?
5. What is the difference between Named Export and Default Export?
6. What is MVC architecture?
7. What is the responsibility of a Model?
8. What is the responsibility of a Controller?
9. How do you access route parameters using `req.params`?
10. Why should we separate routes and controllers?

---

## 📈 Learning Progress

- [x] Day 1 – Node.js Fundamentals
- [x] Day 2 – Node.js Core Modules
- [x] Day 3 – HTTP Module
- [x] Day 4 – Express.js Fundamentals
- [x] Day 5 – Express Middleware
- [x] Day 6 – Express Router, Controllers & MVC
- [ ] Day 7 – REST API & CRUD Operations

**Roadmap Progress: 6 / 45 Days Completed**

Next Goal: Learn REST API principles and CRUD operations.

