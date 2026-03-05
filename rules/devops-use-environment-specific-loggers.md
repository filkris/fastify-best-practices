---
title: Use Environment-Specific Logger Configurations
impact: HIGH
impactDescription: Improves developer experience in development and optimizes for performance in production.
tags: devops, logging, performance
---

## Use Environment-Specific Logger Configurations

**Impact: HIGH (Improves developer experience in development and optimizes for performance in production.)**

To optimize logging, you must use different configurations for different environments. In development, use a human-readable transport like `pino-pretty` for easy debugging. In production, use the default high-performance JSON logger to enable efficient log processing and analysis by external services.

**Incorrect (Using the same simple logger for all environments is either inefficient for production or hard to read in development):**

```javascript
const fastify = require('fastify')({
  // This is either too verbose for development or not structured enough for production.
  logger: true
});
```

**Correct (A map is used to select the appropriate logger configuration based on the current `NODE_ENV`):**

```javascript
const environment = process.env.NODE_ENV || 'development';

const envToLogger = {
  development: {
    transport: {
      target: 'pino-pretty',
      options: {
        translateTime: 'HH:MM:ss Z',
        ignore: 'pid,hostname',
      },
    },
  },
  production: true, // Enables the default, high-performance JSON logger
  test: false,      // Disables logging for tests
};

const fastify = require('fastify')({
  // Select the logger based on the environment, defaulting to production settings.
  logger: envToLogger[environment] ?? true
});

// Note: `pino-pretty` must be installed as a development dependency.
// npm install -D pino-pretty
```

Reference: Fastify Docs - Logging