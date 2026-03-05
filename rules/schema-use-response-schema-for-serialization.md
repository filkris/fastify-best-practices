---
title: Use Response Schemas for Faster Serialization and Security
impact: HIGH
impactDescription: Drastically increases throughput and prevents accidental disclosure of sensitive data.
tags: schema, serialization, performance, security
---

## Use Response Schemas for Faster Serialization and Security

**Impact: HIGH (Drastically increases throughput and prevents accidental disclosure of sensitive data.)**

You must define a `response` schema for your routes. This allows Fastify to use `fast-json-stringify`, a highly performant serializer that is significantly faster than `JSON.stringify`. It also acts as a whitelist, preventing sensitive data from being accidentally exposed in the API response.

**Incorrect (Returning an object without a response schema is slow and can leak sensitive data like a user's password hash):**

```javascript
const fastify = require('fastify')();

fastify.get('/user/:id', async (req, reply) => {
  const user = {
    id: req.params.id,
    email: 'test@example.com',
    passwordHash: 'a-very-long-and-secret-hash' // This will be exposed.
  };
  // Uses the slower, default JSON.stringify and sends all properties.
  return user;
});
```

**Correct (The response schema ensures only whitelisted properties are serialized, and uses a much faster engine):**

```javascript
const fastify = require('fastify')();

const schema = {
  response: {
    200: {
      type: 'object',
      properties: {
        id: { type: 'string' },
        email: { type: 'string' }
        // The passwordHash property is omitted and will not be sent.
      }
    }
  }
};

fastify.get('/user/:id', { schema }, async (req, reply) => {
  const user = { id: req.params.id, email: 'test@example.com', passwordHash: 'a-very-long-and-secret-hash' };
  return user; // Only id and email will be serialized.
});
```

Reference: Fastify Docs - Validation and Serialization