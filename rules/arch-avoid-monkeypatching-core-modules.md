---
title: Do Not Monkey-Patch Core Node.js Modules
impact: CRITICAL
impactDescription: Prevents unpredictable behavior, conflicts, and breaking changes across the application.
tags: arch, best-practice, plugins
---

## Do Not Monkey-Patch Core Node.js Modules

**Impact: CRITICAL (Prevents unpredictable behavior, conflicts, and breaking changes across the application.)**

Fastify's design principles forbid altering core Node.js objects. Monkey-patching can lead to unpredictable behavior and conflicts with other dependencies. Instead, use Fastify's decorator API to extend functionality in a safe, encapsulated way.

**Incorrect (Modifying the prototype of a core module is dangerous and affects the entire application globally):**

```javascript
const http = require('node:http');
const fastify = require('fastify')();

// DANGEROUS: Modifying the prototype of a core module.
http.ServerResponse.prototype.sendJson = function (payload) {
  this.setHeader('Content-Type', 'application/json');
  this.end(JSON.stringify(payload));
};

fastify.get('/', (request, reply) => {
  // This relies on a global modification and is not an idiomatic Fastify pattern.
  reply.raw.sendJson({ hello: 'world' });
});
```

**Correct (Using `decorateReply` within a plugin adds the method safely and is scoped by Fastify's encapsulation model):**

```javascript
const fastify = require('fastify')();
const fp = require('fastify-plugin');

async function customReplyPlugin(fastify, options) {
  fastify.decorateReply('sendJson', function (payload) {
    this.type('application/json').send(payload);
  });
}

fastify.register(fp(customReplyPlugin));

fastify.get('/', (request, reply) => {
  reply.sendJson({ hello: 'world' });
});
```

Reference: Fastify Docs - Principles