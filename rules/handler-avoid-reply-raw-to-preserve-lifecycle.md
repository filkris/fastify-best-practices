---
title: Avoid Using `reply.raw` to Preserve Lifecycle Integrity
impact: CRITICAL
impactDescription: Ensures hooks, serialization, and logging are not bypassed.
tags: handler, lifecycle, hooks, robustness
---

## Avoid Using `reply.raw` to Preserve Lifecycle Integrity

**Impact: CRITICAL (Ensures hooks, serialization, and logging are not bypassed.)**

Accessing the underlying Node.js response object via `reply.raw` to send a response bypasses crucial parts of the Fastify lifecycle, including `onSend` and `onResponse` hooks, serialization, and error handling. Always use the Fastify `Reply` methods like `.code()`, `.header()`, and `.send()` to ensure predictable behavior.

**Incorrect (Using `reply.raw.end()` bypasses Fastify's lifecycle, so the `onSend` hook will not run):**

```javascript
const fastify = require('fastify')();

fastify.addHook('onSend', (request, reply, payload, done) => {
  console.log('onSend hook running...'); // This will NOT run.
  done(null, payload);
});

fastify.get('/', (request, reply) => {
  reply.raw.statusCode = 200;
  reply.raw.setHeader('Content-Type', 'application/json');
  reply.raw.end(JSON.stringify({ hello: 'world' }));
});
```

**Correct (Using `reply.send()` ensures that the entire request lifecycle, including all registered hooks, is executed correctly):**

```javascript
const fastify = require('fastify')();

fastify.addHook('onSend', (request, reply, payload, done) => {
  console.log('onSend hook running...'); // This hook will now run as expected.
  const newPayload = payload.replace('world', 'universe');
  done(null, newPayload);
});

fastify.get('/', (request, reply) => {
  reply.send({ hello: 'world' });
});
```

Reference: Fastify Docs - Reply