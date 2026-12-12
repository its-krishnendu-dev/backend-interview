# Day 2 — Node.js Core Concepts

Today I learned important built-in modules and global objects in Node.js as part of my MERN Backend Development journey.

## 📚 Topics Covered

1. Path Module (`node:path`)
2. OS Module (`node:os`)
3. Events Module (`node:events`)
4. EventEmitter in Depth
5. Buffer in Node.js
6. Process Object
7. Environment Variables (`process.env`)
8. Node.js Global Objects

---

## 1. Path Module (`node:path`)

The Path module is a built-in Node.js module used to work with file and directory paths.

### Import

```js
import path from 'node:path';
```

### Important Methods

| Method | Description |
|---|---|
| `path.basename()` | Returns the file name |
| `path.dirname()` | Returns the directory name |
| `path.extname()` | Returns the file extension |
| `path.join()` | Joins multiple path segments |
| `path.resolve()` | Creates an absolute path |

### Example

```js
import path from 'node:path';

const filePath = 'uploads/profile/photo.png';

console.log(path.basename(filePath));
console.log(path.dirname(filePath));
console.log(path.extname(filePath));

console.log(path.join('uploads', 'documents', 'resume.pdf'));

console.log(path.resolve('uploads/photo.png'));
```

### Backend Use Case

- Handling file uploads.
- Creating file paths.
- Managing files and directories.

---

## 2. OS Module (`node:os`)

The OS module provides information about the operating system and computer hardware.

### Import

```js
import os from 'node:os';
```

### Important Methods

| Method | Description |
|---|---|
| `os.platform()` | Returns operating system platform |
| `os.arch()` | Returns CPU architecture |
| `os.hostname()` | Returns computer hostname |
| `os.totalmem()` | Returns total system memory in bytes |
| `os.freemem()` | Returns available system memory in bytes |
| `os.cpus()` | Returns CPU information |
| `os.uptime()` | Returns system uptime in seconds |
| `os.homedir()` | Returns home directory |

### Example

```js
import os from 'node:os';

console.log('Platform:', os.platform());
console.log('Architecture:', os.arch());
console.log('Hostname:', os.hostname());

const totalRAM = os.totalmem() / (1024 ** 3);
const freeRAM = os.freemem() / (1024 ** 3);

console.log('Total RAM:', totalRAM.toFixed(2), 'GB');
console.log('Free RAM:', freeRAM.toFixed(2), 'GB');

console.log('System Uptime:', os.uptime() / 3600, 'hours');
```

### Backend Use Case

- Monitoring server resources.
- Checking operating system information.
- Understanding server hardware.

---

## 3. Events Module (`node:events`)

Node.js uses an event-driven architecture.

An event represents something that happens in an application, such as:

- User registration.
- User login.
- Order placement.
- Payment completion.

### Import

```js
import EventEmitter from 'node:events';
```

### Creating an EventEmitter

```js
import EventEmitter from 'node:events';

const emitter = new EventEmitter();

emitter.on('userRegistered', (username) => {
    console.log(`${username} registered successfully`);
});

emitter.emit('userRegistered', 'Krishnendu');
```

### Important Methods

| Method | Description |
|---|---|
| `on()` | Registers an event listener |
| `emit()` | Triggers an event |
| `once()` | Executes a listener only once |
| `off()` | Removes a specific listener |

### Backend Use Case

When a user registers:

- Send a welcome email.
- Save user activity.
- Send a notification.

These can be separate listeners for the same event.

---

## 4. EventEmitter in Depth

Multiple listeners can listen to the same event.

### Example

```js
import EventEmitter from 'node:events';

const emitter = new EventEmitter();

emitter.on('orderPlaced', () => {
    console.log('Order confirmation email sent');
});

emitter.on('orderPlaced', () => {
    console.log('Order activity saved');
});

function sendNotification() {
    console.log('Notification has been sent');
}

emitter.on('orderPlaced', sendNotification);

emitter.emit('orderPlaced');

emitter.off('orderPlaced', sendNotification);

emitter.emit('orderPlaced');

console.log(emitter.listenerCount('orderPlaced'));
```

### Important Methods

| Method | Description |
|---|---|
| `on()` | Adds a listener |
| `once()` | Adds a one-time listener |
| `off()` | Removes a specific listener |
| `removeAllListeners()` | Removes listeners |
| `listenerCount()` | Returns the number of listeners |

### Important Interview Point

EventEmitter listeners execute synchronously by default and in registration order.

EventEmitter itself does not make a task asynchronous.

---

## 5. Buffer in Node.js

Buffer is a global class in Node.js used to handle binary data.

Binary data includes:

- Images.
- Videos.
- Audio.
- PDF files.
- Network data.

### Creating a Buffer

```js
const data = Buffer.from('Learning Node.js Backend');

console.log(data);

console.log(data.toString());

console.log(data.length);
```

### Buffer.alloc()

Creates a buffer of a specified size, initialized with zeroes.

```js
const data = Buffer.alloc(10);

console.log(data);
```

### Important Methods

| Method | Description |
|---|---|
| `Buffer.from()` | Creates a buffer from existing data |
| `Buffer.alloc()` | Creates a zero-initialized buffer |
| `buffer.toString()` | Converts buffer data into a string |
| `buffer.length` | Returns buffer size in bytes |

### Buffer vs String

| String | Buffer |
|---|---|
| Represents text | Represents binary data |
| Measures UTF-16 code units with `.length` | Measures bytes with `.length` |
| Used for text processing | Used for binary data processing |

### Backend Use Case

- File uploads.
- Image processing.
- Reading PDF files.
- Handling network streams.

---

## 6. Process Object

The process object is a global object in Node.js that provides information about and control over the currently running Node.js process.

No import is required.

### Important Properties and Methods

| Property / Method | Description |
|---|---|
| `process.version` | Node.js version |
| `process.platform` | Operating system platform |
| `process.arch` | CPU architecture |
| `process.cwd()` | Current working directory |
| `process.pid` | Current process ID |
| `process.argv` | Command-line arguments |
| `process.env` | Environment variables |
| `process.exit()` | Terminates the process |

### Example

```js
console.log('Node Version:', process.version);

console.log('Platform:', process.platform);

console.log('Architecture:', process.arch);

console.log('Current Directory:', process.cwd());

console.log('Process ID:', process.pid);

console.log('Arguments:', process.argv);
```

### Command-Line Arguments

Run:

```bash
node process-demo.js Krishnendu Backend
```

Node.js receives the command-line arguments through `process.argv`.

### Backend Use Case

- Reading command-line arguments.
- Accessing environment variables.
- Checking application runtime information.
- Handling application shutdown.

---

## 7. Environment Variables (`process.env`)

Environment variables are configuration values stored outside the application source code.

They help protect sensitive information and manage different application environments.

### Why Use Environment Variables?

Examples:

- MongoDB connection URL.
- JWT secret.
- API keys.
- Server port.
- Application environment.

### Installing dotenv

```bash
npm install dotenv
```

### Creating a `.env` File

```env
PORT=5000
NODE_ENV=development
DB_URL=mongodb://localhost:27017/myapp
JWT_SECRET=my_secret_key
```

### Accessing Environment Variables

```js
import dotenv from 'dotenv';

dotenv.config();

console.log(process.env.PORT);
console.log(process.env.NODE_ENV);
console.log(process.env.DB_URL);
```

### Using Environment Variables in a Backend

```js
const PORT = Number(process.env.PORT) || 3000;

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

### Important Security Point

Add `.env` to `.gitignore` to prevent accidentally uploading secrets to GitHub.

```gitignore
node_modules/
.env
```

Never commit real database credentials, API keys, or JWT secrets.

---

## 8. Node.js Global Objects

Global objects are objects and functions available throughout a Node.js application without importing them.

### Important Global Objects

| Global | Description |
|---|---|
| `console` | Prints output |
| `process` | Provides process information |
| `Buffer` | Handles binary data |
| `global` | Global namespace |
| `setTimeout()` | Executes callback after a delay |
| `setInterval()` | Repeats callback at intervals |
| `setImmediate()` | Schedules callback for a later event-loop phase |

### CommonJS vs ES Modules

In CommonJS, Node.js provides:

```js
console.log(__dirname);
console.log(__filename);
```

In ES Modules, these are not available automatically.

We can recreate them using:

```js
import { fileURLToPath } from 'node:url';
import path from 'node:path';

const __filename = fileURLToPath(import.meta.url);

const __dirname = path.dirname(__filename);

console.log(__filename);
console.log(__dirname);
```

### Global Object Example

```js
global.appName = 'MERN Backend';

console.log(global.appName);
```

### Backend Use Case

- Managing file paths.
- Handling binary data.
- Debugging applications.
- Managing runtime operations.

---

## 🎯 Day 2 Key Learnings

Today I learned:

- How to manage file paths using the Path module.
- How to retrieve operating system information using the OS module.
- How Node.js handles events using EventEmitter.
- How multiple event listeners work.
- How to handle binary data using Buffer.
- How to access process information.
- How to manage environment variables securely.
- How Node.js global objects work.

## 💻 Technologies Used

- Node.js
- JavaScript ES Modules
- Built-in Node.js modules
- dotenv

## 🚀 Learning Progress

**Day 2 — Node.js Core: Concepts Covered (8/8)**

Continuing my journey toward becoming a MERN Stack Backend Developer.

#MERNStack #NodeJS #BackendDevelopment #JavaScript #LearningJourney