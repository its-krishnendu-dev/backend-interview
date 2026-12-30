# Day 15 – MongoDB Indexing and Performance Optimization

## Learning Objectives

By the end of Day 15, I learned:

1. What is MongoDB Indexing?
2. Creating Indexes.
3. Types of Indexes.
4. Compound Index.
5. Unique Index.
6. Text Index.
7. Multikey Index.
8. Explain Query Performance.
9. Indexing Best Practices.
10. Indexed Product Management API.

---

# 1. What is Indexing?

Indexing improves MongoDB query performance by allowing MongoDB to find documents without scanning the entire collection.

**Without Index:**

- MongoDB may scan every document.
- This is called `COLLSCAN`.

**With Index:**

- MongoDB can locate matching documents using an index.
- This is called `IXSCAN`.

### Example

```js
const userSchema = new mongoose.Schema({
  name: String,
  email: String,
});

userSchema.index({ email: 1 });
```

### Important Points

- Indexes improve read performance.
- Indexes consume additional storage.
- Indexes can slow down write operations because they must be maintained.

---

# 2. Creating an Index

We can create indexes using Mongoose or MongoDB commands.

### Mongoose

```js
userSchema.index({ email: 1 });
```

### MongoDB Commands

```js
// Create index
db.users.createIndex({ email: 1 });

// Show indexes
db.users.getIndexes();

// Delete index by name
db.users.dropIndex("email_1");
```

### Index Values

- `1` – Ascending order.
- `-1` – Descending order.

---

# 3. Types of Indexes

MongoDB supports different types of indexes.

### 1. Single Field Index

Indexes one field.

```js
userSchema.index({ email: 1 });
```

### 2. Compound Index

Indexes multiple fields.

```js
userSchema.index({ age: 1, city: 1 });
```

### 3. Unique Index

Prevents duplicate values.

```js
userSchema.index({ email: 1 }, { unique: true });
```

### 4. Text Index

Supports text search.

```js
productSchema.index({ name: "text" });
```

### 5. Multikey Index

Indexes array fields.

```js
productSchema.index({ tags: 1 });
```

MongoDB automatically makes an index multikey when the indexed field contains an array.

---

# 4. Compound Index

A compound index is an index created on multiple fields.

### Example

```js
productSchema.index({
  category: 1,
  price: -1,
});
```

### Query

```js
const products = await Product.find({
  category: "Electronics",
}).sort({ price: -1 });
```

### Important: Prefix Rule

Suppose we have this index:

```js
userSchema.index({
  name: 1,
  age: -1,
});
```

This index supports:

- Query using `name`.
- Query using `name` and `age`.

But it generally does not efficiently support a query using only `age`.

**Remember:** Field order matters in compound indexes.

---

# 5. Unique Index

A unique index prevents duplicate values in a field.

### Example

```js
const userSchema = new mongoose.Schema({
  email: {
    type: String,
    required: true,
    unique: true,
  },
});
```

### Duplicate Example

```js
await User.create({
  email: "rahul@gmail.com",
});

// Trying to insert the same email again
await User.create({
  email: "rahul@gmail.com",
});
```

MongoDB rejects the second insertion with a duplicate-key error (`E11000`).

### Important Points

- `unique: true` creates a unique index.
- It is not a normal Mongoose validator.
- Existing duplicate values must be resolved before creating the unique index successfully.

---

# 6. Text Index

A text index allows searching words inside string fields.

### Example

```js
productSchema.index({
  name: "text",
  description: "text",
});
```

### Search Query

```js
const products = await Product.find({
  $text: {
    $search: "laptop",
  },
});
```

### Search with Relevance Score

```js
const products = await Product.find(
  { $text: { $search: "laptop" } },
  { score: { $meta: "textScore" } },
).sort({
  score: { $meta: "textScore" },
});
```

### Important Points

- Text indexes search words in string fields.
- One text index specification can cover multiple fields.
- Text search is not the same as fuzzy search or autocomplete.

---

# 7. Multikey Index

A multikey index is used to index array fields.

### Example

```js
const productSchema = new mongoose.Schema({
  name: String,
  tags: [String],
});

productSchema.index({ tags: 1 });
```

### Example Data

```js
{
  name: 'Laptop',
  tags: ['electronics', 'computer', 'office']
}
```

### Query

```js
const products = await Product.find({
  tags: "electronics",
});
```

### Find Products Containing All Tags

```js
const products = await Product.find({
  tags: {
    $all: ["electronics", "office"],
  },
});
```

### Important Points

- MongoDB automatically creates a multikey index for array fields.
- It helps search array elements.
- A compound multikey index cannot index more than one array field in the same document.

---

# 8. Explain Query Performance

`explain()` helps us understand how MongoDB executes a query.

### Example

```js
db.users
  .find({
    email: "rahul@gmail.com",
  })
  .explain("executionStats");
```

### Important Fields

| Field               | Meaning            |
| ------------------- | ------------------ |
| COLLSCAN            | Collection scan    |
| IXSCAN              | Index scan         |
| totalDocsExamined   | Documents examined |
| nReturned           | Documents returned |
| executionTimeMillis | Execution time     |

### Compare Before and After Indexing

```js
// Before indexing
db.users
  .find({
    email: "rahul@gmail.com",
  })
  .explain("executionStats");

// Create index
db.users.createIndex({
  email: 1,
});

// After indexing
db.users
  .find({
    email: "rahul@gmail.com",
  })
  .explain("executionStats");
```

**Remember:** `explain()` helps us analyze query execution. An index does not guarantee that MongoDB will always use it.

---

# 9. Indexing Best Practices

1. Create indexes on frequently queried fields.
2. Avoid unnecessary indexes.
3. Use compound indexes for common filter and sort combinations.
4. Check query performance using `explain()`.
5. Remove unused indexes after checking application dependencies.
6. Remember that indexes consume storage.
7. Too many indexes increase write overhead.
8. Choose compound index field order carefully.

### Example

```js
productSchema.index({
  category: 1,
  price: -1,
});

// Efficient query pattern
const products = await Product.find({
  category: "Electronics",
})
  .sort({
    price: -1,
  })
  .limit(10);
```

---

# 10. Mini Project – Indexed Product Management API

## Project Objective

Build a Product Management API using:

- Node.js
- Express.js
- MongoDB
- Mongoose
- MongoDB Indexing

## Project Features

1. Create a product.
2. Get all products.
3. Get a product by ID.
4. Search products using text search.
5. Filter products by category.
6. Sort products by price.
7. Search products by tags.
8. Update a product.
9. Delete a product.
10. Use indexes to improve query performance.

## Project Structure

```text
day-15/
│
├── config/
│   └── db.js
│
├── models/
│   └── Product.js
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

## Step 1 – package.json

```json
{
  "name": "day-15",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  },
  "dependencies": {
    "dotenv": "^16.4.5",
    "express": "^4.21.2",
    "mongoose": "^8.9.5"
  },
  "devDependencies": {
    "nodemon": "^3.1.9"
  }
}
```

Install dependencies:

```bash
npm install
```

## Step 2 – Database Connection

**File: `config/db.js`**

```js
import mongoose from "mongoose";

const connectDB = async () => {
  try {
    await mongoose.connect(process.env.MONGO_URI);

    console.log("MongoDB connected");
  } catch (error) {
    console.log("Database connection failed:", error.message);
    process.exit(1);
  }
};

export default connectDB;
```

## Step 3 – Environment Variables

**File: `.env`**

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

**File: `.gitignore`**

```text
node_modules/
.env
```

## Step 4 – Product Model

**File: `models/Product.js`**

```js
import mongoose from "mongoose";

const productSchema = new mongoose.Schema(
  {
    name: {
      type: String,
      required: true,
      trim: true,
    },

    description: {
      type: String,
      required: true,
    },

    sku: {
      type: String,
      required: true,
      unique: true,
    },

    category: {
      type: String,
      required: true,
    },

    price: {
      type: Number,
      required: true,
      min: 0,
    },

    tags: {
      type: [String],
      default: [],
    },
  },
  { timestamps: true },
);

// Compound index
productSchema.index({
  category: 1,
  price: -1,
});

// Text index
productSchema.index({
  name: "text",
  description: "text",
});

// Multikey index
productSchema.index({
  tags: 1,
});

const Product = mongoose.model("Product", productSchema);

export default Product;
```

The `sku` field creates a unique index through `unique: true`.

## Step 5 – Product Controller

**File: `controllers/productController.js`**

```js
import Product from "../models/Product.js";

// Create product
export const createProduct = async (req, res, next) => {
  try {
    const { name, description, sku, category, price, tags } = req.body;

    const product = await Product.create({
      name,
      description,
      sku,
      category,
      price,
      tags,
    });

    res.status(201).json({
      success: true,
      product,
    });
  } catch (error) {
    next(error);
  }
};

// Get all products
export const getProducts = async (req, res, next) => {
  try {
    const { category, sort, page = 1, limit = 10, tag } = req.query;

    const pageNumber = Math.max(1, Number(page) || 1);
    const limitNumber = Math.min(100, Math.max(1, Number(limit) || 10));

    const filter = {};

    if (category) filter.category = category;
    if (tag) filter.tags = tag;

    const products = await Product.find(filter)
      .sort(sort === "price" ? { price: 1 } : { price: -1 })
      .skip((pageNumber - 1) * limitNumber)
      .limit(limitNumber);

    res.status(200).json({
      success: true,
      count: products.length,
      products,
    });
  } catch (error) {
    next(error);
  }
};

// Search products
export const searchProducts = async (req, res, next) => {
  try {
    const { search } = req.query;

    if (!search) {
      return res.status(400).json({
        message: "Search keyword is required",
      });
    }

    const products = await Product.find({
      $text: { $search: search },
    });

    res.status(200).json({
      success: true,
      products,
    });
  } catch (error) {
    next(error);
  }
};

// Get product by ID
export const getProductById = async (req, res, next) => {
  try {
    const product = await Product.findById(req.params.id);

    if (!product) {
      return res.status(404).json({
        message: "Product not found",
      });
    }

    res.status(200).json({
      success: true,
      product,
    });
  } catch (error) {
    next(error);
  }
};

// Update product
export const updateProduct = async (req, res, next) => {
  try {
    const product = await Product.findByIdAndUpdate(req.params.id, req.body, {
      new: true,
      runValidators: true,
    });

    if (!product) {
      return res.status(404).json({
        message: "Product not found",
      });
    }

    res.status(200).json({
      success: true,
      product,
    });
  } catch (error) {
    next(error);
  }
};

// Delete product
export const deleteProduct = async (req, res, next) => {
  try {
    const product = await Product.findByIdAndDelete(req.params.id);

    if (!product) {
      return res.status(404).json({
        message: "Product not found",
      });
    }

    res.status(200).json({
      success: true,
      message: "Product deleted successfully",
    });
  } catch (error) {
    next(error);
  }
};
```

## Step 6 – Product Routes

**File: `routes/productRoutes.js`**

```js
import express from "express";

import {
  createProduct,
  getProducts,
  searchProducts,
  getProductById,
  updateProduct,
  deleteProduct,
} from "../controllers/productController.js";

const router = express.Router();

router.post("/", createProduct);

router.get("/", getProducts);

// Keep search route before /:id
router.get("/search", searchProducts);

router.get("/:id", getProductById);

router.patch("/:id", updateProduct);

router.delete("/:id", deleteProduct);

export default router;
```

## Step 7 – Centralized Error Handler

**File: `middleware/errorHandler.js`**

```js
const errorHandler = (err, req, res, next) => {
  console.error(err);

  if (err.code === 11000) {
    return res.status(409).json({
      success: false,
      message: "Duplicate SKU. Product already exists.",
    });
  }

  if (err.name === "ValidationError" || err.name === "CastError") {
    return res.status(400).json({
      success: false,
      message: err.message,
    });
  }

  res.status(err.statusCode || 500).json({
    success: false,
    message: "Internal server error",
  });
};

export default errorHandler;
```

## Step 8 – Main Application

**File: `app.js`**

```js
import express from "express";
import dotenv from "dotenv";

import connectDB from "./config/db.js";
import productRoutes from "./routes/productRoutes.js";
import errorHandler from "./middleware/errorHandler.js";

dotenv.config();

const app = express();

app.use(express.json());

// Root route
app.get("/", (req, res) => {
  res.json({
    message: "Product API is running",
  });
});

// Product routes
app.use("/api/products", productRoutes);

// 404 handler
app.use((req, res, next) => {
  const error = new Error("Route not found");
  error.statusCode = 404;
  next(error);
});

// Centralized error handler
app.use(errorHandler);

// Connect database before starting server
const startServer = async () => {
  await connectDB();

  app.listen(process.env.PORT || 5000, () => {
    console.log("Server running");
  });
};

startServer();
```

---

# 11. Postman API Testing

Base URL:

```text
http://localhost:5000/api/products
```

### 1. Create Product

**Method:** POST

**Endpoint:**

```text
/api/products
```

**Body → raw → JSON**

```json
{
  "name": "Laptop",
  "description": "Powerful laptop for programming",
  "sku": "LAP101",
  "category": "Electronics",
  "price": 50000,
  "tags": ["computer", "electronics", "office"]
}
```

Expected status: `201 Created`

### 2. Get All Products

**Method:** GET

```text
/api/products
```

### 3. Filter Products

```text
/api/products?category=Electronics
```

### 4. Sort Products

Ascending:

```text
/api/products?sort=price
```

Descending:

```text
/api/products?sort=-price
```

### 5. Pagination

```text
/api/products?page=1&limit=5
```

### 6. Search Products

```text
/api/products/search?search=laptop
```

### 7. Search Using Tags

```text
/api/products?tag=electronics
```

### 8. Get Product by ID

```text
/api/products/PRODUCT_ID
```

### 9. Update Product

**Method:** PATCH

```text
/api/products/PRODUCT_ID
```

Body:

```json
{
  "price": 45000
}
```

### 10. Delete Product

**Method:** DELETE

```text
/api/products/PRODUCT_ID
```

---

# 12. Interview Questions

**Q1. What is MongoDB indexing?**

Indexing improves query performance by helping MongoDB locate documents efficiently.

**Q2. What is the difference between COLLSCAN and IXSCAN?**

- COLLSCAN scans the collection.
- IXSCAN scans an index.

**Q3. What is a compound index?**

An index created on multiple fields.

**Q4. What is a unique index?**

An index that prevents duplicate indexed values.

**Q5. What is a text index?**

An index used to search words in string fields.

**Q6. What is a multikey index?**

An index used for array fields.

**Q7. What is the purpose of explain()?**

It analyzes query execution and provides performance statistics.

**Q8. What happens if we create too many indexes?**

Indexes consume extra storage and increase write overhead.

**Q9. What is the compound index prefix rule?**

A compound index can support queries using its leading field or leading field combination.

**Q10. Does indexing always improve performance?**

No. Indexes improve suitable read queries but add storage and write costs.

---

# 13. Day 15 Final Checklist

- [x] What is Indexing?
- [x] Creating Indexes
- [x] Types of Indexes
- [x] Compound Index
- [x] Unique Index
- [x] Text Index
- [x] Multikey Index
- [x] Explain Query Performance
- [x] Indexing Best Practices
- [x] Product Management API code

**Progress: 15 / 45 Days Completed**

_Note: The project code is provided. Run the application and test every endpoint in Postman before marking the practical project complete._
