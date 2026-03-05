---
title: Customize AJV for Advanced Validation
impact: HIGH
impactDescription: Makes APIs more robust by handling common data formats automatically.
tags: schema, validation, ajv, coercion
---

## Customize AJV for Advanced Validation

**Impact: HIGH (Makes APIs more robust by handling common data formats automatically.)**

To enable advanced validation features like type coercion, provide a custom AJV configuration in the Fastify server options. This allows you to tailor the validation engine to your application's specific needs, such as automatically converting string query parameters to numbers.

**Incorrect (The default configuration is strict and will fail validation if a query parameter `/?page="1"` is passed for a `number` type):**

```javascript
const fastify = require('fastify')();

const schema = {
  querystring: {
    type: 'object',
    properties: { page: { type: 'number' } },
    required: ['page']
  }
};

// A request to /?page="1" will fail validation because "1" is a string.
fastify.get('/', { schema }, (req, reply) => {
  reply.send({ page: req.query.page });
});
```

**Correct (Enabling `coerceTypes: true` allows AJV to automatically convert strings to numbers, making the API more flexible):**

```javascript
const fastify = require('fastify')({
  ajv: {
    customOptions: {
      coerceTypes: true // Enable type coercion
    }
  }
});

const schema = { querystring: { type: 'object', properties: { page: { type: 'number' } }, required: ['page'] } };

// A request to /?page="1" will now pass validation, and req.query.page will be the number 1.
fastify.get('/', { schema }, (req, reply) => {
  reply.send({ page: req.query.page, type: typeof req.query.page });
});
```

Reference: Fastify Docs - Validation and Serialization