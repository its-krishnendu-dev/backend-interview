# Day 7 – REST API & CRUD Operations

## Overview

Today I learned about REST APIs, CRUD operations, HTTP methods, status codes, API naming conventions, Postman testing, and query parameters.

I also built a **Product Management REST API** using Express.js with separate routes and controllers.

## Concepts Covered

### 1. What is an API?

- API stands for Application Programming Interface.
- It allows different applications to communicate with each other.
- React frontend communicates with the Express backend through APIs.

### 2. What is a REST API?

- REST stands for Representational State Transfer.
- REST is an architectural style for designing APIs.
- REST APIs commonly use HTTP methods and JSON data.

### 3. REST API Principles

- Client-Server Architecture
- Statelessness
- Cacheability
- Uniform Interface
- Layered System
- Code on Demand (optional)

### 4. CRUD Operations

CRUD represents four basic database operations:

| Operation | HTTP Method | Purpose         |
| --------- | ----------- | --------------- |
| Create    | POST        | Create new data |
| Read      | GET         | Retrieve data   |
| Update    | PUT / PATCH | Update data     |
| Delete    | DELETE      | Remove data     |

### 5. HTTP Methods

- GET – Retrieve data.
- POST – Create new data.
- PUT – Replace an entire resource.
- PATCH – Update selected fields.
- DELETE – Remove a resource.

### 6. PUT vs PATCH

- PUT replaces the complete resource representation.
- PATCH updates only selected fields.
- PUT is generally idempotent.
- PATCH may or may not be idempotent, depending on the operation.

### 7. HTTP Status Codes

| Status Code | Meaning               |
| ----------- | --------------------- |
| 200         | OK                    |
| 201         | Created               |
| 204         | No Content            |
| 400         | Bad Request           |
| 401         | Unauthorized          |
| 403         | Forbidden             |
| 404         | Not Found             |
| 409         | Conflict              |
| 422         | Unprocessable Content |
| 500         | Internal Server Error |
| 503         | Service Unavailable   |

### 8. REST API Naming Conventions

- Use nouns instead of verbs.
- Use plural resource names.
- Use lowercase URLs.
- Use hyphens for multiple words.
- Use query parameters for filtering, sorting, and pagination.

Examples:

```text
GET    /api/users
GET    /api/users/1
POST   /api/users
PATCH  /api/users/1
DELETE /api/users/1
```

### 9. Testing APIs Using Postman

Learned how to test:

- GET requests
- POST requests
- PUT and PATCH requests
- DELETE requests
- JSON request bodies
- HTTP response status codes
- Response data

For sending JSON:

`Body → raw → JSON`

### 10. Query Parameters

Query parameters help clients customize the data they receive.

**Filtering:**

```text
/api/products?category=Electronics
```

**Sorting:**

```text
/api/products?sort=price
/api/products?sort=-price
```

- `sort=price` – Ascending order.
- `sort=-price` – Descending order.

**Pagination:**

```text
/api/products?page=1&limit=10
/api/products?page=2&limit=10
```

Important pagination formula:

```js
const skip = (page - 1) * limit;
```

- `page` – Requested page number.
- `limit` – Number of records per page.
- `skip` – Number of records to skip.

---

# Mini Project – Product Management REST API

## 1. Project Structure

```text
backend/
│
├── app.js
│
├── routes/
│   └── productRoutes.js
│
└── controllers/
    └── productController.js
```

## 2. Install Dependencies

```bash
npm init -y
npm install express
```

Add this to `package.json` to enable ES modules:

```json
{
  "type": "module",
  "scripts": {
    "start": "node app.js"
  }
}
```

## 3. app.js

Main Express application file.

```js
import express from "express";
import productRouters from "./routes/productRoutes.js";

const app = express();

app.use(express.json());

app.use("/api/products", productRouters);

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

## 4. routes/productRoutes.js

Defines all product API routes and connects them to controllers.

```js
import express from "express";

import {
  createProduct,
  deleteProduct,
  getProductById,
  getProducts,
  updateProduct,
} from "../controllers/productController.js";

const router = express.Router();

router.get("/", getProducts);
router.get("/:id", getProductById);
router.post("/", createProduct);
router.put("/:id", updateProduct);
router.patch("/:id", updateProduct);
router.delete("/:id", deleteProduct);

export default router;
```

## 5. controllers/productController.js

Contains product data and all CRUD operations, filtering, sorting, and pagination.

```js
let products = [
  { id: 1, name: "Laptop", price: 50000, category: "Electronics" },
  { id: 2, name: "Mobile", price: 20000, category: "Electronics" },
  { id: 3, name: "Keyboard", price: 1000, category: "Accessories" },
  { id: 4, name: "Monitor", price: 15000, category: "Electronics" },
];

// GET ALL PRODUCTS + FILTERING + SORTING + PAGINATION
export const getProducts = (req, res) => {
  let result = [...products];

  // Filtering
  const category = req.query.category;

  if (category) {
    result = result.filter((product) => product.category === category);
  }

  // Sorting
  const sort = req.query.sort;

  if (sort) {
    const isDescending = sort.startsWith("-");
    const field = isDescending ? sort.slice(1) : sort;

    if (!["name", "price", "id"].includes(field)) {
      return res.status(400).json({
        success: false,
        message: "Invalid sort field",
      });
    }

    result.sort((a, b) => {
      if (a[field] < b[field]) return isDescending ? 1 : -1;
      if (a[field] > b[field]) return isDescending ? -1 : 1;
      return 0;
    });
  }

  // Pagination
  const page = Math.max(1, Number(req.query.page) || 1);
  const limit = Math.min(100, Math.max(1, Number(req.query.limit) || 10));

  const skip = (page - 1) * limit;

  const totalProducts = result.length;
  const totalPages = Math.ceil(totalProducts / limit);

  result = result.slice(skip, skip + limit);

  res.status(200).json({
    success: true,
    totalProducts,
    totalPages,
    currentPage: page,
    limit,
    products: result,
  });
};

// GET PRODUCT BY ID
export const getProductById = (req, res) => {
  const id = Number(req.params.id);

  const product = products.find((product) => product.id === id);

  if (!product) {
    return res.status(404).json({
      success: false,
      message: "Product Not Found",
    });
  }

  res.status(200).json({
    success: true,
    product,
  });
};

// CREATE PRODUCT
export const createProduct = (req, res) => {
  const { name, price, category } = req.body;

  if (
    typeof name !== "string" ||
    !name.trim() ||
    typeof price !== "number" ||
    !Number.isFinite(price) ||
    price < 0 ||
    typeof category !== "string" ||
    !category.trim()
  ) {
    return res.status(400).json({
      success: false,
      message: "Valid name, price, and category are required",
    });
  }

  const newProduct = {
    id: products.length
      ? Math.max(...products.map((product) => product.id)) + 1
      : 1,
    name: name.trim(),
    price,
    category: category.trim(),
  };

  products.push(newProduct);

  res.status(201).json({
    success: true,
    message: "Product Created Successfully",
    product: newProduct,
  });
};

// UPDATE PRODUCT (PATCH BEHAVIOR)
export const updateProduct = (req, res) => {
  const id = Number(req.params.id);

  const product = products.find((product) => product.id === id);

  if (!product) {
    return res.status(404).json({
      success: false,
      message: "Product Does Not Exist",
    });
  }

  const { name, price, category } = req.body;

  if (
    (name !== undefined && (typeof name !== "string" || !name.trim())) ||
    (price !== undefined &&
      (typeof price !== "number" || !Number.isFinite(price) || price < 0)) ||
    (category !== undefined &&
      (typeof category !== "string" || !category.trim())) ||
    !Object.keys(req.body).some((key) =>
      ["name", "price", "category"].includes(key),
    ) ||
    Object.keys(req.body).some(
      (key) => !["name", "price", "category"].includes(key),
    )
  ) {
    return res.status(400).json({
      success: false,
      message: "Invalid product fields",
    });
  }

  if (name !== undefined) product.name = name.trim();
  if (price !== undefined) product.price = price;
  if (category !== undefined) product.category = category.trim();

  res.status(200).json({
    success: true,
    message: "Product Updated Successfully",
    product,
  });
};

// DELETE PRODUCT
export const deleteProduct = (req, res) => {
  const id = Number(req.params.id);

  const productIndex = products.findIndex((product) => product.id === id);

  if (productIndex === -1) {
    return res.status(404).json({
      success: false,
      message: "Product Not Found",
    });
  }

  const deletedProduct = products.splice(productIndex, 1);

  res.status(200).json({
    success: true,
    message: "Product Deleted Successfully",
    product: deletedProduct[0],
  });
};
```

**Note:** For this beginner project, PUT and PATCH temporarily share the partial-update controller. A true PUT implementation should validate and replace all required product fields.

---

## 6. API Endpoints

| Method | Endpoint          | Description                                             |
| ------ | ----------------- | ------------------------------------------------------- |
| GET    | `/api/products`   | Get all products                                        |
| GET    | `/api/products/1` | Get product by ID                                       |
| POST   | `/api/products`   | Create product                                          |
| PUT    | `/api/products/1` | Replace product (implement full replacement separately) |
| PATCH  | `/api/products/1` | Update selected fields                                  |
| DELETE | `/api/products/1` | Delete product                                          |

## 7. Filtering, Sorting and Pagination

### Filtering

```text
GET /api/products?category=Electronics
```

Returns only Electronics products.

### Sorting

```text
GET /api/products?sort=price
GET /api/products?sort=-price
```

- `sort=price`: Lowest to highest.
- `sort=-price`: Highest to lowest.

### Pagination

```text
GET /api/products?page=1&limit=2
GET /api/products?page=2&limit=2
```

Important formula:

```js
const skip = (page - 1) * limit;
```

### Combine all three

```text
GET /api/products?category=Electronics&sort=-price&page=1&limit=2
```

This filters Electronics products, sorts by highest price first, and returns the first two results.

---

## 8. Postman Testing

Start the server:

```bash
npm start
```

Base URL:

```text
http://localhost:3000
```

### GET – All Products

```text
GET /api/products
```

### GET – Single Product

```text
GET /api/products/1
```

### POST – Create Product

Select Body → raw → JSON.

```json
{
  "name": "Mouse",
  "price": 500,
  "category": "Accessories"
}
```

### PATCH – Update Product

```text
PATCH /api/products/1
```

Body:

```json
{
  "price": 45000
}
```

### DELETE – Delete Product

```text
DELETE /api/products/1
```

### Test Filtering, Sorting and Pagination

```text
GET /api/products?category=Electronics
GET /api/products?sort=-price
GET /api/products?page=1&limit=2
GET /api/products?category=Electronics&sort=-price&page=1&limit=2
```

---

## 9. Technologies Used

- Node.js
- Express.js
- JavaScript ES Modules
- REST API
- Postman

## 10. Learning Outcomes

- Understand REST API architecture.
- Implement CRUD operations.
- Organize Express routes and controllers.
- Handle route parameters and query parameters.
- Use HTTP methods and status codes.
- Test APIs using Postman.
- Implement filtering, sorting, and pagination.
- Understand basic request validation.

## 11. Interview Questions

1. What is an API?
2. What is a REST API?
3. What are REST principles?
4. What is CRUD?
5. Difference between PUT and PATCH?
6. Difference between 401 and 403?
7. Difference between 200 and 201?
8. Why use nouns in REST API endpoints?
9. What are query parameters?
10. Difference between filtering, sorting, and pagination?
11. Difference between `req.params` and `req.query`?
12. Why do we use Express Router?
13. What is the purpose of `find()` and `findIndex()`?
14. What does `splice()` do?

---

## Progress

- [x] Day 1 – Node.js Fundamentals
- [x] Day 2 – Node.js Core Modules
- [x] Day 3 – HTTP Module
- [x] Day 4 – Express.js Fundamentals
- [x] Day 5 – Express Middleware
- [x] Day 6 – Express Router, Controllers & MVC
- [x] Day 7 – REST API & CRUD Operations

**Progress: 7 / 45 Days**

**Next: Day 8 – Error Handling and Request Validation in Express.js**

#MERN #NodeJS #ExpressJS #BackendDevelopment #RESTAPI #CRUD #Postman
