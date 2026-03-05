---
title: Use the `onClose` Hook for Graceful Database Connection Cleanup
impact: CRITICAL
impactDescription: Prevents resource leaks and ensures graceful server shutdown.
tags: arch, plugins, database, resource-management
---

## Use the `onClose` Hook for Graceful Database Connection Cleanup

**Impact: CRITICAL (Prevents resource leaks and ensures graceful server shutdown.)**

When creating a database connection inside a plugin, you must register an `onClose` hook to properly close that connection when the Fastify server shuts down. Failing to do so will result in open connections, leading to resource leaks and preventing a graceful process exit.

**Incorrect (The database connection is created but never destroyed, which will cause the application to hang on shutdown):**

```javascript
const fp = require('fastify-plugin');
const knex = require('knex');

async function knexPlugin(fastify, options) {
  const dbConnection = knex(options);
  fastify.decorate('knex', dbConnection);

  // No cleanup logic is provided. The connection will leak.
}

module.exports = fp(knexPlugin);
```

**Correct (The `onClose` hook ensures the connection is closed gracefully during the server shutdown sequence):**

```javascript
const fp = require('fastify-plugin');
const knex = require('knex');

async function knexPlugin(fastify, options) {
  const dbConnection = knex(options);
  fastify.decorate('knex', dbConnection);

  // The onClose hook ensures the connection is closed gracefully.
  fastify.addHook('onClose', async (instance) => {
    await instance.knex.destroy();
  });
}

module.exports = fp(knexPlugin);
```

Reference: Fastify Docs - Database
