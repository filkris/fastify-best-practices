---
title: Use Encapsulated Error Handlers for Plugin-Specific Errors
impact: HIGH
impactDescription: Allows for modular and context-aware error handling within plugins.
tags: error, handler, plugins, encapsulation
---

## Use Encapsulated Error Handlers for Plugin-Specific Errors

**Impact: HIGH (Allows for modular and context-aware error handling within plugins.)**

To handle errors from a specific part of your application differently, register an `setErrorHandler` inside an encapsulated plugin. This local handler will only catch errors originating from routes within that plugin, allowing you to provide context-specific responses or logging without affecting the global error handling strategy.

**Incorrect (A single global error handler must use complex logic to differentiate between error sources):**

```javascript
const fastify = require('fastify')();

// Global handler must inspect the request or error to determine the source.
fastify.setErrorHandler((error, request, reply) => {
  if (request.url.startsWith('/api/v1')) {
    reply.code(500).send({ apiError: error.message });
  } else {
    reply.code(500).send('A generic error occurred.');
  }
});

fastify.register(require('./api-v1-plugin'));
fastify.get('/other', () => { throw new Error('other error'); });
```

**Correct (The plugin defines its own error handler, which only applies to routes within its scope, keeping logic separate):**

```javascript
const fastify = require('fastify')();

// Global (parent) error handler for all other routes.
fastify.setErrorHandler((error, request, reply) => {
  reply.code(500).send('A generic error occurred.');
});

async function apiV1Plugin(app, opts) {
  // This handler is encapsulated and only runs for errors in this plugin.
  app.setErrorHandler((error, request, reply) => {
    app.log.error(error, 'API v1 Error');
    reply.code(500).send({ apiError: error.message });
  });

  app.get('/api/v1/data', () => { throw new Error('v1 data error'); });
}

fastify.register(apiV1Plugin);
```

Reference: Fastify Docs - Encapsulation