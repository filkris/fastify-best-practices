---
title: Always Throw `Error` Instances for Predictable Error Handling
impact: CRITICAL
impactDescription: Ensures errors correctly propagate through encapsulated error handlers.
tags: error, handler, encapsulation, robustness
---

## Always Throw `Error` Instances for Predictable Error Handling

**Impact: CRITICAL (Ensures errors correctly propagate through encapsulated error handlers.)**

You must always throw an object that is an `instanceof Error`. If you throw a primitive (like a string), the error will not propagate up through nested, encapsulated `setErrorHandler` functions. Instead, it will be caught directly by the root-level error handler, bypassing any plugin-specific error logic and leading to unpredictable behavior.

**Incorrect (Throwing a string bypasses the plugin's error handler and is caught by the parent handler, breaking encapsulation):**

```javascript
const fastify = require('fastify')();

// Parent error handler
fastify.setErrorHandler((error, request, reply) => {
  reply.code(500).send({ error: 'Caught by parent handler' });
});

fastify.register(async (app, opts) => {
  // Child error handler that is supposed to re-throw
  app.setErrorHandler((error, request, reply) => {
    throw error; // This should propagate to the parent
  });

  app.get('/bad', async () => {
    // This string is NOT an `instanceof Error` and will not propagate correctly.
    throw 'a string error';
  });
});
```

**Correct (Throwing a `new Error()` ensures the error propagates correctly through the chain of handlers):**

```javascript
const fastify = require('fastify')();

fastify.setErrorHandler((error, request, reply) => {
  reply.code(500).send({ error: `Caught by parent: ${error.message}` });
});

fastify.register(async (app, opts) => {
  app.setErrorHandler((error, request, reply) => {
    error.message = `Handled by child -> ${error.message}`;
    throw error; // Propagates to the parent handler as expected.
  });

  app.get('/good', async () => {
    throw new Error('a proper error');
  });
});
```

Reference: Fastify Docs - Errors In Fastify Lifecycle Hooks