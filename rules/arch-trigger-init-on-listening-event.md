---
title: Trigger Post-Listen Initialization Using the `listening` Event
impact: MEDIUM
impactDescription: Decouples server startup from initialization logic that requires a listening server.
tags: arch, lifecycle, startup, plugins
---

## Trigger Post-Listen Initialization Using the `listening` Event

**Impact: MEDIUM (Decouples server startup from initialization logic that requires a listening server.)**

For initialization tasks that must run *after* the server has bound to a port (e.g., to receive an OAuth callback), attach a listener to the underlying Node.js server's `listening` event. This pattern, typically implemented in a plugin, cleanly separates application logic from server startup code.

**Incorrect (Placing complex initialization logic inside the `listen` callback mixes concerns and bloats the main server file):**

```javascript
// server.js
const fastify = require('fastify')({ logger: true });
const { initialize } = require('./auth-service');

fastify.listen({ port: 3000 }, (err, address) => {
  if (err) { /* handle error */ }
  // Complex initialization logic is mixed with server startup.
  initialize(address)
    .catch(err => {
      fastify.log.error(err, 'Auth initialization failed');
      fastify.close();
    });
});
```

**Correct (A dedicated plugin encapsulates the initialization logic and hooks into the `listening` event):**

```javascript
// plugins/auth-initializer.js
const fp = require('fastify-plugin');
const { initialize } = require('../auth-service');

async function authInitializer(fastify, options) {
  fastify.server.on('listening', () => {
    initialize(fastify.server.address()).catch(err => {
      fastify.log.error(err, 'Auth initialization failed');
      fastify.close(); // Shut down if initialization fails.
    });
  });
}
module.exports = fp(authInitializer);

// server.js
const fastify = require('fastify')({ logger: true });
fastify.register(require('./plugins/auth-initializer'));
fastify.listen({ port: 3000 });
```

Reference: Fastify Docs - Delay Accepting Requests