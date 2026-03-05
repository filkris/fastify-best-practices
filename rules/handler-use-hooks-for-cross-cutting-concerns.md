---
title: Use Hooks for Cross-Cutting Concerns
impact: HIGH
impactDescription: Avoids code duplication and improves maintainability by centralizing logic.
tags: handler, hooks, lifecycle, dry
---

## Use Hooks for Cross-Cutting Concerns

**Impact: HIGH (Avoids code duplication and improves maintainability by centralizing logic.)**

To apply logic across multiple routes (e.g., authentication, logging, adding data to the request object), use a Fastify hook like `preHandler` or `onRequest`. This avoids repeating the same code in every route handler, adhering to the DRY (Don't Repeat Yourself) principle.

**Incorrect (Repeating the same logic in every route handler is inefficient and error-prone):**

```javascript
const fastify = require('fastify')();

fastify.get('/route-one', (request, reply) => {
  // Repeated logic
  request.timestamp = Date.now();
  console.log('Request received for /route-one');
  reply.send({ timestamp: request.timestamp });
});

fastify.get('/route-two', (request, reply) => {
  // Repeated logic
  request.timestamp = Date.now();
  console.log('Request received for /route-two');
  reply.send({ timestamp: request.timestamp });
});
```

**Correct (A hook centralizes the logic, applying it automatically to all routes within its scope):**

```javascript
const fastify = require('fastify')();

// This hook runs for every request handled by this Fastify instance.
fastify.addHook('preHandler', (request, reply, done) => {
  request.timestamp = Date.now();
  console.log(`Request received for ${request.url}`);
  done();
});

fastify.get('/route-one', (request, reply) => {
  // The timestamp is already attached to the request object.
  reply.send({ timestamp: request.timestamp });
});

fastify.get('/route-two', (request, reply) => {
  reply.send({ timestamp: request.timestamp });
});
```

Reference: Fastify Docs - Hooks