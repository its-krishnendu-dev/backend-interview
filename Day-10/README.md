# Day 10 – MongoDB CRUD in Depth

## 🎯 Learning Objectives

Today I learned advanced MongoDB CRUD operations using the **MongoDB Native Driver**.

Topics covered:

1. `insertOne()` vs `insertMany()`
2. `find()` vs `findOne()`
3. MongoDB Update Operators
4. `updateOne()` vs `updateMany()`
5. `deleteOne()` vs `deleteMany()`
6. MongoDB Projection
7. MongoDB Sorting and Limiting
8. MongoDB Pagination
9. MongoDB Upsert
10. Advanced Product Management API

---

# 1. insertOne() vs insertMany()

### insertOne()

Inserts a single document into a collection.

```js
const result = await db.collection("users").insertOne({
  name: "Rahul",
  age: 25,
});

console.log(result.insertedId);
```

### insertMany()

Inserts multiple documents into a collection.

```js
const result = await db.collection("users").insertMany([
  { name: "Rahul", age: 25 },
  { name: "Amit", age: 28 },
  { name: "Priya", age: 23 },
]);

console.log(result.insertedIds);
```

**Difference:**

| insertOne()               | insertMany()               |
| ------------------------- | -------------------------- |
| Inserts one document      | Inserts multiple documents |
| Returns insertedId        | Returns insertedIds        |
| Used for single insertion | Used for bulk insertion    |

---

# 2. find() vs findOne()

### find()

Returns a cursor containing matching documents.

```js
const users = await db.collection("users").find().toArray();

console.log(users);
```

### findOne()

Returns only the first matching document or `null`.

```js
const user = await db.collection("users").findOne({ name: "Rahul" });

console.log(user);
```

**Important:** `find()` returns a cursor, so `.toArray()` converts the results into a JavaScript array. `findOne()` returns a document directly.

---

# 3. MongoDB Update Operators

MongoDB provides update operators to modify document fields.

### $set – Update a field

```js
await db
  .collection("products")
  .updateOne({ name: "Laptop" }, { $set: { price: 55000 } });
```

### $inc – Increase or decrease a number

```js
await db
  .collection("products")
  .updateOne({ name: "Laptop" }, { $inc: { stock: 5 } });
```

Decrease stock:

```js
{
  $inc: {
    stock: -1;
  }
}
```

### $unset – Remove a field

```js
await db
  .collection("products")
  .updateOne({ name: "Laptop" }, { $unset: { discount: "" } });
```

### $push – Add an item to an array

```js
await db
  .collection("users")
  .updateOne({ name: "Rahul" }, { $push: { skills: "Node.js" } });
```

### $pull – Remove an item from an array

```js
await db
  .collection("users")
  .updateOne({ name: "Rahul" }, { $pull: { skills: "Node.js" } });
```

---

# 4. updateOne() vs updateMany()

### updateOne()

Updates only one matching document.

```js
const result = await db
  .collection("products")
  .updateOne({ category: "Electronics" }, { $set: { status: "Active" } });

console.log(result.matchedCount);
console.log(result.modifiedCount);
```

### updateMany()

Updates all matching documents.

```js
const result = await db
  .collection("products")
  .updateMany({ category: "Electronics" }, { $set: { status: "Active" } });
```

**Important properties:**

| Property      | Meaning                              |
| ------------- | ------------------------------------ |
| matchedCount  | Number of matching documents         |
| modifiedCount | Number of documents actually changed |

Example: If 10 documents match but already contain `status: "Active"`:

```js
matchedCount = 10;
modifiedCount = 0;
```

---

# 5. deleteOne() vs deleteMany()

### deleteOne()

Deletes one matching document.

```js
const result = await db.collection("products").deleteOne({
  name: "Laptop",
});

console.log(result.deletedCount);
```

### deleteMany()

Deletes all matching documents.

```js
const result = await db.collection("products").deleteMany({
  category: "Furniture",
});

console.log(result.deletedCount);
```

**Warning:** `deleteMany({})` deletes every document in the collection.

---

# 6. MongoDB Projection

Projection selects only the fields we need from a document.

### Include specific fields

```js
const users = await db
  .collection("users")
  .find(
    {},
    {
      projection: {
        name: 1,
        email: 1,
        _id: 0,
      },
    },
  )
  .toArray();
```

### Exclude a field

```js
const users = await db
  .collection("users")
  .find(
    {},
    {
      projection: {
        password: 0,
      },
    },
  )
  .toArray();
```

**Rules:**

- `1` means include the field.
- `0` means exclude the field.
- Generally, do not mix inclusion and exclusion in the same projection.
- `_id` can be excluded while including other fields.

---

# 7. MongoDB Sorting and Limiting

### Sorting

Ascending order:

```js
.sort({ price: 1 })
```

Descending order:

```js
.sort({ price: -1 })
```

### Limiting

Returns only a specified number of documents.

```js
const products = await db
  .collection("products")
  .find()
  .sort({ price: -1 })
  .limit(5)
  .toArray();
```

This returns the five most expensive products.

---

# 8. MongoDB Pagination

Pagination divides large data into smaller pages.

### Formula

```js
skip = (page - 1) * limit;
```

Example:

```js
const page = 2;
const limit = 10;

const skip = (page - 1) * limit;

const products = await db
  .collection("products")
  .find()
  .sort({ _id: 1 })
  .skip(skip)
  .limit(limit)
  .toArray();
```

### Pagination example

| Page   | Products |
| ------ | -------- |
| Page 1 | 1–10     |
| Page 2 | 11–20    |
| Page 3 | 21–30    |

---

# 9. MongoDB Upsert

Upsert means **Update + Insert**.

- If the document exists, MongoDB updates it.
- If the document does not exist, MongoDB inserts it.

```js
await db.collection("products").updateOne(
  { name: "Laptop" },
  {
    $set: { price: 55000 },
    $setOnInsert: { category: "Electronics" },
  },
  { upsert: true },
);
```

### Important result properties

| Property      | Meaning                                     |
| ------------- | ------------------------------------------- |
| matchedCount  | Number of matched documents                 |
| modifiedCount | Number of modified documents                |
| upsertedCount | Number of documents inserted through upsert |
| upsertedId    | ID of the inserted document                 |

---

# 10. Mini Project – Advanced Product Management API

## Project Features

- Create a product
- Insert multiple products
- Get all products
- Get product by ID
- Update product
- Update multiple products
- Delete product
- Delete products by category
- Filter products
- Sort products
- Pagination
- Projection
- Upsert

## Project Structure

```text
day-10-product-management/
│
├── config/
│   └── db.js
│
├── controllers/
│   └── productController.js
│
├── routes/
│   └── productRoutes.js
│
├── middleware/
│   └── errorHandler.js
│
├── .env
├── .gitignore
├── app.js
└── package.json
```

## Step 1: Install Dependencies

```bash
npm init -y
npm install express mongodb dotenv
npm install --save-dev nodemon
```

### package.json

```json
{
  "name": "day-10-product-management",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  }
}
```

## Step 2: Database Connection

### config/db.js

```js
import { MongoClient } from "mongodb";
import dotenv from "dotenv";

dotenv.config();

const client = new MongoClient(process.env.MONGO_URI);

let db;

export const connectDB = async () => {
  await client.connect();

  db = client.db("productManagement");

  console.log("MongoDB connected successfully");
};

export const getDB = () => {
  if (!db) {
    throw new Error("Database is not connected");
  }

  return db;
};
```

## Step 3: Product Controller

### controllers/productController.js

```js
import { ObjectId } from "mongodb";
import { getDB } from "../config/db.js";

const getCollection = () => getDB().collection("products");

// CREATE ONE PRODUCT
export const createProduct = async (req, res, next) => {
  try {
    const { name, category, price, stock } = req.body;

    if (!name || !category || price == null || stock == null) {
      return res.status(400).json({
        message: "All product fields are required",
      });
    }

    if (
      typeof price !== "number" ||
      !Number.isFinite(price) ||
      price < 0 ||
      !Number.isInteger(stock) ||
      stock < 0
    ) {
      return res.status(400).json({
        message: "Invalid price or stock",
      });
    }

    const result = await getCollection().insertOne({
      name,
      category,
      price,
      stock,
      status: "Active",
      createdAt: new Date(),
    });

    res.status(201).json({
      message: "Product created successfully",
      insertedId: result.insertedId,
    });
  } catch (error) {
    next(error);
  }
};

// INSERT MANY PRODUCTS
export const createManyProducts = async (req, res, next) => {
  try {
    const products = req.body;

    if (!Array.isArray(products) || products.length === 0) {
      return res.status(400).json({
        message: "Provide a non-empty array of products",
      });
    }

    const valid = products.every(
      (product) =>
        product.name &&
        product.category &&
        typeof product.price === "number" &&
        Number.isFinite(product.price) &&
        product.price >= 0 &&
        Number.isInteger(product.stock) &&
        product.stock >= 0,
    );

    if (!valid) {
      return res.status(400).json({
        message: "Invalid product data",
      });
    }

    const result = await getCollection().insertMany(
      products.map((product) => ({
        ...product,
        status: "Active",
        createdAt: new Date(),
      })),
    );

    res.status(201).json({
      message: "Products inserted successfully",
      insertedCount: result.insertedCount,
      insertedIds: result.insertedIds,
    });
  } catch (error) {
    next(error);
  }
};

// GET ALL PRODUCTS WITH FILTERING, SORTING, PAGINATION AND PROJECTION
export const getProducts = async (req, res, next) => {
  try {
    const page = Number(req.query.page) || 1;
    const limit = Number(req.query.limit) || 10;

    if (
      !Number.isInteger(page) ||
      !Number.isInteger(limit) ||
      page < 1 ||
      limit < 1 ||
      limit > 100
    ) {
      return res.status(400).json({
        message: "Page must be positive and limit must be between 1 and 100",
      });
    }

    const { category, sort, fields } = req.query;

    const filter = {};

    if (category) {
      filter.category = category;
    }

    let sortOption = { _id: 1 };

    if (sort === "price") {
      sortOption = { price: 1, _id: 1 };
    } else if (sort === "-price") {
      sortOption = { price: -1, _id: 1 };
    }

    const skip = (page - 1) * limit;

    const projection = {};

    if (fields) {
      const allowedFields = ["name", "category", "price", "stock", "status"];
      const requestedFields = fields.split(",");

      if (requestedFields.some((field) => !allowedFields.includes(field))) {
        return res.status(400).json({
          message: "Invalid projection field",
        });
      }

      requestedFields.forEach((field) => {
        projection[field] = 1;
      });

      projection._id = 1;
    }

    const collection = getCollection();

    let query = collection
      .find(filter)
      .sort(sortOption)
      .skip(skip)
      .limit(limit);

    if (fields) {
      query = query.project(projection);
    }

    const [products, totalProducts] = await Promise.all([
      query.toArray(),
      collection.countDocuments(filter),
    ]);

    res.status(200).json({
      page,
      limit,
      totalProducts,
      totalPages: Math.ceil(totalProducts / limit),
      products,
    });
  } catch (error) {
    next(error);
  }
};

// GET PRODUCT BY ID
export const getProductById = async (req, res, next) => {
  try {
    const { id } = req.params;

    if (!ObjectId.isValid(id)) {
      return res.status(400).json({
        message: "Invalid product ID",
      });
    }

    const product = await getCollection().findOne({
      _id: new ObjectId(id),
    });

    if (!product) {
      return res.status(404).json({
        message: "Product not found",
      });
    }

    res.status(200).json(product);
  } catch (error) {
    next(error);
  }
};

// UPDATE ONE PRODUCT
export const updateProduct = async (req, res, next) => {
  try {
    const { id } = req.params;

    if (!ObjectId.isValid(id)) {
      return res.status(400).json({
        message: "Invalid product ID",
      });
    }

    const allowedFields = ["name", "category", "price", "stock", "status"];

    const updateData = {};

    for (const field of allowedFields) {
      if (req.body[field] !== undefined) {
        updateData[field] = req.body[field];
      }
    }

    if (Object.keys(updateData).length === 0) {
      return res.status(400).json({
        message: "No valid fields provided",
      });
    }

    if (
      ("price" in updateData &&
        (typeof updateData.price !== "number" ||
          !Number.isFinite(updateData.price) ||
          updateData.price < 0)) ||
      ("stock" in updateData &&
        (!Number.isInteger(updateData.stock) || updateData.stock < 0))
    ) {
      return res.status(400).json({
        message: "Invalid price or stock",
      });
    }

    const result = await getCollection().updateOne(
      { _id: new ObjectId(id) },
      { $set: updateData },
    );

    if (result.matchedCount === 0) {
      return res.status(404).json({
        message: "Product not found",
      });
    }

    res.status(200).json({
      message: "Product updated successfully",
      modifiedCount: result.modifiedCount,
    });
  } catch (error) {
    next(error);
  }
};

// UPDATE MANY PRODUCTS
export const updateProductsByCategory = async (req, res, next) => {
  try {
    const { category } = req.params;
    const { status } = req.body;

    if (!status) {
      return res.status(400).json({
        message: "Status is required",
      });
    }

    const result = await getCollection().updateMany(
      { category },
      { $set: { status } },
    );

    res.status(200).json({
      message: "Products updated",
      matchedCount: result.matchedCount,
      modifiedCount: result.modifiedCount,
    });
  } catch (error) {
    next(error);
  }
};

// UPSERT PRODUCT
export const upsertProduct = async (req, res, next) => {
  try {
    const { name, category, price, stock } = req.body;

    if (
      !name ||
      !category ||
      typeof price !== "number" ||
      !Number.isFinite(price) ||
      price < 0 ||
      !Number.isInteger(stock) ||
      stock < 0
    ) {
      return res.status(400).json({
        message: "Valid name, category, price and stock are required",
      });
    }

    const result = await getCollection().updateOne(
      { name },
      {
        $set: { category, price, stock },
        $setOnInsert: {
          status: "Active",
          createdAt: new Date(),
        },
      },
      { upsert: true },
    );

    res.status(200).json({
      message: "Upsert completed",
      matchedCount: result.matchedCount,
      modifiedCount: result.modifiedCount,
      upsertedCount: result.upsertedCount,
      upsertedId: result.upsertedId,
    });
  } catch (error) {
    next(error);
  }
};

// DELETE ONE PRODUCT
export const deleteProduct = async (req, res, next) => {
  try {
    const { id } = req.params;

    if (!ObjectId.isValid(id)) {
      return res.status(400).json({
        message: "Invalid product ID",
      });
    }

    const result = await getCollection().deleteOne({
      _id: new ObjectId(id),
    });

    if (result.deletedCount === 0) {
      return res.status(404).json({
        message: "Product not found",
      });
    }

    res.status(200).json({
      message: "Product deleted successfully",
    });
  } catch (error) {
    next(error);
  }
};

// DELETE MANY PRODUCTS BY CATEGORY
export const deleteProductsByCategory = async (req, res, next) => {
  try {
    const { category } = req.query;

    if (!category) {
      return res.status(400).json({
        message: "Category query parameter is required",
      });
    }

    const result = await getCollection().deleteMany({
      category,
    });

    res.status(200).json({
      message: "Products deleted successfully",
      deletedCount: result.deletedCount,
    });
  } catch (error) {
    next(error);
  }
};
```

## Step 4: Product Routes

### routes/productRoutes.js

```js
import express from "express";

import {
  createProduct,
  createManyProducts,
  getProducts,
  getProductById,
  updateProduct,
  updateProductsByCategory,
  upsertProduct,
  deleteProduct,
  deleteProductsByCategory,
} from "../controllers/productController.js";

const router = express.Router();

router.post("/", createProduct);
router.post("/bulk", createManyProducts);

router.get("/", getProducts);
router.get("/:id", getProductById);

router.patch("/category/:category", updateProductsByCategory);
router.patch("/:id", updateProduct);

router.put("/upsert", upsertProduct);

router.delete("/", deleteProductsByCategory);
router.delete("/:id", deleteProduct);

export default router;
```

## Step 5: Error Handler Middleware

### middleware/errorHandler.js

```js
const errorHandler = (err, req, res, next) => {
  console.error(err);

  res.status(err.statusCode || 500).json({
    success: false,
    message:
      err.statusCode && err.statusCode < 500
        ? err.message
        : "Internal Server Error",
  });
};

export default errorHandler;
```

## Step 6: Main App

### app.js

```js
import express from "express";
import dotenv from "dotenv";

import { connectDB } from "./config/db.js";
import productRoutes from "./routes/productRoutes.js";
import errorHandler from "./middleware/errorHandler.js";

dotenv.config();

const app = express();

app.use(express.json());

app.get("/", (req, res) => {
  res.send("Day 10 Product Management API is running!");
});

app.use("/api/products", productRoutes);

// 404 middleware
app.use((req, res, next) => {
  const error = new Error("Route not found");
  error.statusCode = 404;
  next(error);
});

// Centralized error handler
app.use(errorHandler);

const PORT = process.env.PORT || 3000;

connectDB()
  .then(() => {
    app.listen(PORT, () => {
      console.log(`Server running on port ${PORT}`);
    });
  })
  .catch((error) => {
    console.error("Database connection failed:", error);
    process.exit(1);
  });
```

## Step 7: Environment Variables

### .env

```env
MONGO_URI=mongodb+srv://YOUR_USERNAME:YOUR_PASSWORD@YOUR_CLUSTER.mongodb.net/
PORT=3000
```

Replace the placeholders with your MongoDB Atlas credentials.

### .gitignore

```text
node_modules/
.env
```

---

# 11. Run the Project

```bash
npm install
npm run dev
```

Expected terminal output:

```text
MongoDB connected successfully
Server running on port 3000
```

---

# 12. Postman API Testing

Base URL:

```text
http://localhost:3000/api/products
```

### 1. Create Product

**POST** `/api/products`

Body → raw → JSON

```json
{
  "name": "Laptop",
  "category": "Electronics",
  "price": 50000,
  "stock": 10
}
```

Expected status: `201 Created`

### 2. Insert Multiple Products

**POST** `/api/products/bulk`

```json
[
  {
    "name": "Mobile",
    "category": "Electronics",
    "price": 20000,
    "stock": 15
  },
  {
    "name": "Keyboard",
    "category": "Electronics",
    "price": 2000,
    "stock": 30
  },
  {
    "name": "Chair",
    "category": "Furniture",
    "price": 5000,
    "stock": 8
  }
]
```

Expected status: `201 Created`

### 3. Get All Products

**GET** `/api/products`

### 4. Filter Products

**GET** `/api/products?category=Electronics`

### 5. Sort Products

Cheapest first:

```text
GET /api/products?sort=price
```

Most expensive first:

```text
GET /api/products?sort=-price
```

### 6. Pagination

```text
GET /api/products?page=1&limit=2
```

### 7. Projection

```text
GET /api/products?fields=name,price,category
```

### 8. Combine Filtering, Sorting and Pagination

```text
GET /api/products?category=Electronics&sort=-price&page=1&limit=5
```

### 9. Get Product by ID

```text
GET /api/products/PRODUCT_OBJECT_ID
```

### 10. Update Product

**PATCH** `/api/products/PRODUCT_OBJECT_ID`

```json
{
  "price": 55000,
  "stock": 20
}
```

### 11. Update Multiple Products

**PATCH** `/api/products/category/Electronics`

```json
{
  "status": "Active"
}
```

### 12. Upsert Product

**PUT** `/api/products/upsert`

```json
{
  "name": "Monitor",
  "category": "Electronics",
  "price": 15000,
  "stock": 12
}
```

### 13. Delete Product

**DELETE** `/api/products/PRODUCT_OBJECT_ID`

### 14. Delete Products by Category

**DELETE** `/api/products?category=Furniture`

---

# 13. Important Interview Questions

**Q1. What is the difference between insertOne() and insertMany()?**

Answer: insertOne() inserts one document, while insertMany() inserts multiple documents.

**Q2. What is the difference between find() and findOne()?**

Answer: find() returns a cursor, while findOne() returns one document or null.

**Q3. What is $set?**

Answer: It updates the value of a specified field.

**Q4. What is $inc?**

Answer: It increases or decreases a numeric field.

**Q5. What is the difference between updateOne() and updateMany()?**

Answer: updateOne() updates one matching document, while updateMany() updates all matching documents.

**Q6. What is projection?**

Answer: Projection selects specific fields from documents.

**Q7. What is the difference between sort(1) and sort(-1)?**

Answer: 1 means ascending order and -1 means descending order.

**Q8. What is pagination?**

Answer: Pagination divides a large dataset into smaller pages using skip() and limit().

**Q9. What is upsert?**

Answer: Upsert updates a document if it exists or inserts a new document if it does not exist.

**Q10. What does matchedCount mean?**

Answer: It tells us how many documents matched the update filter.

**Q11. What does modifiedCount mean?**

Answer: It tells us how many documents were actually modified.

**Q12. Why do we use ObjectId?**

Answer: MongoDB uses ObjectId as the default unique identifier for documents.

---

# 14. Day 10 Summary

| Topic                           | Status                       |
| ------------------------------- | ---------------------------- |
| insertOne() vs insertMany()     | ✅ Completed                 |
| find() vs findOne()             | ✅ Completed                 |
| Update Operators                | ✅ Completed                 |
| updateOne() vs updateMany()     | ✅ Completed                 |
| deleteOne() vs deleteMany()     | ✅ Completed                 |
| Projection                      | ✅ Completed                 |
| Sorting and Limiting            | ✅ Completed                 |
| Pagination                      | ✅ Completed                 |
| Upsert                          | ✅ Completed                 |
| Advanced Product Management API | 📚 Project solution provided |
| Postman Testing                 | 📚 Test cases provided       |

## What I Learned Today

- How to perform advanced MongoDB CRUD operations.
- How to filter, sort and paginate documents.
- How to select specific fields using projection.
- How to update multiple documents.
- How to insert or update documents using upsert.
- How to build an Express API using the MongoDB Native Driver.
- How to organize a backend project using MVC.
- How to test APIs using Postman.

---

## 🚀 Progress Tracker

**MERN Backend Interview Preparation**

- [x] Day 1 – Node.js Fundamentals
- [x] Day 2 – Node.js Core Modules
- [x] Day 3 – HTTP Module
- [x] Day 4 – Express.js Fundamentals
- [x] Day 5 – Express Middleware
- [x] Day 6 – Express Router, Controllers and MVC
- [x] Day 7 – REST API and CRUD
- [x] Day 8 – Error Handling and Validation
- [x] Day 9 – MongoDB Fundamentals
- [x] Day 10 – MongoDB CRUD in Depth

**Overall Progress: 10/45 Days**

Next: Day 11 – Mongoose Fundamentals, Schemas and Models.
