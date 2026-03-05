---
title: Use `fastify.inject()` for Fast and Reliable API Testing
impact: HIGH
impactDescription: Avoids network overhead, leading to faster and more stable tests.
tags: devops, testing, performance
---

## Use `fastify.inject()` for Fast and Reliable API Testing

**Impact: HIGH (Avoids network overhead, leading to faster and more stable tests.)**

For unit and integration tests, use Fastify's built-in injection mechanism, `fastify.inject()`. This simulates HTTP requests directly without going through the network stack, resulting in significantly faster and more reliable tests compared to running a live server and using an HTTP client.

**Incorrect (Starting a live server for tests is slow, requires port management, and is more prone to intermittent failures):**

```javascript
const { test } = require('node:test');
const buildFastify = require('./app');

test('GET `/` route with a live server', async t => {
  const fastify = buildFastify();
  await fastify.listen(); // Starts a real server on a random port.

  const port = fastify.server.address().port;
  const response = await fetch(`http://localhost:${port}`); // Network request.

  t.assert.strictEqual(response.status, 200);
  await fastify.close();
});
```

**Correct (Using `fastify.inject()` is fast, requires no network, and is the idiomatic way to test Fastify applications):**

```javascript
const { test } = require('node:test');
const buildFastify = require('./app');

test('GET `/` route with injection', async t => {
  const fastify = buildFastify();
  t.after(() => fastify.close()); // Ensure server is closed after test.

  // Simulates a request directly.
  const response = await fastify.inject({
    method: 'GET',
    url: '/'
  });

  t.assert.strictEqual(response.statusCode, 200);
  t.assert.deepStrictEqual(response.json(), { hello: 'world' });
});
```

Reference: [Fastify Docs - Testing](https://fastify.dev/docs/latest/Reference/Testing/#benefits-of-using-fastifyinject)
