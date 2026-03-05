---
title: Do Not Send a Response in an `onError` Hook
impact: CRITICAL
impactDescription: Prevents application crashes by respecting the error handling lifecycle.
tags: error, handler, hooks, lifecycle
---

## Do Not Send a Response in an `onError` Hook

**Impact: CRITICAL (Prevents application crashes by respecting the error handling lifecycle.)**

The `onError` hook is strictly for logging or performing side effects when an error occurs. You must not attempt to send a response to the client from this hook by calling `reply.send()`. Doing so will throw an exception. The final response must be sent by the custom error handler defined with `setErrorHandler`.

**Incorrect (Calling `reply.send()` inside an `onError` hook will cause the application to crash):**

```javascript
const fastify = require('fastify')();

// This will cause a crash.
fastify.addHook('onError', (request, reply, error, done) => {
  request.log.error(error, 'Caught an error');
  // DANGEROUS: Attempting to send a response from here is not allowed.
  reply.code(500).send({ error: 'Logged via onError' });
  done();
});

fastify.get('/', (req, reply) => {
  throw new Error('Something went wrong');
});
```

**Correct (Use `onError` for logging and `setErrorHandler` for sending the response, separating the concerns):**

```javascript
const fastify = require('fastify')();

// 1. Use the `onError` hook for logging or other side-effects.
fastify.addHook('onError', async (request, reply, error) => {
  request.log.error(error, 'Error occurred on request');
});

// 2. Use `setErrorHandler` to format and send the final error response.
fastify.setErrorHandler((error, request, reply) => {
  reply.code(error.statusCode || 500).send({ error: 'A controlled error response' });
});

fastify.get('/', (req, reply) => {
  throw new Error('Something went wrong');
});
```

Reference: Fastify Docs - Hooks