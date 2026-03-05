---
title: Register Specific Content-Type Parsers After General Ones
impact: MEDIUM
impactDescription: Ensures the correct parser is invoked for overlapping or vendor-specific content types.
tags: api, parsing, lifecycle
---

## Register Specific Content-Type Parsers After General Ones

**Impact: MEDIUM (Ensures the correct parser is invoked for overlapping or vendor-specific content types.)**

Fastify resolves content-type parsers in Last-In, First-Out (LIFO) order. When you have overlapping content types (e.g., a general `application/vnd.custom` and a specific `application/vnd.custom+xml`), you must register the most general parser *first* and the most specific parser *last* to ensure the correct one is matched.

**Incorrect (The more general parser is registered last, so it will incorrectly match requests intended for the specific parser):**

```javascript
const fastify = require('fastify')();

// 1. Specific parser is registered first.
fastify.addContentTypeParser('application/vnd.custom+xml', (req, body, done) => {
  console.log('XML parser called');
  done(null, body);
});

// 2. General parser is registered last. It will be checked first.
fastify.addContentTypeParser('application/vnd.custom', (req, body, done) => {
  console.log('Generic parser called'); // This will always be called.
  done(null, body);
});

// A request with 'Content-Type: application/vnd.custom+xml' will be handled by the generic parser.
```

**Correct (The specific parser is registered last, so it is checked first and correctly matched):**

```javascript
const fastify = require('fastify')();

// 1. General parser is registered first.
fastify.addContentTypeParser('application/vnd.custom', (req, body, done) => {
  console.log('Generic parser called');
  done(null, body);
});

// 2. Specific parser is registered last. It will be checked first.
fastify.addContentTypeParser('application/vnd.custom+xml', (req, body, done) => {
  console.log('XML parser called'); // This will be called for the specific content type.
  done(null, body);
});
```

Reference: Fastify Docs - Content-Type Parser