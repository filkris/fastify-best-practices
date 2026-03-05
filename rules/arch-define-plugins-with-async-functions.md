---
title: Define Plugins Using `async` Functions
impact: MEDIUM
impactDescription: Simplifies asynchronous logic and improves code readability by avoiding callbacks.
tags: arch, plugins, async, style-guide
---

## Define Plugins Using `async` Functions

**Impact: MEDIUM (Simplifies asynchronous logic and improves code readability by avoiding callbacks.)**

Instead of using the traditional `done` callback, define your plugin as an `async` function. This is the modern and recommended approach for handling asynchronous operations within a plugin (such as connecting to a database), as it leads to cleaner, more readable code.

**Incorrect (Using the `done` callback for asynchronous operations can lead to more complex, nested code):**

```javascript
const fp = require('fastify-plugin');

function dbPlugin(fastify, opts, done) {
  const db = require('db-library');
  db.connect(opts.url, (err, client) => {
    if (err) {
      // Errors must be passed to the done callback.
      return done(err);
    }
    fastify.decorate('db', client);
    done();
  });
}

module.exports = fp(dbPlugin);
```

**Correct (Using an `async` function allows for linear, easier-to-read asynchronous logic with `await`):**

```javascript
const fp = require('fastify-plugin');

async function dbPlugin(fastify, opts) {
  const db = require('db-library');
  const client = await db.connect(opts.url);
  fastify.decorate('db', client);
}

module.exports = fp(dbPlugin);
```

Reference: [Fastify Docs - Plugins](https://fastify.dev/docs/latest/Reference/Plugins/)
