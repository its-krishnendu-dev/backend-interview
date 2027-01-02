# Day 17 – Advanced JWT Authentication API

## 1. Project Overview

Build an Advanced Authentication API using Node.js, Express, MongoDB, and JWT.

### Features

- User Registration
- User Login
- Access Token generation
- Refresh Token generation
- Refresh Token Rotation
- Secure HttpOnly Cookie
- Logout from current device
- Logout from all devices
- Multiple-device session management
- Protected routes

## 2. Project Structure

```text
day-17-advanced-auth/
│
├── config/
│   └── db.js
│
├── models/
│   ├── User.js
│   └── Session.js
│
├── controllers/
│   ├── authController.js
│   └── sessionController.js
│
├── middleware/
│   └── authMiddleware.js
│
├── routes/
│   ├── authRoutes.js
│   └── sessionRoutes.js
│
├── utils/
│   └── generateTokens.js
│
├── .env
├── .gitignore
├── app.js
└── package.json
```

## 3. Install Dependencies

```bash
npm init -y

npm install express mongoose dotenv bcrypt jsonwebtoken cookie-parser cors helmet express-rate-limit

npm install nodemon --save-dev
```

Add this to package.json:

```json
{
  "type": "module",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  }
}
```

## 4. Environment Variables

**.env**

```env
PORT=5000
NODE_ENV=development

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_access_token_secret
REFRESH_TOKEN_SECRET=your_refresh_token_secret
```

Never upload `.env` to GitHub.

## 5. Database Connection

**config/db.js**

```js
import mongoose from "mongoose";

const connectDB = async () => {
  try {
    await mongoose.connect(process.env.MONGO_URI);
    console.log("MongoDB connected");
  } catch (error) {
    console.log(error.message);
    process.exit(1);
  }
};

export default connectDB;
```

## 6. User Model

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
    },

    password: {
      type: String,
      required: true,
      select: false,
    },
  },
  { timestamps: true },
);

export default mongoose.model("User", userSchema);
```

## 7. Session Model

**models/Session.js**

```js
import mongoose from "mongoose";

const sessionSchema = new mongoose.Schema(
  {
    user: {
      type: mongoose.Schema.Types.ObjectId,
      ref: "User",
      required: true,
    },

    deviceName: {
      type: String,
      default: "Unknown Device",
    },

    refreshTokenHash: {
      type: String,
      required: true,
    },

    expiresAt: {
      type: Date,
      required: true,
    },
  },
  { timestamps: true },
);

export default mongoose.model("Session", sessionSchema);
```

**Why Session Model?**

One user can log in from multiple devices. Each device gets a separate session that can be revoked independently.

## 8. Generate Tokens

**utils/generateTokens.js**

```js
import jwt from "jsonwebtoken";

export const generateAccessToken = (userId) => {
  return jwt.sign({ userId }, process.env.JWT_SECRET, { expiresIn: "15m" });
};

export const generateRefreshToken = (userId) => {
  return jwt.sign({ userId }, process.env.REFRESH_TOKEN_SECRET, {
    expiresIn: "7d",
  });
};
```

## 9. Authentication Controller

**controllers/authController.js**

```js
import bcrypt from "bcrypt";
import jwt from "jsonwebtoken";

import User from "../models/User.js";
import Session from "../models/Session.js";

import {
  generateAccessToken,
  generateRefreshToken,
} from "../utils/generateTokens.js";

const cookieOptions = {
  httpOnly: true,
  secure: process.env.NODE_ENV === "production",
  sameSite: "strict",
  maxAge: 7 * 24 * 60 * 60 * 1000,
  path: "/",
};

// REGISTER

export const register = async (req, res) => {
  try {
    const { name, email, password } = req.body;

    if (!name || !email || !password || password.length < 8) {
      return res.status(400).json({
        message: "Provide valid registration details",
      });
    }

    const normalizedEmail = email.trim().toLowerCase();

    const existingUser = await User.findOne({
      email: normalizedEmail,
    });

    if (existingUser) {
      return res.status(409).json({
        message: "Email already registered",
      });
    }

    const hashedPassword = await bcrypt.hash(password, 12);

    await User.create({
      name,
      email: normalizedEmail,
      password: hashedPassword,
    });

    res.status(201).json({
      message: "Registration successful",
    });
  } catch (error) {
    if (error.code === 11000) {
      return res.status(409).json({
        message: "Email already registered",
      });
    }

    res.status(500).json({
      message: "Registration failed",
    });
  }
};

// LOGIN

export const login = async (req, res) => {
  try {
    const { email, password } = req.body;

    const user = await User.findOne({
      email: email?.trim().toLowerCase(),
    }).select("+password");

    if (!user || !(await bcrypt.compare(password, user.password))) {
      return res.status(401).json({
        message: "Invalid email or password",
      });
    }

    const accessToken = generateAccessToken(user._id);
    const refreshToken = generateRefreshToken(user._id);

    const refreshTokenHash = await bcrypt.hash(refreshToken, 12);

    await Session.create({
      user: user._id,
      deviceName: req.get("user-agent") || "Unknown Device",
      refreshTokenHash,
      expiresAt: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000),
    });

    res.cookie("refreshToken", refreshToken, cookieOptions);

    res.status(200).json({
      message: "Login successful",
      accessToken,
    });
  } catch (error) {
    res.status(500).json({
      message: "Login failed",
    });
  }
};

// REFRESH TOKEN

export const refresh = async (req, res) => {
  try {
    const refreshToken = req.cookies.refreshToken;

    if (!refreshToken) {
      return res.status(401).json({
        message: "Refresh token missing",
      });
    }

    const decoded = jwt.verify(refreshToken, process.env.REFRESH_TOKEN_SECRET);

    const sessions = await Session.find({
      user: decoded.userId,
      expiresAt: { $gt: new Date() },
    });

    let activeSession = null;

    for (const session of sessions) {
      if (await bcrypt.compare(refreshToken, session.refreshTokenHash)) {
        activeSession = session;
        break;
      }
    }

    if (!activeSession) {
      return res.status(401).json({
        message: "Invalid or revoked session",
      });
    }

    const newAccessToken = generateAccessToken(decoded.userId);
    const newRefreshToken = generateRefreshToken(decoded.userId);

    activeSession.refreshTokenHash = await bcrypt.hash(newRefreshToken, 12);

    activeSession.expiresAt = new Date(Date.now() + 7 * 24 * 60 * 60 * 1000);

    await activeSession.save();

    res.cookie("refreshToken", newRefreshToken, cookieOptions);

    res.status(200).json({
      message: "Token refreshed",
      accessToken: newAccessToken,
    });
  } catch (error) {
    res.status(401).json({
      message: "Invalid or expired refresh token",
    });
  }
};

// LOGOUT

export const logout = async (req, res) => {
  try {
    const refreshToken = req.cookies.refreshToken;

    if (refreshToken) {
      try {
        const decoded = jwt.verify(
          refreshToken,
          process.env.REFRESH_TOKEN_SECRET,
        );

        const sessions = await Session.find({
          user: decoded.userId,
        });

        for (const session of sessions) {
          if (await bcrypt.compare(refreshToken, session.refreshTokenHash)) {
            await Session.deleteOne({ _id: session._id });
            break;
          }
        }
      } catch {
        // Clear the cookie even if the token is invalid.
      }
    }

    res.clearCookie("refreshToken", {
      httpOnly: true,
      secure: process.env.NODE_ENV === "production",
      sameSite: "strict",
      path: "/",
    });

    res.status(200).json({
      message: "Logged out successfully",
    });
  } catch (error) {
    res.status(500).json({
      message: "Logout failed",
    });
  }
};

// LOGOUT FROM ALL DEVICES

export const logoutAll = async (req, res) => {
  try {
    await Session.deleteMany({
      user: req.user.userId,
    });

    res.clearCookie("refreshToken", {
      httpOnly: true,
      secure: process.env.NODE_ENV === "production",
      sameSite: "strict",
      path: "/",
    });

    res.status(200).json({
      message: "Logged out from all devices",
    });
  } catch (error) {
    res.status(500).json({
      message: "Logout failed",
    });
  }
};
```

## 10. Authentication Middleware

**middleware/authMiddleware.js**

```js
import jwt from "jsonwebtoken";

export const protect = (req, res, next) => {
  try {
    const authHeader = req.headers.authorization;

    if (!authHeader?.startsWith("Bearer ")) {
      return res.status(401).json({
        message: "Access token required",
      });
    }

    const token = authHeader.split(" ")[1];

    const decoded = jwt.verify(token, process.env.JWT_SECRET);

    req.user = {
      userId: decoded.userId,
    };

    next();
  } catch (error) {
    res.status(401).json({
      message: "Invalid or expired access token",
    });
  }
};
```

## 11. Session Controller

**controllers/sessionController.js**

```js
import Session from "../models/Session.js";

// GET ALL ACTIVE SESSIONS

export const getSessions = async (req, res) => {
  try {
    const sessions = await Session.find({
      user: req.user.userId,
      expiresAt: { $gt: new Date() },
    }).select("-refreshTokenHash");

    res.status(200).json({
      sessions,
    });
  } catch (error) {
    res.status(500).json({
      message: "Unable to get sessions",
    });
  }
};

// REVOKE SPECIFIC DEVICE SESSION

export const revokeSession = async (req, res) => {
  try {
    const session = await Session.findOneAndDelete({
      _id: req.params.sessionId,
      user: req.user.userId,
    });

    if (!session) {
      return res.status(404).json({
        message: "Session not found",
      });
    }

    res.status(200).json({
      message: "Device session revoked",
    });
  } catch (error) {
    res.status(500).json({
      message: "Unable to revoke session",
    });
  }
};
```

## 12. Authentication Routes

**routes/authRoutes.js**

```js
import express from "express";

import {
  register,
  login,
  refresh,
  logout,
  logoutAll,
} from "../controllers/authController.js";

import { protect } from "../middleware/authMiddleware.js";

const router = express.Router();

router.post("/register", register);
router.post("/login", login);
router.post("/refresh", refresh);
router.post("/logout", logout);
router.post("/logout-all", protect, logoutAll);

export default router;
```

## 13. Session Routes

**routes/sessionRoutes.js**

```js
import express from "express";

import {
  getSessions,
  revokeSession,
} from "../controllers/sessionController.js";

import { protect } from "../middleware/authMiddleware.js";

const router = express.Router();

router.get("/", protect, getSessions);

router.delete("/:sessionId", protect, revokeSession);

export default router;
```

## 14. Main Application

**app.js**

```js
import express from "express";
import dotenv from "dotenv";
import cookieParser from "cookie-parser";
import helmet from "helmet";
import cors from "cors";
import rateLimit from "express-rate-limit";

import connectDB from "./config/db.js";

import authRoutes from "./routes/authRoutes.js";
import sessionRoutes from "./routes/sessionRoutes.js";

dotenv.config();

const app = express();

app.use(helmet());

app.use(
  cors({
    origin: process.env.CLIENT_URL || "http://localhost:3000",
    credentials: true,
  }),
);

app.use(express.json());
app.use(cookieParser());

const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 10,
  message: "Too many authentication requests",
});

app.use("/api/auth", authLimiter, authRoutes);
app.use("/api/sessions", sessionRoutes);

const PORT = process.env.PORT || 5000;

connectDB().then(() => {
  app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
  });
});
```

Add `CLIENT_URL` to `.env` if your frontend runs on another origin.

## 15. Postman Testing

### Register

`POST /api/auth/register`

```json
{
  "name": "Rahul",
  "email": "rahul@gmail.com",
  "password": "password123"
}
```

### Login

`POST /api/auth/login`

```json
{
  "email": "rahul@gmail.com",
  "password": "password123"
}
```

Expected:

- Access Token in response body.
- Refresh Token in HttpOnly cookie.

### Refresh Token

`POST /api/auth/refresh`

Send the saved cookie automatically through Postman.

Expected:

- New Access Token.
- New Refresh Token cookie.
- Previous Refresh Token becomes invalid.

### Get All Sessions

`GET /api/sessions`

Header:

```text
Authorization: Bearer YOUR_ACCESS_TOKEN
```

### Revoke Specific Session

`DELETE /api/sessions/SESSION_ID`

Header:

```text
Authorization: Bearer YOUR_ACCESS_TOKEN
```

### Logout

`POST /api/auth/logout`

The current device session is revoked and its cookie is cleared.

### Logout All Devices

`POST /api/auth/logout-all`

Header:

```text
Authorization: Bearer YOUR_ACCESS_TOKEN
```

All sessions belonging to the authenticated user are deleted.

## 16. Important Security Notes

1. Store Refresh Tokens as hashes in MongoDB.
2. Use HttpOnly and Secure cookies in production.
3. Use HTTPS.
4. Use different secrets for Access and Refresh Tokens.
5. Rotate Refresh Tokens after successful renewal.
6. Revoke sessions during logout.
7. Protect cookie-based endpoints against CSRF.
8. Use atomic, concurrency-safe Refresh Token rotation in production. The example above illustrates rotation but does not prevent simultaneous refresh requests from racing.
9. Consider using a unique session ID (`sid`) and token ID (`jti`) to identify sessions efficiently rather than comparing against every user's session.
10. Short-lived Access Tokens can remain valid until expiry even after Refresh Token revocation.

## 17. Project Learning Summary

| Concept          | Implementation             |
| ---------------- | -------------------------- |
| Access Token     | JWT with 15-minute expiry  |
| Refresh Token    | JWT with 7-day expiry      |
| Secure Storage   | HttpOnly Cookie            |
| Token Hashing    | bcrypt                     |
| Refresh Rotation | Replace stored hash        |
| Logout           | Delete current session     |
| Logout All       | Delete all user sessions   |
| Multiple Devices | Separate Session documents |
| Protected Routes | JWT middleware             |

## 18. Final Interview Questions

1. What is the difference between Access Token and Refresh Token?
2. Why should Refresh Tokens be rotated?
3. What is Refresh Token Revocation?
4. Why use HttpOnly Cookies?
5. Why store Refresh Token hashes in MongoDB?
6. How do you manage multiple-device login?
7. What happens if an Access Token expires?
8. Does Refresh Token revocation immediately invalidate an existing Access Token?
9. What is the difference between logout and logout from all devices?
10. How can you prevent Refresh Token reuse and concurrent rotation problems?

**Day 17 Status: Completed**
