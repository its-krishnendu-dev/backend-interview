# Day 11 – Mongoose Fundamentals (MERN Backend)

## 📚 Today's Learning Topics

Today I learned Mongoose, an ODM (Object Data Modeling) library used to interact with MongoDB in Node.js applications.

### 1. What is Mongoose?

Mongoose is an ODM library for MongoDB and Node.js.

It provides:

- Schema
- Models
- Data validation
- CRUD operations
- Query methods

### 2. Native MongoDB Driver vs Mongoose

| Native MongoDB Driver           | Mongoose                      |
| ------------------------------- | ----------------------------- |
| Directly interacts with MongoDB | Uses schemas and models       |
| No built-in schema enforcement  | Schema-based validation       |
| More manual work                | Easier structured development |
| Uses collections                | Uses models                   |

### 3. Installing Mongoose

```bash
npm install mongoose dotenv
npm install --save-dev nodemon
```

### 4. What is a Schema?

A Schema defines the structure of documents in MongoDB.

Example:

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
  },

  age: {
    type: Number,
    min: 18,
  },
});
```

### 5. What is a Model?

A Model is created from a Schema and is used to perform database operations.

```js
const User = mongoose.model("User", userSchema);

export default User;
```

Remember:

- Schema = Blueprint
- Model = Database interaction tool
- Document = Actual record

### 6. Creating Documents

There are two common ways.

**Using create():**

```js
const user = await User.create({
  name: "Rahul",
  email: "rahul@gmail.com",
  age: 25,
});
```

**Using save():**

```js
const user = new User({
  name: "Rahul",
  email: "rahul@gmail.com",
  age: 25,
});

await user.save();
```

Difference:

- `User.create()` creates and saves in one step.
- `new User()` creates a document in memory.
- `user.save()` saves it to MongoDB.

### 7. Reading Documents

**find() – Get all matching documents**

```js
const users = await User.find();
```

**findOne() – Get one matching document**

```js
const user = await User.findOne({
  email: "rahul@gmail.com",
});
```

**findById() – Find using MongoDB ID**

```js
const user = await User.findById(id);
```

**Select specific fields**

```js
const users = await User.find().select("name email");
```

**Exclude password**

```js
const users = await User.find().select("-password");
```

### 8. Updating Documents

**findByIdAndUpdate()**

```js
const user = await User.findByIdAndUpdate(
  id,
  { age: 30 },
  { new: true, runValidators: true },
);
```

Important:

- `new: true` returns the updated document.
- Without it, Mongoose returns the previous document by default.
- `runValidators: true` enables schema validators during the update.

**updateOne()**

```js
const result = await User.updateOne(
  { email: "rahul@gmail.com" },
  { $set: { age: 30 } },
);

console.log(result.modifiedCount);
```

### 9. Deleting Documents

**findByIdAndDelete()**

```js
const user = await User.findByIdAndDelete(id);
```

**findOneAndDelete()**

```js
const user = await User.findOneAndDelete({
  email: "rahul@gmail.com",
});
```

**deleteOne()**

```js
const result = await User.deleteOne({
  email: "rahul@gmail.com",
});

console.log(result.deletedCount);
```

---

# 🚀 Day 11 Mini Project – User Management API

## Project Structure

```text
day-11/
│
├── config/
│   └── db.js
│
├── models/
│   └── User.js
│
├── controllers/
│   └── userController.js
│
├── routes/
│   └── userRoutes.js
│
├── middleware/
│   └── errorHandler.js
│
├── .env
├── .gitignore
├── app.js
└── package.json
```

## Step 1 – Install Dependencies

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

## Step 2 – Database Connection

**config/db.js**

```js
import mongoose from "mongoose";

const connectDB = async () => {
  try {
    await mongoose.connect(process.env.MONGO_URI);

    console.log("MongoDB connected successfully");
  } catch (error) {
    console.log("MongoDB connection failed:", error.message);
    process.exit(1);
  }
};

export default connectDB;
```

## Step 3 – Create User Model

**models/User.js**

```js
import mongoose from "mongoose";

const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true,
    trim: true,
  },

  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true,
    trim: true,
  },

  age: {
    type: Number,
    min: 18,
  },
});

const User = mongoose.model("User", userSchema);

export default User;
```

## Step 4 – Create User Controller

**controllers/userController.js**

```js
import User from "../models/User.js";

// Create User
export const createUser = async (req, res) => {
  try {
    const user = await User.create({
      name: req.body.name,
      email: req.body.email,
      age: req.body.age,
    });

    res.status(201).json({
      message: "User created successfully",
      user,
    });
  } catch (error) {
    res.status(400).json({
      message: error.message,
    });
  }
};

// Get All Users
export const getUsers = async (req, res) => {
  try {
    const users = await User.find();

    res.status(200).json(users);
  } catch (error) {
    res.status(500).json({
      message: error.message,
    });
  }
};

// Get User By ID
export const getUserById = async (req, res) => {
  try {
    const user = await User.findById(req.params.id);

    if (!user) {
      return res.status(404).json({
        message: "User not found",
      });
    }

    res.status(200).json(user);
  } catch (error) {
    res.status(400).json({
      message: error.message,
    });
  }
};

// Update User
export const updateUser = async (req, res) => {
  try {
    const user = await User.findByIdAndUpdate(req.params.id, req.body, {
      new: true,
      runValidators: true,
    });

    if (!user) {
      return res.status(404).json({
        message: "User not found",
      });
    }

    res.status(200).json({
      message: "User updated successfully",
      user,
    });
  } catch (error) {
    res.status(400).json({
      message: error.message,
    });
  }
};

// Delete User
export const deleteUser = async (req, res) => {
  try {
    const user = await User.findByIdAndDelete(req.params.id);

    if (!user) {
      return res.status(404).json({
        message: "User not found",
      });
    }

    res.status(200).json({
      message: "User deleted successfully",
      user,
    });
  } catch (error) {
    res.status(400).json({
      message: error.message,
    });
  }
};
```

## Step 5 – Create User Routes

**routes/userRoutes.js**

```js
import express from "express";

import {
  createUser,
  getUsers,
  getUserById,
  updateUser,
  deleteUser,
} from "../controllers/userController.js";

const router = express.Router();

router.post("/", createUser);

router.get("/", getUsers);

router.get("/:id", getUserById);

router.patch("/:id", updateUser);

router.delete("/:id", deleteUser);

export default router;
```

## Step 6 – Error Handler

**middleware/errorHandler.js**

```js
const errorHandler = (err, req, res, next) => {
  res.status(err.statusCode || 500).json({
    success: false,
    message: err.message || "Internal Server Error",
  });
};

export default errorHandler;
```

## Step 7 – Main Application

**app.js**

```js
import express from "express";
import dotenv from "dotenv";

import connectDB from "./config/db.js";
import userRoutes from "./routes/userRoutes.js";
import errorHandler from "./middleware/errorHandler.js";

dotenv.config();

const app = express();

app.use(express.json());

app.get("/", (req, res) => {
  res.send("Day 11 Mongoose API is running!");
});

app.use("/api/users", userRoutes);

// 404 Handler
app.use((req, res, next) => {
  const error = new Error("Route not found");
  error.statusCode = 404;
  next(error);
});

// Global Error Handler
app.use(errorHandler);

const PORT = process.env.PORT || 3000;

const startServer = async () => {
  await connectDB();

  app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
  });
};

startServer();
```

## Step 8 – Environment Variables

**.env**

```env
MONGO_URI=your_mongodb_connection_string
PORT=3000
```

**.gitignore**

```text
node_modules
.env
```

---

# 🧪 Postman API Testing

Base URL:

```text
http://localhost:3000/api/users
```

### 1. Create User

**POST** `/api/users`

Body → raw → JSON

```json
{
  "name": "Rahul",
  "email": "rahul@gmail.com",
  "age": 25
}
```

Expected status: `201 Created`

### 2. Get All Users

**GET** `/api/users`

Expected status: `200 OK`

### 3. Get User By ID

**GET** `/api/users/:id`

Expected status: `200 OK`

### 4. Update User

**PATCH** `/api/users/:id`

Body:

```json
{
  "age": 30
}
```

Expected status: `200 OK`

### 5. Delete User

**DELETE** `/api/users/:id`

Expected status: `200 OK`

### 6. Test Invalid ID

**GET** `/api/users/invalid-id`

Expected status: `400 Bad Request`

---

# 🎯 Interview Questions

1. What is Mongoose?
2. What is the difference between MongoDB Native Driver and Mongoose?
3. What is a Schema?
4. What is a Model?
5. What is a Document?
6. What is the difference between `create()` and `save()`?
7. What is the difference between `find()` and `findOne()`?
8. What is the purpose of `findById()`?
9. What does `new: true` do?
10. What is the difference between `findByIdAndDelete()` and `deleteOne()`?
11. What is `runValidators: true`?
12. Why do we use `timestamps: true`?

---

# 📝 Important Notes

- Schema defines the structure of documents.
- Model is used to interact with MongoDB collections.
- Document represents an actual database record.
- `create()` creates and saves a document.
- `find()` retrieves multiple documents.
- `findById()` retrieves a document using its ID.
- `findByIdAndUpdate()` updates a document.
- `findByIdAndDelete()` deletes a document.
- Always use `try...catch` when working with asynchronous database operations.
- Never store plain-text passwords in a real authentication system.
- `unique: true` creates a unique index; it is not a normal Mongoose validator.

---

# 📊 Course Progress

| Day     | Topic                 | Status       |
| ------- | --------------------- | ------------ |
| Day 1–8 | Node.js and Express   | ✅ Completed |
| Day 9   | MongoDB Fundamentals  | ✅ Completed |
| Day 10  | MongoDB CRUD in Depth | ✅ Completed |
| Day 11  | Mongoose Fundamentals | ✅ Completed |
| Day 12  | Next Topic            | ⏳ Pending   |

**Progress: 11/45 Days Completed**

## What I Practiced Today

- Understanding Mongoose.
- Creating Schema and Model.
- Connecting MongoDB with Mongoose.
- Performing CRUD operations.
- Building a User Management REST API.
- Testing APIs using Postman.

**Keep Practicing! 🚀**
