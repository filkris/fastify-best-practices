---
title: Enable HTTP/2 with an HTTPS Configuration for Browser Support
impact: CRITICAL
impactDescription: Required for modern browser compatibility and the performance benefits of HTTP/2.
tags: perf, http2, https, security
---

## Enable HTTP/2 with an HTTPS Configuration for Browser Support

**Impact: CRITICAL (Required for modern browser compatibility and the performance benefits of HTTP/2.)**

To enable HTTP/2 in a way that is compatible with modern browsers, you must instantiate Fastify with both the `http2` option set to `true` and a valid `https` configuration object. Browsers do not support HTTP/2 over unencrypted, plaintext connections (`h2c`), only over secure connections (`h2`).

**Incorrect (This server will not be accessible via HTTP/2 from a browser because it is not served over a secure connection):**

```javascript
const fastify = require('fastify')({
  // This enables h2c, which is not supported by browsers.
  http2: true
});

fastify.get('/', (request, reply) => {
  reply.code(200).send({ protocol: request.raw.httpVersion });
});

fastify.listen({ port: 3000 });
```

**Correct (Providing both `http2: true` and an `https` object creates a secure server that can negotiate an HTTP/2 connection with browsers):**

```javascript
const fs = require('node:fs');
const path = require('node:path');
const fastify = require('fastify')({
  http2: true,
  https: {
    key: fs.readFileSync(path.join(__dirname, 'https.key')),
    cert: fs.readFileSync(path.join(__dirname, 'https.cert'))
  }
});

fastify.get('/', (request, reply) => {
  reply.code(200).send({ protocol: request.raw.httpVersion });
});

fastify.listen({ port: 3000 });
```

Reference: Fastify Docs - HTTP2