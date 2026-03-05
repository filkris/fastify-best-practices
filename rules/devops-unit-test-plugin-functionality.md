---
title: Unit Test Plugin Functionality in Isolation
impact: CRITICAL
impactDescription: Ensures plugin reliability, functionality, and prevents regressions.
tags: devops, testing, plugins, arch
---

## Unit Test Plugin Functionality in Isolation

**Impact: CRITICAL (Ensures plugin reliability, functionality, and prevents regressions.)**

When testing a plugin, you must create tests that validate its specific functionality in isolation. Do not rely on testing it as part of a larger application. A proper plugin test builds a temporary Fastify instance, registers only the plugin, and asserts that its specific additions (like decorators or hooks) work as expected.

**Incorrect (Testing a route in the main app that happens to use the plugin does not properly test the plugin itself):**

```javascript
// test/app-routes.test.js
const { test } = require('node:test');
const buildApp = require('../app'); // Builds the full application

test('main route should work', async t => {
  const app = buildApp();
  // This test passes, but doesn't confirm if the `db` decorator
  // from the plugin is actually what's being used or if it's mocked.
  const res = await app.inject({ method: 'GET', url: '/users/1' });
  t.assert.strictEqual(res.statusCode, 200);
});
```

**Correct (A dedicated test file for the plugin builds a minimal Fastify instance to test only the plugin's functionality):**

```javascript
// test/plugins/db.test.js
const { test } = require('node:test');
const Fastify = require('fastify');
const dbPlugin = require('../../plugins/db');

test('db plugin should decorate fastify instance', async t => {
  const fastify = Fastify();
  // Register only the plugin being tested.
  fastify.register(dbPlugin);
  await fastify.ready();

  // Directly assert that the plugin added the decorator.
  t.assert.ok(fastify.db, 'db decorator should be available');
  t.assert.strictEqual(typeof fastify.db.query, 'function');

  await fastify.close();
});
```

Reference: Fastify Docs - Testing Plugins