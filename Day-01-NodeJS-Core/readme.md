# Day 01 — Node.js Core

**MERN Backend Interview Preparation**

## Table of Contents

1. [Node.js Introduction](#1-nodejs-introduction)
2. [Node.js vs Browser](#2-nodejs-vs-browser)
3. [V8 Engine and libuv](#3-v8-engine-and-libuv)
4. [CommonJS Modules](#4-commonjs-modules)
5. [ES Modules](#5-es-modules)
6. [Built-in Modules](#6-built-in-modules)
7. [File System — Read Operations](#7-file-system--read-operations)
8. [File System — Write Operations](#8-file-system--write-operations)

---

## 1. Node.js Introduction

### Basic Example

**File: app.js**

```js
const a = 10;
const b = 20;

const result = a + b;

console.log("Krishnendu Guria");
console.log("Learning Node.js Backend");
console.log("Result:", result);
```

**Run:**

```bash
node app.js
```

**Output:**

```text
Krishnendu Guria
Learning Node.js Backend
Result: 30
```

### Important Points

- Node.js is a JavaScript runtime environment.
- It uses the V8 engine.
- It executes JavaScript outside the browser.

---

## 2. Node.js vs Browser

### Browser JavaScript

```js
console.log(window);
console.log(document);
```

### Node.js

```js
console.log(process);
console.log("Running in Node.js");
```

**Important:** `window` and `document` belong to the browser environment. Node.js does not provide the browser DOM.

---

## 3. V8 Engine and libuv

### Architecture

```text
        JavaScript Code
               |
               v
          Node.js Runtime
               |
       +-------+-------+
       |               |
       v               v
   V8 Engine          libuv
       |               |
       v               v
 JS Execution      Event Loop
                   Async I/O
                       |
                       v
                  Thread Pool
```

### Practical Example

```js
const fs = require("node:fs");

console.log("Start");

fs.readFile("test.txt", "utf8", (err, data) => {
    if (err) {
        console.log(err);
        return;
    }

    console.log(data);
});

console.log("End");
```

**Expected Output:**

```text
Start
End
File content
```

---

## 4. CommonJS Modules

### math.js

```js
function add(a, b) {
    return a + b;
}

module.exports = add;
```

### app.js

```js
const add = require("./math");

console.log(add(10, 20));
```

**Output:**

```text
30
```

### Important Syntax

```js
// Export
module.exports = add;

// Import
const add = require("./math");
```

---

## 5. ES Modules (ESM)

### package.json

```json
{
    "type": "module"
}
```

### math.js

```js
export function add(a, b) {
    return a + b;
}
```

### app.js

```js
import { add } from "./math.js";

console.log(add(10, 20));
```

**Output:**

```text
30
```

### Default Export

```js
export default function add(a, b) {
    return a + b;
}
```

**Import:**

```js
import add from "./math.js";
```

---

## 6. Built-in Modules

### Available Modules

| Module | Use |
|---|---|
| fs | File operations |
| path | File paths |
| http | HTTP server |
| os | Operating system information |
| events | Event handling |
| crypto | Cryptographic operations |

### OS Module Example

```js
import os from "node:os";

console.log("Platform:", os.platform());
console.log("Architecture:", os.arch());
console.log("Free Memory:", os.freemem());
console.log("Total Memory:", os.totalmem());
```

---

## 7. File System — Read Operations

### Read File Asynchronously

```js
import fs from "node:fs";

fs.readFile("student.txt", "utf8", (err, data) => {
    if (err) {
        console.log(err);
        return;
    }

    console.log(data);
});
```

### Read File Synchronously

```js
import fs from "node:fs";

console.log("A");

const data = fs.readFileSync("student.txt", "utf8");

console.log(data);

console.log("B");
```

### Read Without UTF-8

```js
import fs from "node:fs";

fs.readFile("student.txt", (err, data) => {
    if (err) {
        console.log(err);
        return;
    }

    console.log(data); 
    console.log(data.toString());
});
```

### Important Points

- `readFile()` is asynchronous.
- `readFileSync()` is synchronous.
- UTF-8 converts file bytes into a readable JavaScript string.
- Without an encoding, `readFile()` returns a Buffer.

---

## 8. File System — Write Operations

### Write File

```js
import fs from "node:fs";

fs.writeFile("student.txt", "Krishnendu Guria", (err) => {
    if (err) {
        console.log(err);
        return;
    }

    console.log("File created successfully");
});
```

### Append File

```js
import fs from "node:fs";

fs.appendFile("student.txt", "\nLearning MERN Backend", (err) => {
    if (err) {
        console.log(err);
        return;
    }

    console.log("Content added successfully");
});
```

### Delete File

```js
import fs from "node:fs";

fs.unlink("student.txt", (err) => {
    if (err) {
        console.log(err);
        return;
    }

    console.log("File deleted successfully");
});
```

### Complete File System Workflow

```js
import fs from "node:fs";

fs.writeFile("student.txt", "Krishnendu Guria", (err) => {
    if (err) {
        console.log(err);
        return;
    }

    console.log("File created successfully");

    fs.appendFile("student.txt", "\nLearning MERN Backend", (err) => {
        if (err) {
            console.log(err);
            return;
        }

        console.log("Content added successfully");

        fs.readFile("student.txt", "utf8", (err, data) => {
            if (err) {
                console.log(err);
                return;
            }

            console.log("File content:");
            console.log(data);

            fs.unlink("student.txt", (err) => {
                if (err) {
                    console.log(err);
                    return;
                }

                console.log("File deleted successfully");
            });
        });
    });
});
```

---

## Quick Revision — Important Methods

| Method | Purpose |
|---|---|
| `require()` | Import CommonJS modules |
| `module.exports` | Export CommonJS functionality |
| `import` | Import ES modules |
| `export` | Export ES module functionality |
| `readFile()` | Read asynchronously |
| `readFileSync()` | Read synchronously |
| `writeFile()` | Create or overwrite a file |
| `appendFile()` | Append content |
| `unlink()` | Delete a file |
| `toString()` | Convert Buffer into a string |

---

## Interview Questions

**Q1. What is Node.js?**

Node.js is an open-source, cross-platform JavaScript runtime environment that executes JavaScript outside the browser.

**Q2. What is V8?**

V8 is Google's JavaScript engine used by Node.js to execute JavaScript.

**Q3. What is libuv?**

libuv is a C library that provides event loop functionality and asynchronous I/O support.

**Q4. What is the difference between synchronous and asynchronous operations?**

Synchronous operations block the current JavaScript execution until completion, whereas asynchronous operations allow JavaScript to continue while waiting.

**Q5. What is a Buffer?**

A Buffer is a Node.js object used to handle raw binary data.

**Q6. What is UTF-8?**

UTF-8 is a character encoding format used to decode bytes into readable text.

**Q7. What is the difference between CommonJS and ESM?**

CommonJS uses `require()` and `module.exports`, while ESM uses `import` and `export`.

**Q8. What is the purpose of `fs.unlink()`?**

It deletes a file from the file system.

---

## Day 1 Progress

- [x] Node.js Introduction
- [x] Node.js vs Browser
- [x] V8 Engine and libuv
- [x] CommonJS
- [x] ES Modules
- [x] Built-in Modules
- [x] File System Read Operations
- [x] File System Write Operations

**Next:** Node.js `fs/promises` and `async/await`.