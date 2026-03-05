---
title: Set a Custom Error Handler for Standardized Responses
impact: HIGH
impactDescription: Ensures a consistent and predictable error format for all API clients.
tags: error, handler, api
---

## Set a Custom Error Handler for Standardized Responses

**Impact: HIGH (Ensures a consistent and predictable error format for all API clients.)**

To provide a consistent error structure across your application, you must define a custom error handler with `fastify.setErrorHandler()`. This allows you to intercept all errors (including validation errors and uncaught exceptions from routes) and format them into a standardized JSON payload, rather than relying on Fastify's default plain text or generic JSON responses.

**Incorrect (Relying on the default handler results in inconsistent error formats for different types of errors):**

```javascript
const fastify = require('fastify')();

// A validation error will produce a default JSON error.
fastify.get('/', {
  schema: { querystring: { type: 'object', properties: { id: { type: 'integer' } } } }
}, (req, reply) => reply.send('OK'));

// An uncaught exception will produce a different default JSON error.
fastify.get('/error', (req, reply) => {
  throw new Error('Something went wrong');
});
```

**Correct (A single custom error handler catches all errors and formats them into a consistent structure):**

```javascript
const fastify = require('fastify')();

fastify.setErrorHandler((error, request, reply) => {
  // Log the error
  request.log.error(error);

  // Determine a user-friendly message and status code
  const statusCode = error.statusCode >= 400 ? error.statusCode : 500;
  const message = statusCode >= 500 ? 'Internal Server Error' : error.message;

  // Send a standardized JSON response
  reply.code(statusCode).send({
    error: { message, validation: error.validation }
  });
});

fastify.get('/error', (req, reply) => { throw new Error('Something went wrong'); });
```

Reference: Fastify Docs - Errors