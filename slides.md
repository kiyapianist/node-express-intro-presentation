# Node.js & Express: From Frontend to Backend

## 1. Title

Node.js & Express: From Frontend JavaScript to Backend APIs

For frontend JavaScript learners taking their first step into backend development.

## 2. Who This Is For

- Developers or students comfortable with basic frontend JavaScript.
- Learners who know HTML, CSS, variables, functions, and arrays.
- Anyone curious about how modern apps connect frontend screens to backend data.

## 3. Why Learn Node.js & Express?

- Use JavaScript on both the frontend and backend.
- Build APIs that power websites, apps, dashboards, and tools.
- Learn a high-demand full-stack skill with a beginner-friendly path.

## 4. JavaScript's Big Picture

- JavaScript began as a browser scripting language.
- Node.js brought JavaScript to servers, terminals, tools, and APIs.
- Express made building web servers and routes simple.

## 5. Core Concept: Async JavaScript

- Servers handle many requests at the same time.
- Async code lets Node wait for files, databases, or APIs without blocking everything.
- Callbacks, promises, and async/await are backend survival tools.

## 6. Backend Basics

- A server listens for requests and sends responses.
- Express helps define routes such as `GET /users` or `POST /orders`.
- JSON is the common format for API data.

## 7. Routes and Middleware

- Routes decide what should happen for each URL and HTTP method.
- Middleware runs before routes to parse JSON, log requests, or check auth.
- Clean middleware keeps app behavior reusable.

## 8. Tiny Express API Example

```js
import express from "express";

const app = express();
app.use(express.json());

app.get("/health", (req, res) => {
  res.json({ ok: true });
});

app.listen(3000);
```

## 9. What You Will Be Able To Build

- Initialize a Node.js project.
- Set up a web server from scratch.
- Create RESTful API endpoints.
- Use middleware to handle requests.

## 10. Closing

Node.js and Express turn JavaScript into a full-stack language.

Once you understand request -> route -> response, backend development starts to feel practical instead of mysterious.
