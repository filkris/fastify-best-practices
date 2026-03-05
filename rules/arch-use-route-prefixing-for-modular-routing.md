---
title: Use Route Prefixing for Modular Routing
impact: HIGH
impactDescription: Organizes routes into logical groups without hardcoding prefixes in every URL.
tags: arch, routing, plugins
---

## Use Route Prefixing for Modular Routing

**Impact: HIGH (Organizes routes into logical groups without hardcoding prefixes in every URL.)**

To organize related routes, such as different versions of an API, you should encapsulate them in a plugin and apply a `prefix` using `fastify.register()`. This avoids manually adding the prefix to every route's URL, making the code cleaner and easier to maintain.

**Incorrect (Hardcoding the version prefix in every route path is repetitive and error-prone):**

```javascript
const fastify = require('fastify')();

// All routes have the '/v1' prefix manually added.
fastify.get('/v1/users', (req, reply) => { /* ... */ });
fastify.get('/v1/posts', (req, reply) => { /* ... */ });

fastify.listen({ port: 3000 });
```

**Correct (The prefix is applied to all routes within the registered plugin, keeping route definitions clean):**

```javascript
// routes/v1.js
async function v1Routes(fastify, options) {
  // These routes will automatically be prefixed with '/v1'.
  fastify.get('/users', (req, reply) => { /* handler for /v1/users */ });
  fastify.get('/posts', (req, reply) => { /* handler for /v1/posts */ });
}

module.exports = v1Routes;

// server.js
const fastify = require('fastify')();

// Register the plugin and apply the prefix.
fastify.register(require('./routes/v1'), { prefix: '/v1' });

fastify.listen({ port: 3000 });
```

Reference: Fastify Docs - Routes