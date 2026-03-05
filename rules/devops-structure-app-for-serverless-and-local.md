---
title: Structure App for Both Serverless and Local Execution
impact: CRITICAL
impactDescription: Enables local development and testing while allowing serverless deployment from the same codebase.
tags: devops, serverless, testing, arch
---

## Structure App for Both Serverless and Local Execution

**Impact: CRITICAL (Enables local development and testing while allowing serverless deployment from the same codebase.)**

To allow a Fastify application to be deployed to a serverless environment (like AWS Lambda) and also run locally for development, you must separate the app's initialization logic from the server's `listen()` call. The initialization function should be exported for the serverless handler, while the `listen()` call should only be executed when the file is run directly as a script.

**Incorrect (The server always tries to listen on a port, which is not how serverless environments work and makes the file non-importable for a serverless handler):**

```javascript
// app.js
const fastify = require('fastify')();

fastify.get('/', (request, reply) => reply.send({ hello: 'world' }));

// This will fail or be ignored in a serverless environment.
fastify.listen({ port: 3000 }, (err) => {
  if (err) console.error(err);
});

module.exports = fastify;
```

**Correct (The app is only started when run directly, otherwise the init function is exported for the serverless wrapper):**

```javascript
// app.js
const fastify = require('fastify');

function init() {
  const app = fastify();
  app.get('/', (request, reply) => reply.send({ hello: 'world' }));
  return app;
}

if (require.main === module) {
  // Called directly via "node app.js". Start the server.
  init().listen({ port: 3000 }, (err) => {
    if (err) console.error(err);
    console.log('Server listening on port 3000');
  });
} else {
  // Required as a module by a serverless handler. Export the init function.
  module.exports = init;
}
```

Reference: Fastify Docs - Serverless