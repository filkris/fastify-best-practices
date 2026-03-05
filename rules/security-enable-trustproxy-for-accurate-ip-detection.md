---
title: Enable `trustProxy` for Accurate IP Detection Behind a Proxy
impact: HIGH
impactDescription: Ensures accurate client IP detection for security features like rate limiting.
tags: security, devops, proxy
---

## Enable `trustProxy` for Accurate IP Detection Behind a Proxy

**Impact: HIGH (Ensures accurate client IP detection for security features like rate limiting.)**

When your Fastify application runs behind a reverse proxy (like Nginx or a load balancer), the `request.ip` property will report the proxy's IP address by default. To correctly identify the originating client's IP address from the `X-Forwarded-For` header, you must enable the `trustProxy` option in the Fastify server constructor.

**Incorrect (Without `trustProxy`, `request.ip` will report the proxy's IP, not the client's, making it unreliable for security or logging):**

```javascript
// Assuming this server is behind a proxy at 127.0.0.1
const fastify = require('fastify')();

fastify.get('/', (request, reply) => {
  // If a client with IP 8.8.8.8 makes a request,
  // request.ip will be '127.0.0.1' (the proxy's IP), not '8.8.8.8'.
  return { ip: request.ip, ips: request.ips };
});
```

**Correct (Instantiating Fastify with `trustProxy: true` tells it to respect the `X-Forwarded-For` header):**

```javascript
// Assuming this server is behind a proxy at 127.0.0.1
const fastify = require('fastify')({
  trustProxy: true
});

fastify.get('/', (request, reply) => {
  // If a client with IP 8.8.8.8 makes a request through the proxy,
  // the proxy adds 'X-Forwarded-For: 8.8.8.8'.
  // request.ip will now correctly be '8.8.8.8'.
  // request.ips will be ['127.0.0.1', '8.8.8.8'].
  return { ip: request.ip, ips: request.ips };
});
```

Reference: Fastify Docs - Request