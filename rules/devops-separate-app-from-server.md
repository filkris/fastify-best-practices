---
title: Separate Application Logic from Server Initialization for Testability
impact: CRITICAL
impactDescription: Enables effective unit and integration testing without running a live server.
tags: devops, testing, arch
---

## Separate Application Logic from Server Initialization for Testability

**Impact: CRITICAL (Enables effective unit and integration testing without running a live server.)**

To make your Fastify application testable, you must separate the application's definition (routes, plugins) from the code that starts the server. This allows you to import the application logic into test files without actually starting a listening server.

**Incorrect (Combining app logic and server startup in one file makes it impossible to test without running a live server):**

```javascript
// server.js
const fastify = require('fastify')({ logger: true });

fastify.get('/', async (request, reply) => {
  return { hello: 'world' };
});

// This makes the file untestable in isolation.
fastify.listen({ port: 3000 }, (err) => {
  if (err) throw err;
});
```

**Correct (The application logic is in `app.js` and can be imported, while `server.js` is only for running it):**

```javascript
// app.js
const fastify = require('fastify');

function build(opts = {}) {
  const app = fastify(opts);
  app.get('/', async (request, reply) => {
    return { hello: 'world' };
  });
  return app;
}

module.exports = build;

// server.js
const server = require('./app')({ logger: true });
server.listen({ port: 3000 });
```

Reference: Fastify Docs - Testing