# Day 04 — Express.js Fundamentals

## 1. What is Express.js?

Express.js is a lightweight and flexible web framework built on top of Node.js.

It simplifies backend development by providing:
- Easy routing
- Middleware support
- Request and response handling
- REST API development

### Node.js HTTP vs Express.js

**Node.js HTTP:**
```js
import http from 'node:http';

const server = http.createServer((req, res) => {
    res.end('Hello Backend');
});

server.listen(3000);
```

**Express.js:**
```js
import express from 'express';

const app = express();

app.get('/', (req, res) => {
    res.send('Hello Backend');
});

app.listen(3000);
```

---

## 2. Why Do We Use Express.js?

Express makes backend development easier.

Main advantages:

1. Easy routing
2. Middleware support
3. Easy request handling
4. Convenient response methods
5. REST API development

Example:

```js
app.get('/users', (req, res) => {
    res.send('All users');
});
```

---

## 3. Installing Express.js

Create a project:

```bash
mkdir express-practice
cd express-practice
npm init -y
npm install express
```

Add the following to `package.json` for ES Modules:

```json
{
  "type": "module"
}
```

Create an `app.js` file.

Project structure:

```text
express-practice/
│
├── node_modules/
├── package.json
├── package-lock.json
└── app.js
```

---

## 4. Creating Your First Express Server

```js
import express from 'express';

const app = express();

app.get('/', (req, res) => {
    res.send('Welcome to my MERN Backend');
});

app.listen(3000, () => {
    console.log('Server started successfully');
});
```

Run the server:

```bash
node app.js
```

Open:

```text
http://localhost:3000
```

---

## 5. Understanding app.listen()

`app.listen()` starts the Express server and makes it listen for incoming HTTP requests on a specified port.

Example:

```js
app.listen(5000, () => {
    console.log('Server started successfully');
});
```

Important points:

- `5000` is the port number.
- The callback executes when the server starts listening.
- `EADDRINUSE` occurs when the requested port is already in use.

---

## 6. Express Routing

Routing determines how the server responds to a particular URL and HTTP method.

### Common Express routing methods

```js
app.get('/users', (req, res) => {});
app.post('/users', (req, res) => {});
app.put('/users/:id', (req, res) => {});
app.patch('/users/:id', (req, res) => {});
app.delete('/users/:id', (req, res) => {});
```

Both the HTTP method and URL must match the route.

### Custom 404 handler

```js
app.use((req, res) => {
    res.status(404).send('Route Not Found');
});
```

The 404 handler should be placed after the application's routes.

---

## 7. Handling GET and POST Requests

### GET Request

Used to retrieve data.

```js
app.get('/users', (req, res) => {
    res.send('All users retrieved successfully');
});
```

### POST Request

Used to submit data, commonly to create a new resource.

```js
app.post('/users', (req, res) => {
    res.send('New user created successfully');
});
```

### Difference between GET and POST

| GET | POST |
|---|---|
| Retrieves data | Submits data |
| Usually no request body | Commonly has a request body |
| Data often passed through URL/query | Data commonly passed through body |

---

## 8. Understanding req and res in Express

### req — Request Object

Contains information about the incoming request.

Important properties:

- `req.url` — Requested URL
- `req.method` — HTTP method
- `req.params` — URL parameters
- `req.query` — Query parameters
- `req.body` — Request body
- `req.headers` — Request headers

### req.params example

```js
app.get('/users/:id', (req, res) => {
    console.log(req.params.id);
});
```

URL:

```text
http://localhost:3000/users/101
```

Output:

```text
101
```

Note: `req.params.id` is a string.

### req.query example

```js
app.get('/search', (req, res) => {
    console.log(req.query.name);
});
```

URL:

```text
http://localhost:3000/search?name=Rahul
```

Output:

```text
Rahul
```

### req.body example

To read incoming JSON data, use:

```js
app.use(express.json());
```

Then:

```js
app.post('/users', (req, res) => {
    console.log(req.body);
});
```

---

## 9. res.send() vs res.json()

### res.send()

Used to send different types of responses, such as text, HTML, buffers, and JSON-compatible data.

```js
res.send('Welcome to Backend');
```

### res.json()

Used specifically to send JSON responses.

```js
res.json({
    success: true,
    message: 'Data retrieved successfully'
});
```

### Setting HTTP Status Codes

```js
res.status(201).json({
    success: true,
    message: 'User created successfully'
});
```

Important methods:

- `res.send()` — Sends a response.
- `res.json()` — Sends a JSON response.
- `res.status()` — Sets the HTTP status code.
- `res.end()` — Ends the response.

---

## 10. Mini Express Server

### Complete Code

File: `app.js`

```js
import express from 'express';

const app = express();

app.use(express.json());

// Temporary data
const users = [
    {
        id: 1,
        name: 'Krishnendu',
        email: 'krishnendu@gmail.com'
    },
    {
        id: 2,
        name: 'Arup',
        email: 'arup@gmail.com'
    }
];

const products = [
    {
        id: 1,
        name: 'Laptop'
    },
    {
        id: 2,
        name: 'Mobile'
    },
    {
        id: 3,
        name: 'Smart Watch'
    }
];

// Welcome message
app.get('/', (req, res) => {
    res.send('Welcome to MERN Backend');
});

// Get all users
app.get('/users', (req, res) => {
    res.status(200).json({
        success: true,
        users
    });
});

// Get user by ID
app.get('/users/:id', (req, res) => {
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
        user
    });
});

// Create user
app.post('/users', (req, res) => {
    const { name, email } = req.body;

    if (!name || !email) {
        return res.status(400).json({
            success: false,
            message: 'Name and email are required'
        });
    }

    const newUser = {
        id: users.length + 1,
        name,
        email
    };

    users.push(newUser);

    res.status(201).json({
        success: true,
        message: 'User created successfully',
        user: newUser
    });
});

// Get all products
app.get('/products', (req, res) => {
    res.status(200).json({
        success: true,
        products
    });
});

// 404 handler
app.use((req, res) => {
    res.status(404).json({
        success: false,
        message: 'Route Not Found'
    });
});

// Start server
app.listen(3000, () => {
    console.log('Server started successfully on port 3000');
});
```

### Important Notes

- `express.json()` parses incoming JSON request bodies.
- `users.find()` searches for a user by ID.
- `Number(req.params.id)` converts the URL parameter into a number.
- `users.push()` adds a new user to the array.
- `res.status(201)` indicates successful resource creation.
- `return` prevents sending another response after an error.
- The 404 handler handles unmatched routes.

**Important:** Users and products are stored in temporary JavaScript arrays. Data disappears when the server restarts. MongoDB will be used for permanent storage in later lessons.

---

## Interview Questions — Day 04

1. What is Express.js?
2. Why do we use Express.js?
3. Is Express.js built on Node.js?
4. What is routing in Express.js?
5. What is the purpose of `app.listen()`?
6. What is middleware?
7. What is the difference between GET and POST?
8. What is the difference between `req.params` and `req.query`?
9. What is the purpose of `express.json()`?
10. What is the difference between `res.send()` and `res.json()`?
11. What does `res.status(201)` mean?
12. How do you handle a 404 error in Express?
13. What is the purpose of `req.body`?
14. Why do we use `return` after sending an error response?

---

## Day 04 — Key Learning Summary

By completing Day 04, I learned:

- Express.js fundamentals
- Installing and configuring Express
- Creating an Express server
- Understanding `app.listen()`
- Express routing
- Handling GET and POST requests
- Understanding request and response objects
- Using `req.params`, `req.query`, and `req.body`
- Sending responses using `res.send()` and `res.json()`
- Building a mini Express server with CRUD-related routes

**Next Day:** Day 05 — Express Middleware Fundamentals
