---
title: Use Route Constraints for API Versioning
impact: MEDIUM
impactDescription: Enables clean, maintainable API versioning without polluting URLs.
tags: api, routing, versioning
---

## Use Route Constraints for API Versioning

**Impact: MEDIUM (Enables clean, maintainable API versioning without polluting URLs.)**

To manage different versions of an API endpoint, use the `constraints` route option instead of embedding the version number in the URL path. This allows multiple handlers for the same URL path to coexist, with Fastify selecting the correct one based on the request's `Accept-Version` header.

**Incorrect (Manually prefixing routes with version numbers creates distinct, unrelated routes that are harder to maintain):**

```javascript
const fastify = require('fastify')();

// Version is part of the URL, creating separate routes.
fastify.get('/v1/user/:id', async (request, reply) => {
  return { id: request.params.id, version: 1 };
});

fastify.get('/v2/user/:id', async (request, reply) => {
  return { id: request.params.id, version: 2, extraField: true };
});
```

**Correct (Using the `constraints` option allows Fastify to match the route based on the `Accept-Version` header):**

```javascript
const fastify = require('fastify')();

// This route handles requests with 'Accept-Version: 1.x'
fastify.get('/user/:id', {
  constraints: { version: '1.0.0' }
}, async (request, reply) => {
  return { id: request.params.id, version: 1 };
});

// This route handles requests with 'Accept-Version: 2.x'
fastify.get('/user/:id', {
  constraints: { version: '2.0.0' }
}, async (request, reply) => {
  return { id: request.params.id, version: 2, extraField: true };
});
```

Reference: Fastify Docs - Routes