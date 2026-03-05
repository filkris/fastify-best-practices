---
title: Log the Request Body in the `preHandler` Hook
impact: MEDIUM
impactDescription: Ensures the request body is logged correctly after it has been parsed.
tags: handler, logging, lifecycle, parsing
---

## Log the Request Body in the `preHandler` Hook

**Impact: MEDIUM (Ensures the request body is logged correctly after it has been parsed.)**

You must not attempt to log the request body from within a `req` logger serializer. The request is serialized when the child logger is created, which occurs before the body has been parsed. To log the body, you must use a `preHandler` hook, which runs after the parsing stage of the request lifecycle.

**Incorrect (The `req` serializer runs before the body is parsed, so `request.body` will be `null` or `undefined`):**

```javascript
const fastify = require('fastify')({
  logger: {
    serializers: {
      req(request) {
        // This will not work. `request.body` is not available here.
        return {
          method: request.method,
          url: request.url,
          body: request.body
        };
      }
    }
  }
});
```

**Correct (The `preHandler` hook has access to the fully parsed `request.body` object):**

```javascript
const fastify = require('fastify')({ logger: true });

// This hook runs after the body has been parsed.
fastify.addHook('preHandler', (req, reply, done) => {
  if (req.body) {
    req.log.info({ body: req.body }, 'parsed body');
  }
  done();
});

fastify.post('/', (req, reply) => {
  reply.send({ status: 'ok' });
});
```

Reference: Fastify Docs - Logging