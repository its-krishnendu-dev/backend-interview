## 🚀 Day 14 Mini Project – Sales Analytics API

### Project Goal

Build a Sales Analytics API using Express, MongoDB, and Mongoose Aggregation.

Features:

1. Calculate total revenue.
2. Calculate total orders.
3. Calculate average order amount.
4. Find revenue by customer.
5. Find top 5 highest-value orders.

### 1. Project Structure

```text
day-14/
│
├── config/
│   └── db.js
│
├── models/
│   ├── User.js
│   └── Order.js
│
├── controllers/
│   └── analyticsController.js
│
├── routes/
│   └── analyticsRoutes.js
│
├── middleware/
│   └── errorHandler.js
│
├── .env
├── .gitignore
├── app.js
└── package.json
```

### 2. Install Dependencies

```bash
npm init -y
npm install express mongoose dotenv
npm install --save-dev nodemon
```

Add this to `package.json`:

```json
{
  "type": "module",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  }
}
```

### 3. Database Connection

**config/db.js**

```js
import mongoose from "mongoose";

const connectDB = async () => {
  await mongoose.connect(process.env.MONGO_URI);
  console.log("MongoDB connected");
};

export default connectDB;
```

### 4. User Model

**models/User.js**

```js
import mongoose from "mongoose";

const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true,
  },
  email: {
    type: String,
    required: true,
    unique: true,
  },
});

const User = mongoose.model("User", userSchema);

export default User;
```

### 5. Order Model

**models/Order.js**

```js
import mongoose from "mongoose";

const orderSchema = new mongoose.Schema(
  {
    customer: {
      type: mongoose.Schema.Types.ObjectId,
      ref: "User",
      required: true,
    },

    amount: {
      type: Number,
      required: true,
      min: 0,
    },

    status: {
      type: String,
      enum: ["pending", "paid", "cancelled"],
      default: "pending",
    },
  },
  { timestamps: true },
);

const Order = mongoose.model("Order", orderSchema);

export default Order;
```

### 6. Analytics Controller

**controllers/analyticsController.js**

#### A. Calculate Total Revenue

```js
import Order from "../models/Order.js";

export const getTotalRevenue = async (req, res, next) => {
  try {
    const result = await Order.aggregate([
      {
        $match: { status: "paid" },
      },
      {
        $group: {
          _id: null,
          totalRevenue: { $sum: "$amount" },
        },
      },
      {
        $project: {
          _id: 0,
          totalRevenue: 1,
        },
      },
    ]);

    res.status(200).json({
      totalRevenue: result[0]?.totalRevenue || 0,
    });
  } catch (error) {
    next(error);
  }
};
```

**Explanation:**

- `$match` selects paid orders.
- `$group` calculates total revenue.
- `$project` removes `_id` and returns revenue.
- `result[0]?.totalRevenue || 0` handles an empty result.

#### B. Calculate Order Statistics

```js
export const getOrderStats = async (req, res, next) => {
  try {
    const result = await Order.aggregate([
      {
        $match: { status: "paid" },
      },
      {
        $group: {
          _id: null,
          totalOrders: { $sum: 1 },
          averageAmount: { $avg: "$amount" },
        },
      },
    ]);

    res.status(200).json(
      result[0] || {
        totalOrders: 0,
        averageAmount: 0,
      },
    );
  } catch (error) {
    next(error);
  }
};
```

#### C. Revenue by Customer

```js
export const getCustomerRevenue = async (req, res, next) => {
  try {
    const result = await Order.aggregate([
      {
        $match: { status: "paid" },
      },
      {
        $group: {
          _id: "$customer",
          totalSpent: { $sum: "$amount" },
        },
      },
      {
        $lookup: {
          from: "users",
          localField: "_id",
          foreignField: "_id",
          as: "customer",
        },
      },
      {
        $unwind: "$customer",
      },
      {
        $project: {
          _id: 0,
          customerName: "$customer.name",
          totalSpent: 1,
        },
      },
      {
        $sort: { totalSpent: -1 },
      },
    ]);

    res.status(200).json(result);
  } catch (error) {
    next(error);
  }
};
```

**Explanation:**

- `$group` calculates each customer's spending.
- `$lookup` joins the users collection.
- `$unwind` separates customer arrays.
- `$project` selects customer name and spending.
- `$sort` ranks customers by spending.

#### D. Top 5 Highest-Value Orders

```js
export const getTopOrders = async (req, res, next) => {
  try {
    const result = await Order.aggregate([
      {
        $match: { status: "paid" },
      },
      {
        $sort: { amount: -1 },
      },
      {
        $limit: 5,
      },
      {
        $project: {
          customer: 1,
          amount: 1,
          status: 1,
        },
      },
    ]);

    res.status(200).json(result);
  } catch (error) {
    next(error);
  }
};
```

### 7. Analytics Routes

**routes/analyticsRoutes.js**

```js
import express from "express";

import {
  getTotalRevenue,
  getOrderStats,
  getCustomerRevenue,
  getTopOrders,
} from "../controllers/analyticsController.js";

const router = express.Router();

router.get("/revenue", getTotalRevenue);
router.get("/stats", getOrderStats);
router.get("/customers", getCustomerRevenue);
router.get("/top-orders", getTopOrders);

export default router;
```

### 8. Error Handler

**middleware/errorHandler.js**

```js
const errorHandler = (err, req, res, next) => {
  console.error(err);

  res.status(500).json({
    message: "Internal Server Error",
  });
};

export default errorHandler;
```

### 9. Main App

**app.js**

```js
import express from "express";
import dotenv from "dotenv";

import connectDB from "./config/db.js";
import analyticsRoutes from "./routes/analyticsRoutes.js";
import errorHandler from "./middleware/errorHandler.js";

dotenv.config();

const app = express();

app.use(express.json());

app.use("/api/analytics", analyticsRoutes);

app.use((req, res, next) => {
  res.status(404).json({
    message: "Route not found",
  });
});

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

### 10. Environment Variables

**.env**

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
```

**.gitignore**

```text
node_modules
.env
```

---

## 🧪 11. Test with Postman

Start your server:

```bash
npm run dev
```

Base URL:

```text
http://localhost:3000/api/analytics
```

| Method | Endpoint      | Purpose                              |
| ------ | ------------- | ------------------------------------ |
| GET    | `/revenue`    | Total paid revenue                   |
| GET    | `/stats`      | Total paid orders and average amount |
| GET    | `/customers`  | Customer-wise revenue                |
| GET    | `/top-orders` | Top 5 paid orders                    |

### Sample Test Data

First create users in MongoDB:

```json
{
  "name": "Rahul",
  "email": "rahul@gmail.com"
}
```

Then create orders using their actual MongoDB user ID:

```json
{
  "customer": "USER_OBJECT_ID",
  "amount": 5000,
  "status": "paid"
}
```

Create another paid order:

```json
{
  "customer": "USER_OBJECT_ID",
  "amount": 3000,
  "status": "paid"
}
```

### Expected Revenue Response

```json
{
  "totalRevenue": 8000
}
```

### Expected Statistics Response

```json
{
  "_id": null,
  "totalOrders": 2,
  "averageAmount": 4000
}
```

---

## 🎯 12. Mini Project Interview Questions

**Q1. Why do we use aggregation instead of find()?**

To perform calculations, grouping, joining, and data analysis.

**Q2. Why do we use `$lookup`?**

To join data from another collection.

**Q3. Why do we use `$unwind` after `$lookup`?**

To convert the resulting array into separate documents.

**Q4. What happens when `$match` is placed before `$group`?**

Only matching documents are passed to the grouping stage.

**Q5. What happens if aggregation returns an empty array?**

We should handle it using a fallback value such as `result[0]?.totalRevenue || 0`.

---

## 📌 Day 14 Final Revision Checklist

- [x] Aggregation
- [x] Aggregation Pipeline
- [x] `$match`
- [x] `$group`
- [x] `$project`
- [x] `$sort` and `$limit`
- [x] `$lookup`
- [x] `$unwind`
- [x] `aggregate()` vs `find()`
- [x] Sales Analytics API project code added
- [ ] Build and test the project in Postman

**Progress: 14 / 45 Days**

**Next Day:** Day 15 – MongoDB Indexing and Performance Optimization
