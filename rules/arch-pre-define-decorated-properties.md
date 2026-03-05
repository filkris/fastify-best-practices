---
title: Pre-define Request/Reply Properties with Decorators for Performance
impact: HIGH
impactDescription: Prevents JS engine de-optimization on hot paths by maintaining a stable object shape.
tags: arch, performance, decorators
---

## Pre-define Request/Reply Properties with Decorators for Performance

**Impact: HIGH (Prevents JS engine de-optimization on hot paths by maintaining a stable object shape.)**

To avoid performance penalties, you must declare properties that will be added to `Request` or `Reply` objects using `decorateRequest` or `decorateReply`. Dynamically adding properties to an object after its creation (e.g., in a hook) without pre-defining them changes the object's shape, forcing the JavaScript engine to de-optimize it.

**Incorrect (Dynamically adding `req.user` changes the `Request` object's shape at runtime, causing de-optimization):**

```javascript
const fastify = require('fastify')();

// This hook mutates the request object's shape, which is bad for performance.
fastify.addHook('preHandler', (req, reply, done) => {
  req.user = 'Bob Dylan';
  done();
});

fastify.get('/', (req, reply) => {
  reply.send(`Hello, ${req.user}`);
});
```

**Correct (The `user` property is declared upfront, preserving the `Request` object's shape for engine optimization):**

```javascript
const fastify = require('fastify')();

// Decorate the Request object with the 'user' property and an initial value.
fastify.decorateRequest('user', null);

fastify.addHook('preHandler', (req, reply, done) => {
  // Now we are only changing the value, not the object's shape.
  req.user = 'Bob Dylan';
  done();
});

fastify.get('/', (req, reply) => {
  reply.send(`Hello, ${req.user}!`);
});
```

Reference: Fastify Docs - Decorators