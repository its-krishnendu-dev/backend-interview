# Day 12 – Mongoose Schema Validation & Relationships

## Overview

Today I learned how to validate data using Mongoose schemas and how to configure schema options.

I also built a **Validated User Management API** using Node.js, Express.js, and MongoDB with Mongoose.

## Topics Covered

1. What is Mongoose Validation?
2. Required Validation
3. Min and Max Validation
4. Minlength and Maxlength Validation
5. Enum Validation
6. Match Validation (Regex)
7. Custom Validation
8. Default Values
9. Schema Options and Timestamps
10. Mini Project – Validated User API

---

## 1. What is Mongoose Validation?

Mongoose validation checks whether the data follows the rules defined in a schema before saving it to MongoDB.

Example:

```js
const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true,
  },
});
```

Here, the `name` field is mandatory.

## 2. Required Validation

The `required` validator makes a field mandatory.

```js
name: {
  type: String,
  required: true
}
```

Custom error message:

```js
name: {
  type: String,
  required: [true, "Name is required"]
}
```

## 3. Min and Max Validation

Used for numeric values.

```js
age: {
  type: Number,
  min: 18,
  max: 60
}
```

- `min`: Minimum allowed number.
- `max`: Maximum allowed number.

Example: Age 17 fails validation, while age 25 passes.

## 4. Minlength and Maxlength Validation

Used for string values.

```js
name: {
  type: String,
  minlength: 3,
  maxlength: 30
}
```

- `minlength`: Minimum number of characters.
- `maxlength`: Maximum number of characters.

### Important Difference

| Validator | Used For |
| --------- | -------- |
| min       | Numbers  |
| max       | Numbers  |
| minlength | Strings  |
| maxlength | Strings  |

## 5. Enum Validation

Enum allows only predefined values.

```js
status: {
  type: String,
  enum: ["active", "inactive"]
}
```

Allowed:

- active
- inactive

Not allowed:

- blocked
- pending

## 6. Match Validation

The `match` validator checks a string against a regular expression.

Example:

```js
email: {
  type: String,
  match: /^[^\s@]+@[^\s@]+\.[^\s@]+$/
}
```

It checks the basic email format, but does not confirm that the email address actually exists.

## 7. Custom Validation

Custom validation allows us to define our own validation logic.

```js
username: {
  type: String,
  validate: {
    validator: function(value) {
      return !value.includes("admin");
    },
    message: "Username cannot contain admin"
  }
}
```

If the validator returns `false`, Mongoose generates a validation error.

## 8. Default Values

Default values are automatically assigned when a field is missing or `undefined`.

```js
status: {
  type: String,
  default: "active"
}
```

If the user does not provide a status, Mongoose assigns `"active"`.

## 9. Schema Options and Timestamps

Mongoose supports schema options to control document behavior.

Example:

```js
const userSchema = new mongoose.Schema(
  {
    name: String,
    email: String,
  },
  {
    timestamps: true,
  },
);
```

Mongoose automatically creates:

- `createdAt`: Document creation date.
- `updatedAt`: Last update date.

---

# 10. Mini Project – Validated User Management API

## Project Description

Built a User Management API using:

- Node.js
- Express.js
- MongoDB
- Mongoose

The API supports:

- Create a user
- Get all users
- Get a user by ID
- Update a user
- Delete a user
- Validate user information

## Project Structure

```text
day-12/
├── config/
│   └── db.js
├── models/
│   └── User.js
├── controllers/
│   └── userController.js
├── routes/
│   └── userRoutes.js
├── app.js
├── .env
├── .gitignore
└── package.json
```

## 1. Install Dependencies

```bash
npm init -y
npm install express mongoose dotenv
npm install --save-dev nodemon
```

In `package.json`, configure:

```json
{
  "type": "module",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  }
}
```

## 2. Database Connection

**config/db.js**

```js
import mongoose from "mongoose";

const connectDB = async () => {
  try {
    await mongoose.connect(process.env.MONGO_URI);

    console.log("MongoDB connected successfully");
  } catch (error) {
    console.error("MongoDB connection failed:", error.message);
    process.exit(1);
  }
};

export default connectDB;
```

## 3. User Model with Validation

**models/User.js**

```js
import mongoose from "mongoose";

const userSchema = new mongoose.Schema(
  {
    name: {
      type: String,
      required: true,
      minlength: 3,
      maxlength: 30,
    },

    email: {
      type: String,
      required: true,
      unique: true,
      lowercase: true,
      match: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
    },

    age: {
      type: Number,
      min: 18,
      max: 60,
    },

    status: {
      type: String,
      enum: ["active", "inactive"],
      default: "active",
    },
  },
  {
    timestamps: true,
  },
);

const User = mongoose.model("User", userSchema);

export default User;
```

## 4. User Controller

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
      status: req.body.status,
    });

    res.status(201).json({
      success: true,
      message: "User created successfully",
      data: user,
    });
  } catch (error) {
    res.status(400).json({
      success: false,
      message: error.message,
    });
  }
};

// Get All Users
export const getUsers = async (req, res) => {
  try {
    const users = await User.find();

    res.status(200).json({
      success: true,
      data: users,
    });
  } catch (error) {
    res.status(500).json({
      success: false,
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
        success: false,
        message: "User not found",
      });
    }

    res.status(200).json({
      success: true,
      data: user,
    });
  } catch (error) {
    res.status(400).json({
      success: false,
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
        success: false,
        message: "User not found",
      });
    }

    res.status(200).json({
      success: true,
      message: "User updated successfully",
      data: user,
    });
  } catch (error) {
    res.status(400).json({
      success: false,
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
        success: false,
        message: "User not found",
      });
    }

    res.status(200).json({
      success: true,
      message: "User deleted successfully",
    });
  } catch (error) {
    res.status(400).json({
      success: false,
      message: error.message,
    });
  }
};
```

## 5. User Routes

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

## 6. Main Application

**app.js**

```js
import express from "express";
import dotenv from "dotenv";

import connectDB from "./config/db.js";
import userRoutes from "./routes/userRoutes.js";

dotenv.config();

const app = express();

app.use(express.json());

app.get("/", (req, res) => {
  res.send("Day 12 Validated User API is running!");
});

app.use("/api/users", userRoutes);

app.use((req, res) => {
  res.status(404).json({
    success: false,
    message: "Route not found",
  });
});

const PORT = process.env.PORT || 3000;

const startServer = async () => {
  await connectDB();

  app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
  });
};

startServer();
```

## 7. Environment Variables

**.env**

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
```

**.gitignore**

```text
node_modules/
.env
```

Never upload your MongoDB connection string to GitHub.

---

# 11. Postman API Testing

Base URL:

```text
http://localhost:3000/api/users
```

### Create User

**POST** `/api/users`

Request Body:

```json
{
  "name": "Rahul",
  "email": "rahul@gmail.com",
  "age": 25
}
```

Expected status: `201 Created`

The default status will be `"active"`.

### Get All Users

**GET** `/api/users`

Expected status: `200 OK`

### Get User By ID

**GET** `/api/users/:id`

Expected status: `200 OK`

### Update User

**PATCH** `/api/users/:id`

Request Body:

```json
{
  "age": 30,
  "status": "inactive"
}
```

Expected status: `200 OK`

### Delete User

**DELETE** `/api/users/:id`

Expected status: `200 OK`

### Test Validation Errors

Try these request bodies:

**Invalid name:**

```json
{
  "name": "AB",
  "email": "rahul@gmail.com",
  "age": 25
}
```

Expected: Validation error because name must have at least 3 characters.

**Invalid age:**

```json
{
  "name": "Rahul",
  "email": "rahul@gmail.com",
  "age": 15
}
```

Expected: Validation error because age must be at least 18.

**Invalid status:**

```json
{
  "name": "Rahul",
  "email": "rahul@gmail.com",
  "age": 25,
  "status": "blocked"
}
```

Expected: Validation error because `blocked` is not an allowed enum value.

---

# 12. Important Interview Questions

**Q1. What is Mongoose validation?**

Mongoose validation checks whether data follows schema rules before saving it to MongoDB.

**Q2. What is the difference between min and minlength?**

- `min` is for numbers.
- `minlength` is for strings.

**Q3. What is enum validation?**

Enum restricts a field to predefined values.

**Q4. What is match validation?**

Match validates a string using a regular expression.

**Q5. What is custom validation?**

Custom validation allows developers to define their own validation logic.

**Q6. What is the purpose of default?**

Default assigns a value when a field is missing or undefined.

**Q7. What does timestamps: true do?**

It automatically creates `createdAt` and `updatedAt` fields.

**Q8. Does Mongoose run validators on update operations by default?**

Not generally. Use `runValidators: true` with supported update operations.

**Q9. What is the difference between required and unique?**

- `required` is a Mongoose validator.
- `unique` creates a MongoDB unique index; it is not a Mongoose validator.

**Q10. Why do we use schema validation?**

To prevent invalid data from being stored in the database.

---

# 13. Important Learning Notes

- Schema defines document structure.
- Validation protects data quality.
- `required` makes fields mandatory.
- `min` and `max` are for numbers.
- `minlength` and `maxlength` are for strings.
- `enum` restricts allowed values.
- `match` checks patterns.
- `default` assigns default values.
- `timestamps` tracks creation and update dates.
- Use `runValidators: true` for update validation.

## Progress Tracker

- [x] Day 1 – Node.js Fundamentals
- [x] Day 2 – Node.js Core Modules
- [x] Day 3 – HTTP Module
- [x] Day 4 – Express.js Fundamentals
- [x] Day 5 – Middleware
- [x] Day 6 – Router, Controllers and MVC
- [x] Day 7 – REST API and CRUD
- [x] Day 8 – Error Handling and Validation
- [x] Day 9 – MongoDB Fundamentals
- [x] Day 10 – MongoDB CRUD in Depth
- [x] Day 11 – Mongoose Fundamentals
- [x] Day 12 – Mongoose Schema Validation
- [ ] Day 13 – Mongoose Relationships

**Course Progress: 12/45 Days Completed**

---

**Next:** Day 13 – Mongoose Relationships (References, Embedded Documents and Populate).
