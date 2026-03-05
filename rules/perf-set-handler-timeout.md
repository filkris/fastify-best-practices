---
title: Set `handlerTimeout` for Application-Level Request Timeouts
impact: CRITICAL
impactDescription: Protects server from slow or hung handlers that can exhaust resources.
tags: perf, robustness, timeout, error
---

## Set `handlerTimeout` for Application-Level Request Timeouts

**Impact: CRITICAL (Protects server from slow or hung handlers that can exhaust resources.)**

To protect your server from slow handlers, set a default `handlerTimeout` at the server level. This application-level timeout aborts the request lifecycle if it exceeds the specified duration, returning a `503 Service Unavailable` error. This is distinct from lower-level socket timeouts and works correctly across keep-alive connections.

**Incorrect (Not setting a timeout leaves the server vulnerable to handlers that run indefinitely, consuming resources):**

```javascript
const fastify = require('fastify')();
const fetch = require('node-fetch');

// Without a timeout, this handler could hang forever if the external
// service is unresponsive, holding the connection open.
fastify.get('/data', async (request, reply) => {
  const response = await fetch('https://api.example.com/slow-endpoint');
  return response.json();
});
```

**Correct (Setting a global `handlerTimeout` and using `request.signal` for cooperative cancellation makes the application robust):**

```javascript
const fastify = require('fastify')({
  // Set a global 10-second timeout for all routes.
  handlerTimeout: 10000
});
const fetch = require('node-fetch');

fastify.get('/data', async (request, reply) => {
  try {
    // Pass the signal to fetch. If the handler times out, this fetch
    // call will be aborted.
    const response = await fetch('https://api.example.com/slow-endpoint', {
      signal: request.signal
    });
    return response.json();
  } catch (err) {
    if (err.name === 'AbortError') request.log.warn('Request timed out');
    throw err; // Allow Fastify's error handler to manage the response.
  }
});
```

Reference: Fastify Docs - Server