---
title: Add Custom Content-Type Parser for Google Cloud Functions
impact: CRITICAL
impactDescription: Fixes broken request bodies for POST/PATCH requests on Google Cloud Functions.
tags: handler, serverless, gcp, parsing
---

## Add Custom Content-Type Parser for Google Cloud Functions

**Impact: CRITICAL (Fixes broken request bodies for POST/PATCH requests on Google Cloud Functions.)**

The Google Cloud Functions (GCF) platform pre-parses the body of incoming `application/json` requests before they reach the Fastify instance. This interferes with Fastify's internal parser. To fix this, you must add a custom `contentTypeParser` for `application/json` that correctly extracts the pre-parsed body from the request object provided by GCF.

**Incorrect (Without the custom parser, `request.body` will be empty or incorrect for JSON POST/PATCH requests on GCF):**

```javascript
const fastify = require('fastify')();

fastify.post('/hello', (request, reply) => {
  // On GCF, request.body will be empty here.
  const { name } = request.body;
  reply.send({ message: `Hello ${name || 'World'}!` });
});

exports.fastifyFunction = async (request, reply) => {
  await fastify.ready();
  fastify.server.emit('request', request, reply);
};
```

**Correct (The custom parser tells Fastify how to find the body that GCF has already parsed):**

```javascript
const fastify = require('fastify')();

// Add the custom parser to handle GCF's pre-parsed body.
fastify.addContentTypeParser('application/json', {}, (req, body, done) => {
  // The actual body is on the `body` property of the object GCF provides.
  done(null, body.body);
});

fastify.post('/hello', (request, reply) => {
  const { name } = request.body;
  reply.send({ message: `Hello ${name}!` });
});

exports.fastifyFunction = async (request, reply) => {
  await fastify.ready();
  fastify.server.emit('request', request, reply);
};
```

Reference: Fastify Docs - Serverless (Google Cloud Functions)