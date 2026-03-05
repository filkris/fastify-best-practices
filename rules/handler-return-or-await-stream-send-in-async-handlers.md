---
title: Await or Return `reply.send()` When Sending Streams in `async` Handlers
impact: CRITICAL
impactDescription: Prevents race conditions and premature connection closure.
tags: handler, async, stream, error
---

## Await or Return `reply.send()` When Sending Streams in `async` Handlers

**Impact: CRITICAL (Prevents race conditions and premature connection closure.)**

When sending a stream in an `async` route handler, you must either `return reply.send(stream)` or `await reply.send(stream)`. If you do not, the `async` function will resolve and complete before the stream has finished piping to the client, leading to unpredictable behavior and potential race conditions.

**Incorrect (The `async` handler's promise resolves immediately after `reply.send()` is called, not when the stream finishes):**

```javascript
const fastify = require('fastify')();
const fs = require('node:fs');

fastify.get('/', async (request, reply) => {
  const stream = fs.createReadStream(__filename);
  reply.type('application/javascript');

  // The handler finishes here, but the stream is still sending. This is a race condition.
  reply.send(stream);
});
```

**Correct (Returning `reply.send(stream)` passes control to Fastify, which correctly waits for the stream to end):**

```javascript
const fastify = require('fastify')();
const fs = require('node:fs');

fastify.get('/', async (request, reply) => {
  const stream = fs.createReadStream(__filename);
  reply.type('application/javascript');

  return reply.send(stream);
});
```

Reference: [Fastify Docs - Reply](https://fastify.dev/docs/latest/Reference/Reply/#senddata)
