---
title: Always Close the Fastify Instance in Tests
impact: CRITICAL
impactDescription: Prevents hanging test processes and resource leaks from open connections.
tags: devops, testing, resource-management
---

## Always Close the Fastify Instance in Tests

**Impact: CRITICAL (Prevents hanging test processes and resource leaks from open connections.)**

At the end of each test file or suite where a Fastify instance is created, you must call `fastify.close()` to shut down the server and release any open resources, such as database connections. Failing to do so will cause the test runner to hang.

**Incorrect (The test finishes, but the Fastify instance and its connections remain open, causing the process to hang):**

```javascript
const { test } = require('node:test');
const buildFastify = require('./app');

test('A test that forgets to close the server', async t => {
  const fastify = buildFastify();

  const response = await fastify.inject({ method: 'GET', url: '/' });
  t.assert.strictEqual(response.statusCode, 200);

  // The server is never closed. The test process will not exit.
});
```

**Correct (Using the test runner's teardown hook ensures `fastify.close()` is always called, allowing a clean exit):**

```javascript
const { test } = require('node:test');
const buildFastify = require('./app');

test('A test that properly closes the server', async t => {
  const fastify = buildFastify();

  // Use the test framework's teardown hook to guarantee cleanup.
  t.after(() => fastify.close());

  const response = await fastify.inject({ method: 'GET', url: '/' });
  t.assert.strictEqual(response.statusCode, 200);
});
```

Reference: Fastify Docs - Testing