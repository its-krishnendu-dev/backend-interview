# Day 5 – Express.js Middleware

## 1. What is Middleware?

Middleware is a function that executes during the Express request-response cycle.

It can:
- Execute code.
- Modify request and response objects.
- End the request-response cycle.
- Call `next()` to pass control to the next middleware.

## 2. Middleware Flow

Request → Middleware → Route Handler → Response

If middleware neither sends a response nor calls `next()`, the request remains pending.

## 3. Understanding next()

`next()` passes control to the next middleware or route handler.

```js
const logger = (req, res, next) => {
  console.log(req.method, req.url);
  next();
};
```

## 4. Application-Level Middleware

Application-level middleware is registered using `app.use()`.

```js
app.use((req, res, next) => {
  console.log('Application Middleware');
  next();
});
```

## 5. Router-Level Middleware

Router-level middleware is attached to an Express Router instance.

```js
const router = express.Router();

router.use((req, res, next) => {
  console.log('Router Middleware');
  next();
});
```

## 6. Built-in Middleware

| Middleware | Purpose |
|---|---|
| `express.json()` | Parses incoming JSON request bodies |
| `express.urlencoded()` | Parses URL-encoded form data |
| `express.static()` | Serves static files |

Example:

```js
app.use(express.json());
```

## 7. Third-Party Middleware

Third-party middleware is created by external developers.

Example: Morgan

Install:

```bash
npm install morgan
```

Use:

```js
import morgan from 'morgan';

app.use(morgan('dev'));
```

Morgan logs HTTP request information.

## 8. Custom Middleware

Custom middleware is middleware that we create ourselves.

```js
const logger = (req, res, next) => {
  console.log(`${req.method} ${req.url}`);
  next();
};

app.use(logger);
```

## 9. Error-Handling Middleware

Error-handling middleware handles errors in Express.

It must have four parameters:

```js
const errorHandle = (err, req, res, next) => {
  res.status(500).json({
    success: false,
    message: 'Internal Server Error'
  });
};

app.use(errorHandle);
```

Use `next(error)` to forward an error to error-handling middleware.

## 10. Authentication Middleware

Authentication middleware checks whether a user is logged in.

```js
const checkAuth = (req, res, next) => {
  const isLoggedIn = true;

  if (!isLoggedIn) {
    return res.status(401).json({
      message: 'Please Login First'
    });
  }

  next();
};
```

Protect routes:

```js
app.get('/profile', checkAuth, (req, res) => {
  res.json({
    message: 'Welcome To Your Profile'
  });
});
```

## 11. HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

---

# 12. Day 5 Practice Project – Express Middleware Application

**Project Name:** User Management API with Middleware

### Project Objective

Build a small Express application that uses different types of middleware to manage user requests, protect routes, log requests, and handle errors.

### Requirements

**Task 1: Express Server Setup**
- Import Express.
- Create an Express application.
- Start the server on port 3000.

**Task 2: Built-in Middleware**
- Use `express.json()`.
- Make sure incoming JSON data can be accessed using `req.body`.

**Task 3: Custom Logger Middleware**
- Create a custom logger middleware.
- Log the HTTP method and URL of every incoming request.
- Use `next()` to continue.

**Task 4: Authentication Middleware**
- Create `checkAuth` middleware.
- Check whether a user is logged in.
- If not logged in, return status 401.
- If logged in, call `next()`.

**Task 5: Protected Profile Route**
- Create `GET /profile`.
- Apply `checkAuth` middleware.
- Return a welcome message if authenticated.

**Task 6: Create User Route**
- Create `POST /users`.
- Accept `name` and `email` from `req.body`.
- Return status 201 with the received user information.

**Task 7: 404 Middleware**
- Handle requests to undefined routes.
- Return status 404.
- Send a message: `Route Not Found`.

**Task 8: Error-Handling Middleware**
- Create error-handling middleware with four parameters.
- Handle errors using `next(error)`.
- Return an appropriate status and error message.
- Register it after the routes and 404 error-forwarding middleware.

### API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/users` | Display users page |
| GET | `/profile` | Protected profile |
| POST | `/users` | Receive user information |
| GET | `/unknown` | Test 404 handling |

### Expected Responses

**GET /profile – Authenticated**

```json
{
  "message": "Welcome To Your Profile"
}
```

**GET /profile – Not Authenticated**

```json
{
  "message": "Please Login First"
}
```

**POST /users – Success**

```json
{
  "success": true,
  "message": "User Received Successfully",
  "name": "Krishnendu",
  "email": "krishnendu@gmail.com"
}
```

**GET /unknown – Not Found**

```json
{
  "success": false,
  "message": "Route Not Found"
}
```

### Folder Structure

```text
MERN-Backend/
└── Day-05/
    ├── app.js
    └── README.md
```

### Testing Checklist

- [ ] Server starts successfully.
- [ ] Logger prints HTTP method and URL.
- [ ] JSON request body is parsed.
- [ ] Authentication middleware works.
- [ ] Protected profile route works.
- [ ] POST `/users` receives user data.
- [ ] Unknown routes return 404.
- [ ] Error-handling middleware works.

### Learning Outcomes

After completing this project, you should understand:

1. How middleware works in Express.
2. How to create custom middleware.
3. How to use built-in middleware.
4. How to protect routes using authentication middleware.
5. How `next()` works.
6. How to handle 404 errors.
7. How to create centralized error-handling middleware.

---

## 13. Important Interview Points

1. Middleware executes during the request-response cycle.
2. `next()` passes control to the next middleware.
3. `app.use()` registers application-level middleware.
4. `express.json()` parses JSON request bodies.
5. Morgan is a third-party logging middleware.
6. Custom middleware is created by developers.
7. Error-handling middleware has four parameters.
8. Authentication middleware protects private routes.
9. Middleware execution depends on registration order.
10. A request can hang if middleware neither responds nor calls `next()`.

## Day 5 Completion

**Topic:** Express.js Middleware

**Status:** Completed

**Practice Project:** User Management API with Middleware

**Next:** Day 6 – Express Router and Controllers
