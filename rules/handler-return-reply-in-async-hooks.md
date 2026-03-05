---
title: Return `reply` When Sending a Response Asynchronously in an `async` Hook
impact: CRITICAL
impactDescription: Prevents double execution of the request lifecycle and `FST_ERR_REP_ALREADY_SENT` errors.
tags: handler, hooks, async, lifecycle, error
---

## Return `reply` When Sending a Response Asynchronously in an `async` Hook

**Impact: CRITICAL (Prevents double execution of the request lifecycle and `FST_ERR_REP_ALREADY_SENT` errors.)**

When you need to send a reply from an `async` hook but the `reply.send()` call is not part of the promise chain (e.g., it's in a `setTimeout` or a callback), you must `return reply`. This signals to Fastify that the reply will be sent later, preventing the framework from continuing the lifecycle and executing the route handler.

**Incorrect (The `async` hook resolves before `reply.send` is called, so Fastify proceeds to the route handler, causing a "Reply already sent" error):**

```javascript
const fastify = require('fastify')();

fastify.addHook('preHandler', async (request, reply) => {
  setTimeout(() => {
    // This is called after the handler has already run.
    reply.send({ hello: 'from prehandler' });
  }, 10);
  // The promise resolves immediately, so the lifecycle continues.
});

fastify.get('/', (req, reply) => {
  reply.send({ hello: 'from handler' }); // This runs, then the hook tries to reply again.
});
```

**Correct (Returning `reply` tells Fastify to wait for the reply to be sent, halting the lifecycle):**

```javascript
const fastify = require('fastify')();

fastify.addHook('preHandler', async (request, reply) => {
  setTimeout(() => {
    reply.send({ hello: 'from prehandler' });
  }, 10);

  // This is mandatory to signal that the reply will be sent asynchronously.
  return reply;
});

fastify.get('/', (req, reply) => {
  // This handler will NOT be executed.
  reply.send({ hello: 'from handler' });
});
```

Reference: Fastify Docs - Hooks