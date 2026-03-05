---
title: Redact Sensitive Information from Logs
impact: CRITICAL
impactDescription: Prevents leaking sensitive data like API keys or session tokens into application logs.
tags: security, logging, pii
---

## Redact Sensitive Information from Logs

**Impact: CRITICAL (Prevents leaking sensitive data like API keys or session tokens into application logs.)**

To prevent sensitive information from being written to logs, you must use the logger's `redact` option. Specify an array of JSON paths pointing to the properties on the log object that should be obscured. This is essential for protecting data like authorization headers, passwords, or personally identifiable information (PII).

**Incorrect (Logging the entire `request.headers` object directly can expose sensitive tokens and credentials):**

```javascript
const fastify = require('fastify')({
  logger: {
    serializers: {
      req(request) {
        return {
          method: request.method,
          url: request.url,
          // DANGEROUS: This will log the 'authorization' header.
          headers: request.headers
        };
      }
    }
  }
});
```

**Correct (The `redact` option automatically censors the specified fields in the final log output):**

```javascript
const fastify = require('fastify')({
  logger: {
    // Specify the paths to redact.
    redact: ['req.headers.authorization', 'req.body.password'],
    level: 'info',
    serializers: {
      req: (req) => ({ /* ... your req serializer ... */ })
    }
  }
});
```

Reference: Fastify Docs - Log Redaction