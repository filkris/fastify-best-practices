---
title: Avoid Shared State by Initializing Request/Reply Decorators in `onRequest`
impact: CRITICAL
impactDescription: Prevents security vulnerabilities and memory leaks from shared state across requests.
tags: security, arch, decorators, lifecycle
---

## Avoid Shared State by Initializing Request/Reply Decorators in `onRequest`

**Impact: CRITICAL (Prevents security vulnerabilities and memory leaks from shared state across requests.)**

You must not initialize a `decorateRequest` or `decorateReply` with a reference type (e.g., an object or array). Doing so creates a singleton that is shared across all requests, leading to race conditions and severe security vulnerabilities. Instead, declare the decorator with a `null` value and then assign a new, request-specific object inside an `onRequest` hook.

**Incorrect (The `user` object is shared across ALL requests. One user's data could leak to another):**

```javascript
const fastify = require('fastify')();

// DANGEROUS: This object is a singleton shared by every request.
fastify.decorateRequest('user', { authenticated: false });

fastify.addHook('preHandler', (req, reply, done) => {
  if (req.headers['x-api-key'] === 'secret') {
    req.user.authenticated = true; // This mutates the shared object!
  }
  done();
});

fastify.get('/admin', (req, reply) => {
  // If another request set `authenticated` to true, this check could pass incorrectly.
  if (req.user.authenticated) return { status: 'ok' };
  return reply.code(401).send('Unauthorized');
});
```

**Correct (A new `user` object is created for each request, ensuring proper encapsulation):**

```javascript
const fastify = require('fastify')();
const fp = require('fastify-plugin');

async function requestUserPlugin(fastify, opts) {
  fastify.decorateRequest('user', null);
  fastify.addHook('onRequest', (req, reply, done) => {
    // A new object is created for each request, ensuring isolation.
    req.user = { authenticated: req.headers['x-api-key'] === 'secret' };
    done();
  });
}

fastify.register(fp(requestUserPlugin));

fastify.get('/admin', (req, reply) => {
  if (req.user.authenticated) return { status: 'ok' };
  return reply.code(401).send('Unauthorized');
});
```

Reference: Fastify Docs - Decorators