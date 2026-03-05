---
title: Use `fluent-json-schema` for Programmatic Schema Definition
impact: MEDIUM
impactDescription: Improves schema readability, reusability, and maintainability.
tags: schema, validation, fluent-schema
---

## Use `fluent-json-schema` for Programmatic Schema Definition

**Impact: MEDIUM (Improves schema readability, reusability, and maintainability.)**

For defining validation and serialization schemas, use the `fluent-json-schema` library instead of writing raw JSON objects. This provides a chainable, programmatic API that makes schemas easier to read, compose, and reuse, reducing the likelihood of typos and structural errors.

**Incorrect (Defining complex schemas as large, raw JSON objects is verbose and hard to maintain):**

```javascript
const bodyJsonSchema = {
  type: 'object',
  required: ['requiredKey'],
  properties: {
    someKey: { type: 'string' },
    someOtherKey: { type: 'number' },
    requiredKey: {
      type: 'array',
      maxItems: 3,
      items: { type: 'integer' }
    }
  }
};

const schema = { body: bodyJsonSchema };
fastify.post('/the/url', { schema }, handler);
```

**Correct (Using `fluent-json-schema` provides a clean, readable, and chainable interface for building the same schema):**

```javascript
const S = require('fluent-json-schema');

const bodyJsonSchema = S.object()
  .prop('someKey', S.string())
  .prop('someOtherKey', S.number())
  .prop('requiredKey', S.array().maxItems(3).items(S.integer()).required());

// The `.valueOf()` method is not needed when passing to the schema option.
const schema = { body: bodyJsonSchema };

fastify.post('/the/url', { schema }, handler);
```

Reference: [Fastify Docs - Fluent Schema](https://fastify.dev/docs/latest/Guides/Fluent-Schema/)
