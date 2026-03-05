---
title: Do Not Mix `async` with the `done` Callback in Plugins
impact: MEDIUM
impactDescription: Prevents unpredictable behavior and double execution of hooks, triggering `FSTWRN002`.
tags: handler, hooks, async, lifecycle, plugins
---

## Do Not Mix `async` with the `done` Callback in Plugins

**Impact: MEDIUM (Prevents unpredictable behavior and double execution of hooks, triggering `FSTWRN002`.)**

In Fastify hooks and plugins, you must signal completion using *either* an `async` function (which implicitly returns a promise) *or* the `done` callback, but never both. Using both can lead to unpredictable behavior, such as the function being called twice, and will trigger a `FSTWRN002` warning.

**Incorrect (Declaring a function as `async` and also calling the `done` callback is redundant and causes unpredictable behavior):**

```javascript
const fastify = require('fastify')();

// INCORRECT: This hook uses both async and the done callback.
// Fastify will log a warning and the behavior is unpredictable.
fastify.addHook('preHandler', async (request, reply, done) => {
  console.log('This might run twice or cause issues.');
  await new Promise(resolve => setTimeout(resolve, 10));
  done();
});

fastify.get('/', (req, reply) => reply.send({ hello: 'world' }));
```

**Correct (Choose one method: either `async/await` for promise-based logic or the `done` callback for synchronous/callback-based logic):**

```javascript
const fastify = require('fastify')();

// CORRECT (Async/Await): Preferred for async operations.
fastify.addHook('preHandler', async (request, reply) => {
  console.log('Async hook running.');
  await new Promise(resolve => setTimeout(resolve, 10));
  // No `done()` call needed. The promise resolution signals completion.
});

// CORRECT (Callback): Suitable for synchronous or callback-based logic.
fastify.addHook('onRequest', (request, reply, done) => {
  console.log('Callback hook running.');
  done();
});

fastify.get('/', (req, reply) => reply.send({ hello: 'world' }));
```

Reference: Fastify Docs - Warnings