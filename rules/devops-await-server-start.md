---
title: Await Server Start for Asynchronous Initialization
impact: CRITICAL
impactDescription: Ensures the server is fully initialized before attempting to accept traffic or proceed.
tags: devops, startup, async
---

## Await Server Start for Asynchronous Initialization

**Impact: CRITICAL (Ensures the server is fully initialized before attempting to accept traffic or proceed.)**

The `fastify.listen()` method is asynchronous. You must `await` its result or use the promise it returns to ensure the server has successfully bound to the port and is ready to accept connections before your script continues or exits.

**Incorrect (The script may exit or log a "ready" message before the server is actually listening for connections, leading to race conditions):**

```javascript
const fastify = require('fastify')();

async function start() {
  fastify.get('/', (req, reply) => reply.send({ hello: 'world' }));

  // Not awaiting `listen` is a race condition.
  fastify.listen({ port: 3000 });

  console.log('Server is supposedly ready...'); // This logs immediately.
}
start();
```

**Correct (Using `await` pauses the function execution until the server has successfully started, preventing race conditions):**

```javascript
const fastify = require('fastify')({ logger: true });

async function start() {
  fastify.get('/', (req, reply) => reply.send({ hello: 'world' }));

  await fastify.listen({ port: 3000 });
  // This code only runs after the server is confirmed to be listening.
}
start();
```

Reference: Fastify Docs - Getting Started