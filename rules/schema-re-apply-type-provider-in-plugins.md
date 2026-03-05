---
title: Re-apply Type Provider Context in Encapsulated Plugins
impact: CRITICAL
impactDescription: Maintains end-to-end type safety across encapsulated plugins.
tags: arch, plugins, typescript, typesafety
---

## Re-apply Type Provider Context in Encapsulated Plugins

**Impact: CRITICAL (Maintains end-to-end type safety across encapsulated plugins.)**

When using a TypeScript Type Provider (like `@fastify/type-provider-typebox`), the type context is not automatically inherited by encapsulated plugins. To maintain type safety within a plugin, you must re-apply the type provider by calling `fastify.withTypeProvider<...>()` on the encapsulated `fastify` instance passed to the plugin.

**Incorrect (Without re-applying the type provider, `req.body` inside the plugin loses its strong type and becomes `any`):**

```typescript
import Fastify, { FastifyInstance } from 'fastify';
import { TypeBoxTypeProvider } from '@fastify/type-provider-typebox';
import { Type } from '@sinclair/typebox';

const server = Fastify().withTypeProvider<TypeBoxTypeProvider>();

function incorrectPlugin(fastify: FastifyInstance, opts, done) {
  // This route loses type safety because withTypeProvider was not called.
  fastify.post('/user', { schema: { body: Type.Object({ name: Type.String() }) } }, (req) => {
    // `req.body` is `any`, so `req.body.name` has no type checking.
    console.log(req.body.name);
  });
  done();
}

server.register(incorrectPlugin);
```

**Correct (Calling `withTypeProvider()` on the `fastify` instance inside the plugin re-applies the type context, ensuring type safety):**

```typescript
import Fastify, { FastifyInstance } from 'fastify';
import { TypeBoxTypeProvider } from '@fastify/type-provider-typebox';
import { Type } from '@sinclair/typebox';

const server = Fastify().withTypeProvider<TypeBoxTypeProvider>();

function correctPlugin(fastify: FastifyInstance, opts, done) {
  const typedInstance = fastify.withTypeProvider<TypeBoxTypeProvider>();

  typedInstance.post('/user', { schema: { body: Type.Object({ name: Type.String() }) } }, (req) => {
    // This is now type-safe. `req.body` is correctly typed as `{ name: string }`.
    console.log(req.body.name);
  });
  done();
}

server.register(correctPlugin);
```

Reference: Fastify Docs - Type Providers