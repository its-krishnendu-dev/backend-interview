# Day 13 – Mongoose Relationships

## Overview

Today I learned how to create relationships between MongoDB documents using Mongoose.

I also learned how to retrieve related documents using `populate()` and when to use references versus embedded documents.

Built a **User and Posts API** using Node.js, Express.js, MongoDB, and Mongoose.

## Topics Covered

1. What are relationships in MongoDB?
2. What is a Reference (ObjectId)?
3. What is the `ref` property?
4. What is `populate()`?
5. One-to-One Relationship
6. One-to-Many Relationship
7. Many-to-Many Relationship
8. Embedded Documents
9. References vs Embedded Documents
10. Mini Project – User and Posts API

---

# 1. What are Relationships in MongoDB?

Relationships connect documents from different collections.

Example:

A user can create multiple posts.

**Users collection:**

```js
{
  _id: "user101",
  name: "Rahul"
}
```

**Posts collection:**

```js
{
  title: "Learn Node.js",
  author: "user101"
}
```

Here, the post stores the user's ID instead of the complete user information.

### Benefits

- Avoid unnecessary data duplication.
- Connect different collections.
- Maintain data independently.
- Make data easier to manage.

---

# 2. What is a Reference (ObjectId)?

MongoDB uses ObjectId to identify documents.

Example:

```js
{
  _id: ObjectId("65a123456789abcdef123456"),
  name: "Rahul"
}
```

We can store this ID in another document.

```js
{
  title: "Learning MongoDB",
  author: ObjectId("65a123456789abcdef123456")
}
```

### Mongoose Example

```js
author: {
  type: mongoose.Schema.Types.ObjectId;
}
```

`ObjectId` defines the data type used to store another document's ID.

---

# 3. What is the ref Property?

The `ref` property tells Mongoose which model the ObjectId refers to.

Example:

```js
author: {
  type: mongoose.Schema.Types.ObjectId,
  ref: "User"
}
```

Here:

- `ObjectId` stores the user's ID.
- `ref: "User"` identifies the User model.

Important: The ref value must match the Mongoose model name.

---

# 4. What is populate()?

`populate()` retrieves referenced documents.

### Without populate()

```js
const posts = await Post.find();
```

Example result:

```js
{
  title: "Learning MongoDB",
  author: "user123"
}
```

Only the author's ID is returned.

### With populate()

```js
const posts = await Post.find().populate("author");
```

Example result:

```js
{
  title: "Learning MongoDB",
  author: {
    _id: "user123",
    name: "Rahul",
    email: "rahul@gmail.com"
  }
}
```

### Populate Specific Fields

```js
const posts = await Post.find().populate("author", "name email");
```

This returns only the selected author fields, along with `_id` by default.

Important: `populate()` does not permanently replace the ObjectId in MongoDB. It retrieves the referenced document for the query result.

---

# 5. One-to-One Relationship

One document is associated with one other document.

Example:

One User has one Profile.

### User Model

```js
const userSchema = new mongoose.Schema({
  name: String,
});
```

### Profile Model

```js
const profileSchema = new mongoose.Schema({
  age: Number,
  city: String,

  user: {
    type: mongoose.Schema.Types.ObjectId,
    ref: "User",
    required: true,
    unique: true,
  },
});
```

`unique: true` helps ensure that one User ID cannot be referenced by multiple Profile documents once the unique index is created.

Example:

```js
{
  age: 25,
  city: "Kolkata",
  user: "user101"
}
```

### Real-world Examples

- User → Profile
- Person → Passport

---

# 6. One-to-Many Relationship

One document can be associated with multiple documents.

Example:

One user can create many posts.

### Post Model

```js
const postSchema = new mongoose.Schema({
  title: String,

  content: String,

  author: {
    type: mongoose.Schema.Types.ObjectId,
    ref: "User",
    required: true,
  },
});
```

### Example Documents

**User:**

```js
{
  _id: "user101",
  name: "Rahul"
}
```

**Posts:**

```js
[
  {
    title: "Learn Node.js",
    author: "user101",
  },
  {
    title: "Learn MongoDB",
    author: "user101",
  },
  {
    title: "Learn Express",
    author: "user101",
  },
];
```

### Get Posts of One User

```js
const posts = await Post.find({
  author: userId,
});
```

### Get Posts with Author Information

```js
const posts = await Post.find({
  author: userId,
}).populate("author", "name email");
```

---

# 7. Many-to-Many Relationship

Multiple documents can be associated with multiple documents.

Example:

- One student can enroll in multiple courses.
- One course can have multiple students.

### Student Model

```js
const studentSchema = new mongoose.Schema({
  name: String,

  courses: [
    {
      type: mongoose.Schema.Types.ObjectId,
      ref: "Course",
    },
  ],
});

const Student = mongoose.model("Student", studentSchema);
```

### Course Model

```js
const courseSchema = new mongoose.Schema({
  title: String,
});

const Course = mongoose.model("Course", courseSchema);
```

### Example Student Document

```js
{
  name: "Rahul",
  courses: [
    "course101",
    "course102",
    "course103"
  ]
}
```

### Get Student with Courses

```js
const student = await Student.findById(studentId).populate("courses");
```

This retrieves the referenced course documents.

---

# 8. Embedded Documents

Embedded documents store related information directly inside another document.

Example:

A User has an address.

### User Model

```js
const userSchema = new mongoose.Schema({
  name: String,

  email: String,

  address: {
    city: String,
    state: String,
    country: String,
  },
});

const User = mongoose.model("User", userSchema);
```

### Create User

```js
const user = await User.create({
  name: "Rahul",
  email: "rahul@gmail.com",

  address: {
    city: "Kolkata",
    state: "West Bengal",
    country: "India",
  },
});
```

The complete address is stored inside the User document.

### Benefits

- No separate collection needed.
- Easy to retrieve related information.
- Related data can be read together.
- Useful for small, closely related data.

---

# 9. References vs Embedded Documents

| Feature          | References                 | Embedded Documents   |
| ---------------- | -------------------------- | -------------------- |
| Storage          | Separate documents         | Same document        |
| ObjectId         | Used                       | Not required         |
| Populate         | Supported                  | Not required         |
| Data duplication | Can reduce duplication     | May duplicate data   |
| Best for         | Shared or independent data | Closely related data |
| Example          | User → Orders              | User → Address       |

### When to Use References?

- User and Orders
- Student and Courses
- Post and Author
- Product and Category

### When to Use Embedded Documents?

- User and Address
- Product and Specifications
- Order and Order Items

The best choice depends on document size, access patterns, update frequency, and whether the related data is shared.

---

# 10. Mini Project – User and Posts API

## Project Description

Built a User and Posts API where:

1. Users can be created.
2. Users can create multiple posts.
3. Each post belongs to one user.
4. All posts can be retrieved.
5. Author details can be retrieved using `populate()`.

## Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- Postman

## Project Structure

```text
day-13/
├── config/
│   └── db.js
├── models/
│   ├── User.js
│   └── Post.js
├── controllers/
│   ├── userController.js
│   └── postController.js
├── routes/
│   ├── userRoutes.js
│   └── postRoutes.js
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

Configure `package.json`:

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

## 3. User Model

**models/User.js**

```js
import mongoose from "mongoose";

const userSchema = new mongoose.Schema(
  {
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
  },
  {
    timestamps: true,
  },
);

const User = mongoose.model("User", userSchema);

export default User;
```

## 4. Post Model

**models/Post.js**

```js
import mongoose from "mongoose";

const postSchema = new mongoose.Schema(
  {
    title: {
      type: String,
      required: true,
    },

    content: {
      type: String,
      required: true,
    },

    author: {
      type: mongoose.Schema.Types.ObjectId,
      ref: "User",
      required: true,
    },
  },
  {
    timestamps: true,
  },
);

const Post = mongoose.model("Post", postSchema);

export default Post;
```

## 5. User Controller

**controllers/userController.js**

```js
import User from "../models/User.js";

// Create User
export const createUser = async (req, res) => {
  try {
    const user = await User.create({
      name: req.body.name,
      email: req.body.email,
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
```

## 6. Post Controller

**controllers/postController.js**

```js
import Post from "../models/Post.js";
import User from "../models/User.js";
import mongoose from "mongoose";

// Create Post
export const createPost = async (req, res) => {
  try {
    const { title, content, author } = req.body;

    const user = await User.findById(author);

    if (!user) {
      return res.status(404).json({
        success: false,
        message: "User not found",
      });
    }

    const post = await Post.create({
      title,
      content,
      author,
    });

    res.status(201).json({
      success: true,
      message: "Post created successfully",
      data: post,
    });
  } catch (error) {
    res.status(400).json({
      success: false,
      message: error.message,
    });
  }
};

// Get All Posts
export const getPosts = async (req, res) => {
  try {
    const posts = await Post.find();

    res.status(200).json({
      success: true,
      data: posts,
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: error.message,
    });
  }
};

// Get Posts with Author Details
export const getPostsWithAuthor = async (req, res) => {
  try {
    const posts = await Post.find().populate("author", "name email");

    res.status(200).json({
      success: true,
      data: posts,
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: error.message,
    });
  }
};

// Get Posts of One User
export const getUserPosts = async (req, res) => {
  try {
    const { userId } = req.params;

    if (!mongoose.Types.ObjectId.isValid(userId)) {
      return res.status(400).json({
        success: false,
        message: "Invalid user ID",
      });
    }

    const posts = await Post.find({
      author: userId,
    }).populate("author", "name email");

    res.status(200).json({
      success: true,
      data: posts,
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: error.message,
    });
  }
};
```

## 7. User Routes

**routes/userRoutes.js**

```js
import express from "express";

import { createUser, getUsers } from "../controllers/userController.js";

const router = express.Router();

router.post("/", createUser);

router.get("/", getUsers);

export default router;
```

## 8. Post Routes

**routes/postRoutes.js**

```js
import express from "express";

import {
  createPost,
  getPosts,
  getPostsWithAuthor,
  getUserPosts,
} from "../controllers/postController.js";

const router = express.Router();

router.post("/", createPost);

router.get("/", getPosts);

router.get("/with-author", getPostsWithAuthor);

router.get("/user/:userId", getUserPosts);

export default router;
```

## 9. Main Application

**app.js**

```js
import express from "express";
import dotenv from "dotenv";

import connectDB from "./config/db.js";

import userRoutes from "./routes/userRoutes.js";
import postRoutes from "./routes/postRoutes.js";

dotenv.config();

const app = express();

app.use(express.json());

app.get("/", (req, res) => {
  res.send("Day 13 User and Posts API is running!");
});

app.use("/api/users", userRoutes);
app.use("/api/posts", postRoutes);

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

## 10. Environment Variables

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
http://localhost:3000
```

### Test 1: Create User

**POST** `/api/users`

Request Body:

```json
{
  "name": "Rahul",
  "email": "rahul@gmail.com"
}
```

Expected: `201 Created`

Save the returned user `_id` for the next request.

### Test 2: Get All Users

**GET** `/api/users`

Expected: `200 OK`

### Test 3: Create Post

**POST** `/api/posts`

Request Body:

```json
{
  "title": "Learning MongoDB",
  "content": "Today I learned Mongoose relationships.",
  "author": "PASTE_USER_ID_HERE"
}
```

Expected: `201 Created`

The author field stores the User ObjectId.

### Test 4: Get All Posts

**GET** `/api/posts`

Expected: `200 OK`

The response contains the author ID.

### Test 5: Get Posts with Author Details

**GET** `/api/posts/with-author`

Expected: `200 OK`

The response includes populated author information.

### Test 6: Get Posts of One User

**GET** `/api/posts/user/USER_ID`

Expected: `200 OK`

Returns only posts created by that user.

### Test 7: Invalid User ID

Try creating a post with an ID that does not belong to any User.

Expected: `404 Not Found`

---

# 12. Important Interview Questions

**Q1. What are relationships in MongoDB?**

Relationships connect documents from different collections or related data within a document.

**Q2. What is ObjectId?**

ObjectId is a MongoDB data type commonly used as a unique document identifier.

**Q3. What is ref in Mongoose?**

The `ref` property identifies the Mongoose model referenced by an ObjectId field.

**Q4. What is populate()?**

`populate()` retrieves referenced documents and includes their data in the query result.

**Q5. Does populate() permanently change the database document?**

No. It retrieves referenced documents for the query result.

**Q6. What is One-to-One?**

One document is associated with one other document.

Example: User and Profile.

**Q7. What is One-to-Many?**

One document is associated with multiple documents.

Example: User and Posts.

**Q8. What is Many-to-Many?**

Multiple documents can be associated with multiple documents.

Example: Students and Courses.

**Q9. What are Embedded Documents?**

Related data stored directly inside another document.

**Q10. References vs Embedded Documents?**

References store IDs in separate documents. Embedded documents store related data inside the same document.

**Q11. What happens if a referenced User is deleted?**

The referencing Post may still contain the old ObjectId. Mongoose does not automatically delete related documents.

**Q12. Can populate() select specific fields?**

Yes.

```js
Post.find().populate("author", "name email");
```

---

# 13. Important Learning Notes

- `ObjectId` stores a document ID.
- `ref` identifies the referenced model.
- `populate()` retrieves referenced documents.
- One-to-One: User → Profile.
- One-to-Many: User → Posts.
- Many-to-Many: Students → Courses.
- Embedded documents store related data in the same document.
- References are useful for shared or independently managed data.
- Embedded documents are useful for closely related data.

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
- [x] Day 13 – Mongoose Relationships
- [ ] Day 14 – Mongoose Aggregation

\*\*Course Progress: 13/
