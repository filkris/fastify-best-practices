---
title: Use Shared Schemas with `$ref` for DRY Code
impact: HIGH
impactDescription: Improves maintainability, reduces code duplication, and can improve startup performance.
tags: schema, validation, dry, performance
---

## Use Shared Schemas with `$ref` for DRY Code

**Impact: HIGH (Improves maintainability, reduces code duplication, and can improve startup performance.)**

To avoid duplicating common schema definitions (like a `user` object) across multiple routes, register them once using `fastify.addSchema()` and then reference them using `$ref`. This keeps your schemas DRY (Don't Repeat Yourself) and makes them easier to maintain.

**Incorrect (Copying and pasting the same schema object into multiple route definitions leads to code bloat and maintenance issues):**

```javascript
const fastify = require('fastify')();

const userObject = { type: 'object', properties: { id: { type: 'string' }, name: { type: 'string' } } };

// The user object schema is duplicated.
fastify.get('/user/:id', { schema: { response: { 200: userObject } } }, (req, reply) => { /* handler */ });

fastify.post('/users', { schema: { body: userObject, response: { 201: userObject } } }, (req, reply) => { /* handler */ });
```

**Correct (Registering the schema once with `addSchema` and referencing it with `$ref` keeps code DRY and improves performance):**

```javascript
const fastify = require('fastify')();

// Add the shared schema once with a unique ID.
fastify.addSchema({
  $id: 'user',
  type: 'object',
  properties: {
    id: { type: 'string' },
    name: { type: 'string' }
  }
});

// Reference the schema using its ID.
fastify.get('/user/:id', { schema: { response: { 200: { $ref: 'user#' } } } }, (req, reply) => { /* handler */ });

fastify.post('/users', { schema: { body: { $ref: 'user#' }, response: { 201: { $ref: 'user#' } } } }, (req, reply) => { /* handler */ });
```

Reference: [Fastify Docs - Validation and Serialization](https://fastify.dev/docs/latest/Reference/Validation-and-Serialization/#reuse-schema)
