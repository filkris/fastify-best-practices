---
title: Use `request.signal` for Cooperative Cancellation of Async Operations
impact: CRITICAL
impactDescription: Prevents wasted server resources from aborted client requests or timeouts.
tags: perf, async, cancellation, resource-management
---

## Use `request.signal` for Cooperative Cancellation of Async Operations

**Impact: CRITICAL (Prevents wasted server resources from aborted client requests or timeouts.)**

For long-running asynchronous operations within a route handler, such as `fetch` requests or database queries, you must pass the `request.signal` property to them. This allows the operation to be cancelled if the client aborts the request or if the route's `handlerTimeout` is exceeded, preventing wasted server resources.

**Incorrect (The `fetch` call will continue to run to completion on the server, even if the client has already disconnected):**

```javascript
const fastify = require('fastify')();
const fetch = require('node-fetch');

fastify.get('/data', async (request, reply) => {
  try {
    const response = await fetch('https://api.example.com/slow-endpoint');
    const data = await response.json();
    return data;
  } catch (err) {
    return { error: err.message };
  }
});
```

**Correct (Passing `request.signal` links the operation's lifecycle to the request, allowing it to be cancelled automatically):**

```javascript
const fastify = require('fastify')();
const fetch = require('node-fetch');

fastify.get('/data', async (request, reply) => {
  try {
    const response = await fetch('https://api.example.com/slow-endpoint', {
      signal: request.signal
    });
    const data = await response.json();
    return data;
  } catch (err) {
    if (err.name === 'AbortError') request.log.warn('Data fetch was aborted.');
    return { error: err.message };
  }
});
```

Reference: Fastify Docs - Request