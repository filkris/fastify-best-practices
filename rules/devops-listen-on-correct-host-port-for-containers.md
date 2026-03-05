---
title: Listen on `0.0.0.0` and `process.env.PORT` for Containerized Environments
impact: CRITICAL
impactDescription: Required for the application to be reachable in container-based serverless platforms like Google Cloud Run.
tags: devops, serverless, docker, cloud-run
---

## Listen on `0.0.0.0` and `process.env.PORT` for Containerized Environments

**Impact: CRITICAL (Required for the application to be reachable in container-based serverless platforms like Google Cloud Run.)**

When deploying a Fastify application inside a container (e.g., Docker for Google Cloud Run, AWS Fargate), you must configure the server to listen on the host `0.0.0.0` to accept connections from outside the container. The port should be read from the `process.env.PORT` environment variable, which is set by the platform.

**Incorrect (Hardcoding `localhost` and a specific port will prevent the container from receiving external traffic):**

```javascript
const fastify = require('fastify')();

async function start() {
  try {
    // This will only accept connections from within the container itself.
    await fastify.listen({ port: 3000, host: '127.0.0.1' });
  } catch (err) {
    fastify.log.error(err);
    process.exit(1);
  }
}
start();
```

**Correct (The server correctly binds to the platform-provided port and accepts external connections):**

```javascript
const fastify = require('fastify')();

async function start() {
  // Google Cloud Run and similar platforms set the K_SERVICE env var.
  const IS_IN_CONTAINER = process.env.K_SERVICE !== undefined;
  const port = process.env.PORT || 3000;
  // The host must be '0.0.0.0' to be reachable in a container.
  const host = IS_IN_CONTAINER ? '0.0.0.0' : undefined;

  await fastify.listen({ port, host });
}
start();
```

Reference: Fastify Docs - Serverless (Google Cloud Run)