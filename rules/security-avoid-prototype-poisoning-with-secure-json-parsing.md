---
title: Rely on Fastify's Built-in Parser to Prevent Prototype Poisoning
impact: CRITICAL
impactDescription: Protects against a common and severe security vulnerability.
tags: security, parsing, prototype-poisoning
---

## Rely on Fastify's Built-in Parser to Prevent Prototype Poisoning

**Impact: CRITICAL (Protects against a common and severe security vulnerability.)**

Fastify's default JSON parser automatically protects against prototype poisoning vulnerabilities. Avoid manually parsing JSON request bodies or using methods like `Object.assign` and object spreading (`{...obj}`) before validation, as this can re-introduce the vulnerability that Fastify protects against.

**Incorrect (Manually cloning a JSON payload with `Object.assign` in a hook can activate a malicious `__proto__` property, bypassing security measures):**

```javascript
const fastify = require('fastify')();

// This hook manually re-parses and clones the body, re-introducing the vulnerability.
fastify.addHook('preValidation', (request, reply, done) => {
  if (request.body) {
    // This is dangerous. Object.assign can be tricked by a `__proto__` property.
    const clonedBody = Object.assign({}, request.body);
    request.body = clonedBody; // The cloned body might now have a poisoned prototype.
  }
  done();
});

fastify.post('/', { schema: { body: { type: 'object', properties: { name: { type: 'string' } } } } }, (req, reply) => {
  // An attacker could have injected properties via the prototype.
  console.log(req.body.isAdmin); // Potentially true
  reply.send({ status: 'ok' });
});
```

**Correct (Trust Fastify's built-in, secure parser and access `request.body` directly without any manual pre-processing):**

```javascript
const fastify = require('fastify')();

// No manual parsing hook is needed. Fastify handles it securely.

fastify.post('/', { schema: { body: { type: 'object', properties: { name: { type: 'string' } } } } }, (req, reply) => {
  // Fastify has already parsed the body securely.
  // A malicious `__proto__` in the raw JSON will not affect the req.body object.
  console.log(req.body.isAdmin); // undefined
  reply.send({ status: 'ok' });
});
```

Reference: Fastify Docs - Prototype Poisoning