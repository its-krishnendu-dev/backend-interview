# Day 9 – MongoDB Fundamentals & User Management API

## 📚 Day 9 Learning Objectives

Today I learned MongoDB fundamentals and how to connect a Node.js backend with MongoDB.

### Topics Covered

- What is MongoDB?
- SQL vs NoSQL
- Database, Collection and Document
- JSON vs BSON
- MongoDB Atlas
- MongoDB Compass
- Connecting Node.js with MongoDB
- MongoDB CRUD Operations
- MongoDB Queries
- Mini Project – User Management API

---

## 1. What is MongoDB?

MongoDB is a NoSQL, document-oriented database that stores data in flexible BSON documents instead of traditional relational tables.

### Example

```json
{
  "_id": "65a123456789",
  "name": "Rahul",
  "email": "rahul@gmail.com",
  "age": 25
}
```

### Benefits of MongoDB

- Flexible data structure.
- Stores data in BSON documents.
- Supports scalability.
- Works well with Node.js applications.
- Provides persistent data storage.

---

## 2. SQL vs NoSQL

| SQL                   | NoSQL                                        |
| --------------------- | -------------------------------------------- |
| Stores data in tables | Stores data in documents or other structures |
| Rows and columns      | Documents and collections                    |
| Usually fixed schema  | Flexible schema                              |
| MySQL, PostgreSQL     | MongoDB, CouchDB                             |

### Example

SQL:

| id  | name  | age |
| --- | ----- | --- |
| 1   | Rahul | 25  |
| 2   | Amit  | 30  |

MongoDB:

```js
{
  name: "Rahul",
  age: 25
}

{
  name: "Amit",
  age: 30
}
```

---

## 3. Database, Collection and Document

MongoDB has three important building blocks.

| MongoDB    | SQL Equivalent |
| ---------- | -------------- |
| Database   | Database       |
| Collection | Table          |
| Document   | Row            |
| Field      | Column         |

### Example Structure

```text
Database: ecommerce
    |
    └── Collection: users
            |
            ├── Document 1: Rahul
            ├── Document 2: Amit
            └── Document 3: Priya
```

---

## 4. JSON vs BSON

### JSON

JSON stands for JavaScript Object Notation.

It is a text-based format used to exchange data between frontend and backend.

```json
{
  "name": "Rahul",
  "age": 25,
  "isActive": true
}
```

### BSON

BSON stands for Binary JSON.

MongoDB uses BSON to store documents internally.

BSON supports additional data types such as:

- ObjectId
- Date
- Binary data
- 64-bit integers

| JSON                            | BSON                           |
| ------------------------------- | ------------------------------ |
| Text-based                      | Binary-encoded                 |
| Human-readable                  | Not directly human-readable    |
| Limited data types              | Supports additional data types |
| Commonly used for data exchange | Used internally by MongoDB     |

---

## 5. MongoDB Atlas

MongoDB Atlas is a cloud-based MongoDB database service.

### Benefits

- Cloud database hosting.
- Database management.
- Backup support.
- Security configuration.
- Access from backend applications.

Website: https://www.mongodb.com/cloud/atlas

### MongoDB Connection String

```text
mongodb+srv://username:password@cluster.mongodb.net/ecommerce
```

Never upload your database credentials to GitHub.

---

## 6. MongoDB Compass

MongoDB Compass is a graphical user interface (GUI) used to view and manage MongoDB databases.

### Features

- View databases.
- View collections.
- Insert documents.
- Update documents.
- Delete documents.
- Run database queries.

Website: https://www.mongodb.com/products/tools/compass

### Atlas vs Compass

| MongoDB Atlas          | MongoDB Compass                    |
| ---------------------- | ---------------------------------- |
| Cloud database service | GUI database tool                  |
| Hosts databases        | Manages and inspects data visually |
| Cloud dashboard        | Desktop application                |

---

## 7. Connecting Node.js with MongoDB

### Install Dependencies

```bash
npm init -y
npm install express mongodb dotenv
```

Add the following to `package.json`:

```json
{
  "type": "module",
  "scripts": {
    "start": "node app.js"
  }
}
```

### config/db.js

```js
import { MongoClient } from "mongodb";
import dotenv from "dotenv";

dotenv.config();

const client = new MongoClient(process.env.MONGO_URI);

let db;

const connectDB = async () => {
  try {
    await client.connect();

    db = client.db("userManagement");

    console.log("MongoDB Connected Successfully");
  } catch (error) {
    console.error("MongoDB Connection Error:", error);
    throw error;
  }
};

export const getDB = () => db;

export default connectDB;
```

### Important Methods

| Method           | Purpose                |
| ---------------- | ---------------------- |
| MongoClient      | Creates MongoDB client |
| client.connect() | Connects to MongoDB    |
| client.db()      | Selects a database     |
| db.collection()  | Selects a collection   |

---

## 8. MongoDB CRUD Operations

CRUD means Create, Read, Update and Delete.

Assume:

```js
const db = client.db("ecommerce");
const users = db.collection("users");
```

### CREATE – insertOne()

```js
await users.insertOne({
  name: "Rahul",
  age: 25,
});
```

### READ – find()

```js
const allUsers = await users.find().toArray();
```

### READ – findOne()

```js
const user = await users.findOne({
  name: "Rahul",
});
```

### UPDATE – updateOne()

```js
await users.updateOne({ name: "Rahul" }, { $set: { age: 26 } });
```

### DELETE – deleteOne()

```js
await users.deleteOne({
  name: "Rahul",
});
```

### CRUD Summary

| Operation | MongoDB Method    |
| --------- | ----------------- |
| Create    | insertOne()       |
| Read      | find(), findOne() |
| Update    | updateOne()       |
| Delete    | deleteOne()       |

---

## 9. MongoDB Queries

MongoDB queries help retrieve documents based on specific conditions.

### Sample Users

```js
[
  { name: "Rahul", age: 25, city: "Kolkata" },
  { name: "Amit", age: 30, city: "Delhi" },
  { name: "Priya", age: 22, city: "Kolkata" },
  { name: "Arun", age: 28, city: "Mumbai" },
];
```

### Find All

```js
await users.find().toArray();
```

### Find by Condition

```js
await users
  .find({
    city: "Kolkata",
  })
  .toArray();
```

### Comparison Operators

| Operator | Meaning                       |
| -------- | ----------------------------- |
| $gt      | Greater than                  |
| $lt      | Less than                     |
| $gte     | Greater than or equal         |
| $lte     | Less than or equal            |
| $ne      | Not equal                     |
| $in      | Matches any value in an array |

Example:

```js
await users
  .find({
    age: { $gt: 25 },
  })
  .toArray();
```

### AND Condition

```js
await users
  .find({
    city: "Kolkata",
    age: { $gt: 20 },
  })
  .toArray();
```

### OR Condition

```js
await users
  .find({
    $or: [{ city: "Kolkata" }, { city: "Delhi" }],
  })
  .toArray();
```

### Sorting

Ascending:

```js
await users.find().sort({ age: 1 }).toArray();
```

Descending:

```js
await users.find().sort({ age: -1 }).toArray();
```

### Limit

```js
await users.find().limit(2).toArray();
```

---

# 10. Mini Project – User Management API

## Project Description

Build a REST API using:

- Node.js
- Express.js
- MongoDB Native Driver
- MongoDB Atlas
- Postman

### Project Features

- Create a user.
- Get all users.
- Get user by ID.
- Update user.
- Delete user.

### Project Structure

```text
day-9/
│
├── config/
│   └── db.js
│
├── controllers/
│   └── userController.js
│
├── routes/
│   └── userRoutes.js
│
├── .env
├── .gitignore
├── app.js
└── package.json
```

### config/db.js

```js
import { MongoClient } from "mongodb";
import dotenv from "dotenv";

dotenv.config();

const client = new MongoClient(process.env.MONGO_URI);

let db;

const connectDB = async () => {
  try {
    await client.connect();

    db = client.db("userManagement");

    console.log("MongoDB Connected Successfully");
  } catch (error) {
    console.error("MongoDB Connection Error:", error);
    throw error;
  }
};

export const getDB = () => db;

export default connectDB;
```

### controllers/userController.js

```js
import { getDB } from "../config/db.js";
import { ObjectId } from "mongodb";

// CREATE USER
export const createUser = async (req, res, next) => {
  try {
    const { name, email, age } = req.body;

    if (!name || !email || age === undefined) {
      return res.status(400).json({
        message: "Name, email and age are required",
      });
    }

    const db = getDB();
    const users = db.collection("users");

    const result = await users.insertOne({
      name,
      email,
      age: Number(age),
    });

    res.status(201).json({
      message: "User created successfully",
      userId: result.insertedId,
    });
  } catch (error) {
    next(error);
  }
};

// GET ALL USERS
export const getUsers = async (req, res, next) => {
  try {
    const db = getDB();

    const users = await db.collection("users").find().toArray();

    res.status(200).json(users);
  } catch (error) {
    next(error);
  }
};

// GET USER BY ID
export const getUserById = async (req, res, next) => {
  try {
    const { id } = req.params;

    if (!ObjectId.isValid(id)) {
      return res.status(400).json({
        message: "Invalid user ID",
      });
    }

    const db = getDB();

    const user = await db.collection("users").findOne({
      _id: new ObjectId(id),
    });

    if (!user) {
      return res.status(404).json({
        message: "User not found",
      });
    }

    res.status(200).json(user);
  } catch (error) {
    next(error);
  }
};

// UPDATE USER
export const updateUser = async (req, res, next) => {
  try {
    const { id } = req.params;

    if (!ObjectId.isValid(id)) {
      return res.status(400).json({
        message: "Invalid user ID",
      });
    }

    const { name, email, age } = req.body;

    const updateData = {};

    if (name !== undefined) updateData.name = name;
    if (email !== undefined) updateData.email = email;
    if (age !== undefined) updateData.age = Number(age);

    if (Object.keys(updateData).length === 0) {
      return res.status(400).json({
        message: "Provide at least one field to update",
      });
    }

    const db = getDB();

    const result = await db
      .collection("users")
      .updateOne({ _id: new ObjectId(id) }, { $set: updateData });

    if (result.matchedCount === 0) {
      return res.status(404).json({
        message: "User not found",
      });
    }

    res.status(200).json({
      message: "User updated successfully",
    });
  } catch (error) {
    next(error);
  }
};

// DELETE USER
export const deleteUser = async (req, res, next) => {
  try {
    const { id } = req.params;

    if (!ObjectId.isValid(id)) {
      return res.status(400).json({
        message: "Invalid user ID",
      });
    }

    const db = getDB();

    const result = await db.collection("users").deleteOne({
      _id: new ObjectId(id),
    });

    if (result.deletedCount === 0) {
      return res.status(404).json({
        message: "User not found",
      });
    }

    res.status(200).json({
      message: "User deleted successfully",
    });
  } catch (error) {
    next(error);
  }
};
```

### routes/userRoutes.js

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

### app.js

```js
import express from "express";

import connectDB from "./config/db.js";
import userRoutes from "./routes/userRoutes.js";

const app = express();

app.use(express.json());

app.get("/", (req, res) => {
  res.send("User Management API is running");
});

app.use("/api/users", userRoutes);

// 404 Handler
app.use((req, res) => {
  res.status(404).json({
    message: "Route not found",
  });
});

// Error Handler
app.use((err, req, res, next) => {
  console.error(err);

  res.status(500).json({
    message: "Internal Server Error",
  });
});

const startServer = async () => {
  try {
    await connectDB();

    app.listen(3000, () => {
      console.log("Server running on port 3000");
    });
  } catch (error) {
    console.error("Unable to start server:", error);
    process.exit(1);
  }
};

startServer();
```

### .env

```env
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net
```

Replace the example connection string with your actual MongoDB Atlas connection string.

### .gitignore

```text
node_modules/
.env
```

---

## 11. Postman API Testing

Base URL:

```text
http://localhost:3000
```

| Method | Endpoint       | Description    |
| ------ | -------------- | -------------- |
| POST   | /api/users     | Create user    |
| GET    | /api/users     | Get all users  |
| GET    | /api/users/:id | Get user by ID |
| PATCH  | /api/users/:id | Update user    |
| DELETE | /api/users/:id | Delete user    |

### Create User – POST

URL:

```text
http://localhost:3000/api/users
```

Body → raw → JSON

```json
{
  "name": "Rahul",
  "email": "rahul@gmail.com",
  "age": 25
}
```

Expected status: `201 Created`

### Get All Users – GET

```text
http://localhost:3000/api/users
```

Expected status: `200 OK`

### Get User By ID – GET

```text
http://localhost:3000/api/users/USER_ID
```

Expected status: `200 OK`

### Update User – PATCH

```text
http://localhost:3000/api/users/USER_ID
```

Body:

```json
{
  "age": 26
}
```

Expected status: `200 OK`

### Delete User – DELETE

```text
http://localhost:3000/api/users/USER_ID
```

Expected status: `200 OK`

---

## 12. Interview Questions – Day 9

**Q1. What is MongoDB?**

MongoDB is a NoSQL, document-oriented database that stores data in BSON documents.

**Q2. What is the difference between SQL and NoSQL?**

SQL stores data in tables, while NoSQL databases can store data in flexible structures such as documents.

**Q3. What is a collection?**

A collection is a group of related documents in MongoDB.

**Q4. What is BSON?**

BSON is a binary-encoded data format used by MongoDB to store documents.

**Q5. What is MongoDB Atlas?**

MongoDB Atlas is a cloud-based MongoDB database service.

**Q6. What is MongoDB Compass?**

MongoDB Compass is a graphical interface used to view and manage MongoDB databases.

**Q7. How do you connect Node.js with MongoDB?**

We can use MongoDB Native Driver and `MongoClient.connect()`.

**Q8. Difference between find() and findOne()?**

`find()` returns a cursor for matching documents, while `findOne()` returns one matching document.

**Q9. What is $set?**

`$set` is an update operator used to modify specific fields in a document.

**Q10. Difference between insertOne() and insertMany()?**

`insertOne()` inserts one document, while `insertMany()` inserts multiple documents.

---

## 13. Day 9 Important Notes

- MongoDB is a NoSQL database.
- MongoDB stores documents in BSON format.
- Collections contain documents.
- Atlas is used for cloud database hosting.
- Compass is used for visual database management.
- MongoClient connects Node.js to MongoDB.
- CRUD means Create, Read, Update and Delete.
- `$gt` means greater than.
- `$lt` means less than.
- `$set` updates specific fields.
- `ObjectId` uniquely identifies MongoDB documents.

### Security Notes

- Never upload `.env` files to GitHub.
- Never expose database credentials.
- Validate incoming request data.
- Use proper error handling.
- Hash passwords before storing them in real applications.

---

## 14. Day 9 Progress

| Day   | Topic                       | Status    |
| ----- | --------------------------- | --------- |
| Day 1 | Node.js Fundamentals        | Completed |
| Day 2 | Node.js Core Modules        | Completed |
| Day 3 | HTTP & Node.js Server       | Completed |
| Day 4 | Express.js Fundamentals     | Completed |
| Day 5 | Express Middleware          | Completed |
| Day 6 | Router, Controllers & MVC   | Completed |
| Day 7 | REST API & CRUD             | Completed |
| Day 8 | Error Handling & Validation | Completed |
| Day 9 | MongoDB Fundamentals        | Completed |

**Overall Progress: 9 / 45 Days**

🎯 Next Goal: Day 10 – MongoDB CRUD in Depth and Practical Database Operations.

---

## Conclusion

Today I learned MongoDB fundamentals, SQL vs NoSQL, BSON, MongoDB Atlas, MongoDB Compass, database connections, CRUD operations and MongoDB queries.

I also practiced building a User Management REST API using Node.js, Express.js and MongoDB Native Driver.

**#NodeJS #MongoDB #ExpressJS #BackendDevelopment #MERNStack #LearningInPublic**
