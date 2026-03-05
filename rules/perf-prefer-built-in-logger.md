---
title: Prefer the Built-in Logger for High-Performance Logging
impact: HIGH
impactDescription: Avoids performance penalties from synchronous I/O operations like `console.log`.
tags: perf, logging, best-practice
---

## Prefer the Built-in Logger for High-Performance Logging

**Impact: HIGH (Avoids performance penalties from synchronous I/O operations like `console.log`.)**

Fastify includes a built-in, high-performance logger (Pino) that operates asynchronously. Using synchronous methods like `console.log()` can block the Node.js event loop, significantly degrading your application's performance under load. Always use the logger provided on the `fastify` instance or the `request` object.

**Incorrect (Using `console.log` is synchronous and will block the event loop, harming performance):**

```javascript
const fastify = require('fastify')();

fastify.post('/', (req, reply) => {
  // This is a synchronous I/O operation that blocks the event loop.
  console.log('Received request body:', req.body);
  reply.send({ status: 'ok' });
});
```

**Correct (Enable the logger and use the asynchronous `request.log` object to avoid blocking the event loop):**

```javascript
const fastify = require('fastify')({
  // Enable the built-in logger.
  logger: true
});

fastify.post('/', (req, reply) => {
  // This is an asynchronous operation that does not block the event loop.
  // It also provides structured logging benefits.
  req.log.info({ body: req.body }, 'Received request body');
  reply.send({ status: 'ok' });
});
```

Reference: Fastify Docs - Logging