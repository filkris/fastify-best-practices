---
title: Use `fastify-plugin` to Expose Functionality to Parent Scopes
impact: CRITICAL
impactDescription: Essential for creating a scalable, shared plugin architecture.
tags: arch, plugins, decorators, encapsulation
---

## Use `fastify-plugin` to Expose Functionality to Parent Scopes

**Impact: CRITICAL (Essential for creating a scalable, shared plugin architecture.)**

By default, Fastify plugins are fully encapsulated. To share functionality (like decorators or hooks) from a plugin with its parent and sibling scopes, you must wrap the plugin function with the `fastify-plugin` utility. This breaks the encapsulation for that specific plugin, making its additions globally accessible.

**Incorrect (The decorator `db` will only be available within this plugin's scope and will not be accessible in other routes):**

```javascript
const fastify = require('fastify')();

// This plugin is encapsulated by default.
async function dbPlugin(fastify, options) {
  const db = { name: 'my-database' };
  fastify.decorate('db', db);
}

// Register the plugin without `fastify-plugin`.
fastify.register(dbPlugin);

fastify.get('/', (req, reply) => {
  // This will throw an error because `fastify.db` is not defined in this scope.
  reply.send({ dbName: fastify.db.name });
});
```

**Correct (Wrapping the plugin with `fp` makes the `db` decorator available to all routes registered after it):**

```javascript
const fastify = require('fastify')();
const fp = require('fastify-plugin');

async function dbPlugin(fastify, options) {
  const db = { name: 'my-database' };
  fastify.decorate('db', db);
}

// Wrap the plugin with `fp` to make its decorators global.
fastify.register(fp(dbPlugin));

fastify.get('/', (req, reply) => {
  // This now works correctly.
  reply.send({ dbName: fastify.db.name });
});
```

Reference: [Fastify Docs - Plugins](https://www.fastify.io/docs/latest/Reference/Plugins/)