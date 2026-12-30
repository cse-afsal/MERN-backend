# Node.js and Express Learning Repository

This repository contains basic backend examples and concepts, exploring Node.js core modules and Express.js framework functionality. It is designed to demonstrate foundational concepts of backend development.

## Folder Structure

The project is divided into several sections based on the concepts covered:

### `1.api`
Demonstrates the usage of Node.js core modules:
- File System (`fs`) operations: reading, writing, creating, and removing files/directories.
- `path` module for working with file and directory paths.

### `2.EventEmitter`
Provides a simple example of Node.js event-driven architecture using the core `events` module.
- Setting up an `EventEmitter`.
- Emitting and listening to custom events.

### `3.HTTP`
A basic demonstration of a Node.js web server using the core `http` module.
- Creating an HTTP server.
- Basic routing (e.g., `/` and `/contact`) and serving HTML views manually using the `fs` module.

### `4.express`
Explores concepts of the Express.js framework:
- Setting up an Express application.
- Basic routing and handling different HTTP methods.
- Introduction to Express middleware (e.g., creating custom `Token` and `Validation` middleware functions to simulate authentication).
- Demonstrates exporting and requiring local modules (`utils.js`).

### `5.Login page`
A basic implementation of form handling and static file serving with Express.
- Serving static files using `express.static`.
- Parsing incoming request bodies using `express.json()` and `express.urlencoded()`.
- Handling a POST request for a basic login form and authenticating against hardcoded credentials.

## How to Run

To run any of these examples, navigate to the specific directory and run the main script using Node.js. Some directories contain a `package.json` file and will require you to install dependencies first.

For example, to run the Express script:
```bash
cd "4.express"
npm install
node script.js
```
Then, you can typically access the server at `http://localhost:3001` (depending on the script).

## Technologies Used
- JavaScript (Node.js)
- Express.js
- HTML (for basic views)
