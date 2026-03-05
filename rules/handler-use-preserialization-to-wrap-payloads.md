---
title: Use `preSerialization` to Modify Payloads Before Serialization
impact: MEDIUM
impactDescription: Provides a clean way to wrap or transform response data before it's converted to JSON.
tags: handler, hooks, serialization, api
---

## Use `preSerialization` to Modify Payloads Before Serialization

**Impact: MEDIUM (Provides a clean way to wrap or transform response data before it's converted to JSON.)**

To apply a consistent transformation to your response data, such as wrapping it in a `data` property, use the `preSerialization` hook. This avoids repeating the wrapping logic in every route handler and ensures a uniform response structure. This hook is only called for payloads that are objects, not for strings, buffers, or streams.

**Incorrect (Manually wrapping the payload in every route handler is repetitive and error-prone):**

```javascript
const fastify = require('fastify')();

fastify.get('/user', (req, reply) => {
  const user = { id: 1, name: 'John' };
  // Manual wrapping is repeated in every route.
  reply.send({ data: user });
});

fastify.get('/products', (req, reply) => {
  const products = [{ id: 101, name: 'Laptop' }];
  // Manual wrapping is repeated in every route.
  reply.send({ data: products });
});
```

**Correct (A single `preSerialization` hook applies the wrapping logic to all applicable responses automatically):**

```javascript
const fastify = require('fastify')();

// This hook wraps the payload before it gets serialized to JSON.
fastify.addHook('preSerialization', (request, reply, payload, done) => {
  const newPayload = { data: payload };
  done(null, newPayload);
});

fastify.get('/user', (req, reply) => {
  // The handler can now return the raw data directly.
  reply.send({ id: 1, name: 'John' });
});
```

Reference: Fastify Docs - Hooks