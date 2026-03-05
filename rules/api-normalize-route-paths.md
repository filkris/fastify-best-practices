---
title: Normalize Route Paths with `ignoreTrailingSlash`
impact: MEDIUM
impactDescription: Prevents duplicate content issues and unexpected 404 errors from trailing slashes.
tags: api, routing, style-guide
---

## Normalize Route Paths with `ignoreTrailingSlash`

**Impact: MEDIUM (Prevents duplicate content issues and unexpected 404 errors from trailing slashes.)**

To ensure consistent route matching regardless of trailing slashes, set `ignoreTrailingSlash: true` in the server's `routerOptions`. This makes the router treat paths like `/users` and `/users/` as identical, preventing unexpected 404 errors.

**Incorrect (By default, `/users` and `/users/` are distinct routes, which can lead to unexpected 404 errors):**

```javascript
const fastify = require('fastify')();

// This only matches the exact path '/users'.
fastify.get('/users', (req, reply) => {
  reply.send({ path: '/users' });
});

// A request to '/users/' would result in a 404 Not Found error.
```

**Correct (Enabling `ignoreTrailingSlash` instructs the router to normalize incoming URLs, so a single route handles both cases):**

```javascript
const fastify = require('fastify')({
  routerOptions: {
    ignoreTrailingSlash: true
  }
});

// This route will now match both '/users' and '/users/'.
fastify.get('/users', (req, reply) => {
  reply.send({ message: 'This handler matches /users and /users/' });
});
```

Reference: Fastify Docs - Server