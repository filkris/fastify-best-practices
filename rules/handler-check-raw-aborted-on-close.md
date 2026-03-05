---
title: Detect Client Aborts by Listening to `request.raw`'s `close` Event
impact: HIGH
impactDescription: Prevents wasting server resources on requests that are no longer needed.
tags: handler, resource-management, request, lifecycle
---

## Detect Client Aborts by Listening to `request.raw`'s `close` Event

**Impact: HIGH (Prevents wasting server resources on requests that are no longer needed.)**

To detect when a client intentionally aborts a request, you can attach a `'close'` event listener to the underlying Node.js request object (`request.raw`). Inside the listener, check if `request.raw.aborted` is `true`. This allows you to stop long-running processes. For modern `fetch`-based APIs, prefer using `request.signal` for cooperative cancellation.

**Incorrect (The handler will complete its execution even if the client disconnects, wasting CPU time and memory):**

```javascript
const fastify = require('fastify')();
const sleep = (ms) => new Promise(resolve => setTimeout(resolve, ms));

fastify.get('/', async (request, reply) => {
  console.log('Starting long process...');
  await sleep(5000);
  // This will still be logged even if the client disconnected.
  console.log('Long process finished.');
  return { status: 'done' };
});
```

**Correct (The `'close'` event listener sets a flag that the handler can check to stop processing):**

```javascript
const fastify = require('fastify')({ logger: true });
const sleep = (ms) => new Promise(resolve => setTimeout(resolve, ms));

fastify.get('/', async (request, reply) => {
  let aborted = false;
  request.raw.on('close', () => {
    if (request.raw.aborted) {
      aborted = true;
      request.log.warn('Client aborted the request');
    }
  });

  for (let i = 0; i < 5; i++) {
    if (aborted) {
      // Stop processing and exit the handler logic.
      return;
    }
    await sleep(1000);
  }

  if (!aborted) return { status: 'done' };
});
```

Reference: [Fastify Docs - Detecting When Clients Abort](https://fastify.dev/docs/latest/Guides/Getting-Started/#detecting-when-clients-abort)
