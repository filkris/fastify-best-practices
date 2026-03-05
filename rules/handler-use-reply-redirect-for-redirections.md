---
title: Use `reply.redirect()` for HTTP Redirections
impact: MEDIUM
impactDescription: Improves code clarity and reduces the chance of errors.
tags: handler, api, style-guide
---

## Use `reply.redirect()` for HTTP Redirections

**Impact: MEDIUM (Improves code clarity and reduces the chance of errors.)**

To perform an HTTP redirection, use the dedicated `reply.redirect()` method. It correctly sets the `Location` header and the appropriate status code (defaulting to `302`), making the intent clear and the code less error-prone than setting headers manually.

**Incorrect (Manually setting the status code and `Location` header is verbose and can lead to mistakes):**

```javascript
const fastify = require('fastify')();

fastify.get('/old-path', (request, reply) => {
  reply
    .code(301)
    .header('Location', '/new-path')
    .send();
});

fastify.get('/new-path', (request, reply) => reply.send({ message: 'You have arrived!' }));
```

**Correct (The dedicated `reply.redirect()` method is concise and clearly expresses the intent):**

```javascript
const fastify = require('fastify')();

fastify.get('/old-path', (request, reply) => {
  reply.redirect(301, '/new-path');
});

fastify.get('/new-path', (request, reply) => reply.send({ message: 'You have arrived!' }));
```

Reference: Fastify Docs - Reply