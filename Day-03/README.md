# Day 03 — Node.js Core: HTTP Module

## 📚 Topics Covered

1. What is HTTP?
2. Client-Server Architecture
3. HTTP Request and Response
4. HTTP Methods
5. HTTP Status Codes
6. Creating a Server using Node.js HTTP
7. Handling Routes
8. Sending JSON Responses
9. Understanding Request and Response Objects
10. Building a Mini HTTP Server

---

## 1. What is HTTP?

**HTTP (Hypertext Transfer Protocol)** is an application-layer protocol that allows clients and servers to communicate.

- Client sends an HTTP request.
- Server processes the request.
- Server sends an HTTP response.
- HTTP is stateless by default.
- HTTPS is HTTP secured using TLS.

## 2. Client-Server Architecture

Client-server architecture is a communication model where a client requests data or services from a server.

### MERN Architecture

```text
React (Frontend)
       |
       | HTTP Request
       v
Node.js + Express.js (Backend)
       |
       | Database Query
       v
MongoDB (Database)
       |
       v
Backend sends Response
       |
       v
React (Frontend)
```

**Important:** React should not directly connect to MongoDB. The backend handles database access, authentication, validation, and business logic.

## 3. HTTP Request and Response

### HTTP Request

A request is sent by the client to the server.

It contains:
- HTTP Method
- URL
- Headers
- Body (optional)

### HTTP Response

A response is sent by the server to the client.

It contains:
- Status Code
- Headers
- Body (optional)

Example:

```js
fetch('http://localhost:3000/users');
```

## 4. HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Create new data |
| PUT | Replace an existing resource |
| PATCH | Partially update data |
| DELETE | Delete data |

### PUT vs PATCH

**PUT:** Generally replaces the complete resource representation.

**PATCH:** Updates only the fields specified in the request.

Example:

```json
{
  "age": 25
}
```

A PATCH request can update only the user's age without changing other fields.

## 5. HTTP Status Codes

Status codes indicate the result of an HTTP request.

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 301 | Moved Permanently |
| 302 | Found |
| 400 | Bad Request |
| 401 | Unauthorized — authentication missing or invalid |
| 403 | Forbidden — insufficient permission |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |

### Status Code Categories

- 1xx — Informational
- 2xx — Success
- 3xx — Redirection
- 4xx — Client Errors
- 5xx — Server Errors

## 6. Creating a Server Using Node.js HTTP

Node.js provides a built-in `http` module to create HTTP servers.

No external package installation is required.

```js
import http from 'node:http';

const server = http.createServer((req, res) => {
    res.end('Welcome to my MERN Backend');
});

server.listen(3000, () => {
    console.log('Server started successfully');
});
```

### Important Methods

- `http.createServer()` — Creates an HTTP server.
- `server.listen()` — Starts the server.
- `res.end()` — Sends the response and ends it.

**Note:** `res.send()` belongs to Express.js, not the native Node.js HTTP response object.

## 7. Handling Routes

Routing means handling different URLs and HTTP methods.

We use:
- `req.url` — Requested URL.
- `req.method` — HTTP method.

Example:

```js
if (req.url === '/' && req.method === 'GET') {
    res.end('Home Page');

} else if (req.url === '/users' && req.method === 'GET') {
    res.end('Users Page');

} else {
    res.statusCode = 404;
    res.end('Route Not Found');
}
```

**Important:** Both URL and HTTP method must match for a route to execute.

## 8. Sending JSON Responses

To send JavaScript objects as JSON responses, use `JSON.stringify()`.

```js
const user = {
    name: 'Krishnendu',
    age: 25
};

res.setHeader('Content-Type', 'application/json');

res.end(JSON.stringify(user));
```

### JSON.stringify() vs JSON.parse()

| Method | Purpose |
|---|---|
| `JSON.stringify()` | JavaScript object → JSON string |
| `JSON.parse()` | JSON string → JavaScript object |

Example:

```js
const user = {
    name: 'Rahul'
};

// Convert object into JSON string
const jsonData = JSON.stringify(user);

// Convert JSON string into JavaScript object
const parsedData = JSON.parse(jsonData);
```

### Common Content-Type Values

| Content-Type | Purpose |
|---|---|
| `application/json` | JSON data |
| `text/html` | HTML content |
| `text/plain` | Plain text |
| `image/png` | PNG image |

## 9. Understanding Request and Response Objects

Node.js provides `req` and `res` objects inside the HTTP server callback.

### Request Object (`req`)

- `req.url` — Requested URL.
- `req.method` — HTTP method.
- `req.headers` — Request headers.
- `req.on('data')` — Receives incoming body chunks.
- `req.on('end')` — Executes when the complete request body has arrived.

### Response Object (`res`)

- `res.statusCode` — Sets the HTTP status code.
- `res.setHeader()` — Sets response headers.
- `res.write()` — Writes response data.
- `res.end()` — Ends the response.

### Receiving Request Body

```js
let body = '';

req.on('data', (chunk) => {
    body += chunk;
});

req.on('end', () => {
    const data = JSON.parse(body);
    console.log(data);
});
```

## 10. Building a Mini HTTP Server

This project handles multiple routes using Node.js HTTP.

### Complete Code

```js
import http from 'node:http';

const server = http.createServer((req, res) => {

    const user = {
        success: true,
        users: ['Rahul', 'Amit', 'Krishnendu']
    };

    const products = {
        success: true,
        products: ['Laptop', 'Mobile', 'Keyboard']
    };

    if (req.url === '/' && req.method === 'GET') {

        res.end('Welcome to MERN Backend');

    } else if (req.url === '/users' && req.method === 'GET') {

        res.setHeader('Content-Type', 'application/json');
        res.end(JSON.stringify(user));

    } else if (req.url === '/users' && req.method === 'POST') {

        let body = '';

        req.on('data', (chunk) => {
            body += chunk;
        });

        req.on('end', () => {

            const newUser = JSON.parse(body);

            res.statusCode = 201;
            res.setHeader('Content-Type', 'application/json');

            res.end(JSON.stringify({
                success: true,
                message: `User ${newUser.name} created successfully`
            }));

        });

    } else if (req.url === '/products' && req.method === 'GET') {

        res.setHeader('Content-Type', 'application/json');
        res.end(JSON.stringify(products));

    } else {

        res.statusCode = 404;
        res.end('Route Not Found');

    }

});

server.listen(3000, () => {
    console.log('Server started successfully');
});
```

### Available Routes

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Welcome message |
| GET | `/users` | Get all users |
| POST | `/users` | Receive new user data |
| GET | `/products` | Get all products |
| Any other route | — | 404 Not Found |

**Note:** This mini server demonstrates request handling. It does not save users to MongoDB. Production code should also handle invalid JSON, validate incoming data, and limit request body size.

---

## 🎯 Important Interview Questions

1. What is HTTP?
2. What is the difference between HTTP and HTTPS?
3. Explain client-server architecture.
4. What is the difference between request and response?
5. Explain GET and POST methods.
6. What is the difference between PUT and PATCH?
7. What is the difference between 401 and 403?
8. What is the purpose of the Content-Type header?
9. What is the difference between `JSON.parse()` and `JSON.stringify()`?
10. What is the difference between `console.log()` and `res.end()`?
11. What is the purpose of `req.on('data')` and `req.on('end')`?
12. How do you create an HTTP server in Node.js?
13. What is routing?
14. Why do we use `res.statusCode`?
15. Why should React not directly connect to MongoDB?

---

## 🧠 Key Learnings

- Understood HTTP communication.
- Learned client-server architecture.
- Practiced HTTP methods and status codes.
- Created an HTTP server using Node.js.
- Learned basic routing.
- Learned to send JSON responses.
- Understood request and response objects.
- Practiced receiving and parsing request bodies.
- Built a mini HTTP server with multiple routes.

**Day 03 Completed — Node.js Core: HTTP Module**

**Next:** Day 04 — Express.js Fundamentals 🚀
