---
title: Leverage Plugin Encapsulation for Modular Architecture
impact: CRITICAL
impactDescription: Essential for creating a maintainable, scalable, and testable application.
tags: arch, plugins, encapsulation
---

## Leverage Plugin Encapsulation for Modular Architecture

**Impact: CRITICAL (Essential for creating a maintainable, scalable, and testable application.)**

Structure your application by encapsulating related routes, decorators, and hooks within distinct plugins using `fastify.register()`. This creates isolated scopes, preventing decorators and hooks from unintentionally affecting parent or sibling plugins, which is fundamental for building a modular application that can be easily refactored or split into microservices.

**Incorrect (Defining all routes and logic in a single file creates a monolith that is hard to maintain and test):**

```javascript
const fastify = require('fastify')();

// All logic is in the root scope.
fastify.decorate('db', { query: (sql) => `(MOCK) ${sql}` });

fastify.get('/users', async (request, reply) => {
  const users = await fastify.db.query('SELECT * FROM users');
  return { users };
});

fastify.get('/products', async (request, reply) => {
  const products = await fastify.db.query('SELECT * FROM products');
  return { products };
});

fastify.listen({ port: 3000 });
```

**Correct (Grouping related logic into self-contained plugins improves separation of concerns and modularity):**

```javascript
const fastify = require('fastify')();
const fp = require('fastify-plugin');

// plugins/db-connector.js
async function dbConnector(fastify, options) {
  fastify.decorate('db', { query: (sql) => `(MOCK) ${sql}` });
}

// plugins/user-routes.js
async function userRoutes(fastify, options) {
  fastify.get('/users', async (request, reply) => {
    const users = await fastify.db.query('SELECT * FROM users');
    return { users };
  });
}

// app.js
fastify.register(fp(dbConnector)); // Use fastify-plugin to make 'db' available to other plugins
fastify.register(userRoutes);

// server.js
fastify.listen({ port: 3000 });
```

Reference: Fastify Docs - Plugins Guide