---
title: Infer Route Types from JSON Schema for Type Safety
impact: HIGH
impactDescription: Creates a single source of truth, ensuring compile-time safety matches runtime behavior.
tags: schema, typescript, typesafety
---

## Infer Route Types from JSON Schema for Type Safety

**Impact: HIGH (Creates a single source of truth, ensuring compile-time safety matches runtime behavior.)**

In TypeScript, avoid defining manual interfaces for your routes that can diverge from your runtime validation schemas. Instead, use a type provider or a library like `json-schema-to-ts` to automatically generate TypeScript types from your JSON schemas, creating a single source of truth.

**Incorrect (A manual `interface` and a separate `schema` can diverge, leading to a mismatch between static types and runtime validation):**

```typescript
import fastify, { FastifyRequest } from 'fastify';

const app = fastify();

// 1. Manual type definition
interface Body { name: string; age: number; } // Mismatch: age is a number

// 2. Runtime validation schema
const schema = {
  body: {
    type: 'object',
    properties: { name: { type: 'string' }, age: { type: 'string' } }, // Mismatch: age is a string
    required: ['name', 'age']
  }
};

app.post('/', { schema }, (req: FastifyRequest<{ Body: Body }>, reply) => {
  // Type system thinks `req.body.age` is a number, but at runtime it's a string.
  console.log(req.body.age.toFixed(2)); // Throws a runtime error.
});
```

**Correct (Using a type provider or `json-schema-to-ts` with `as const` infers types directly from the schema):**

```typescript
import fastify from 'fastify';
import { FromSchema } from 'json-schema-to-ts';

const app = fastify();

// Define the schema once, using `as const`
const schema = {
  body: {
    type: 'object',
    properties: { name: { type: 'string' }, age: { type: 'number' } },
    required: ['name', 'age']
  }
} as const; // `as const` is critical for type inference

app.post<{ Body: FromSchema<typeof schema.body> }>('/', { schema }, (req, reply) => {
  // `req.body` is now correctly and automatically typed as `{ name: string; age: number; }`
  console.log(req.body.age.toFixed(2)); // This is now type-safe.
  reply.send({ name: req.body.name, age: req.body.age });
});
```

Reference: Fastify Docs - TypeScript