---
title: Declare Plugin Version and Dependencies with fastify-plugin
impact: HIGH
impactDescription: Ensures plugin compatibility, prevents runtime errors, and guarantees correct registration order.
tags: arch, plugins, dependencies, versioning
---

## Declare Plugin Version and Dependencies with fastify-plugin

**Impact: HIGH (Ensures plugin compatibility, prevents runtime errors, and guarantees correct registration order.)**

When wrapping a plugin with `fastify-plugin`, you must provide metadata to declare the supported Fastify version range and any plugin dependencies. This prevents runtime errors from version mismatches and ensures that dependent plugins are loaded in the correct order.

**Incorrect (The plugin relies on `fastify-sensible` but does not declare it as a dependency, which could lead to load-order errors):**

```javascript
const fp = require('fastify-plugin');

async function myPlugin(fastify, opts) {
  // This relies on a decorator from another plugin but doesn't declare it.
  fastify.decorate('myUtil', () => fastify.httpErrors.badRequest());
}

// No metadata is provided.
module.exports = fp(myPlugin);
```

**Correct (Metadata ensures Fastify version compatibility and that `fastify-sensible` is loaded before this plugin):**

```javascript
const fp = require('fastify-plugin');

async function myPlugin(fastify, opts) {
  fastify.decorate('myUtil', () => fastify.httpErrors.badRequest());
}

// Metadata ensures Fastify version compatibility and dependency loading order.
module.exports = fp(myPlugin, {
  fastify: '4.x',
  dependencies: ['fastify-sensible']
});
```

Reference: [Fastify Docs - Plugins](https://fastify.dev/docs/latest/Reference/Plugins/#manage-dependencies)
