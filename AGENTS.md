# Fastify Best Practices

**Version 1.0.0**
Filkris Engineering
March 2026

> **Note:**
> This document is mainly for agents and LLMs to follow when maintaining,
> generating, or refactoring Fastify codebases. Humans
> may also find it useful, but guidance here is optimized for automation
> and consistency by AI-assisted workflows.

---

## Abstract

A comprehensive guide to building high-performance, scalable, and secure applications with Fastify, designed for AI agents and LLMs. Contains 50+ rules across 8 categories, prioritized by impact from critical (performance, architecture, security) to incremental (API design). Each rule provides a strict, atomic coding instruction with incorrect vs. correct implementations to guide automated refactoring and code generation.

---

## Table of Contents

1.  [Performance & Resource Management (perf)](#1-performance--resource-management-perf) — **CRITICAL**
    - 1.1 [Prefer the Built-in Logger for High-Performance Logging](#11-prefer-the-built-in-logger-for-high-performance-logging)
    - 1.2 [Enable HTTP/2 with an HTTPS Configuration for Browser Support](#12-enable-http2-with-an-https-configuration-for-browser-support)
    - 1.3 [Set `handlerTimeout` for Application-Level Request Timeouts](#13-set-handlertimeout-for-application-level-request-timeouts)
    - 1.4 Use `request.signal` for Cooperative Cancellation of Async Operations
2.  Application Architecture & Plugins (arch) — **CRITICAL**
    - 2.1 Define Plugins Using `async` Functions
    - 2.2 Use `fastify-plugin` to Expose Functionality to Parent Scopes
    - 2.3 Prefer Hooks Over Middleware to Access the Fastify Reply API
    - 2.4 Trigger Post-Listen Initialization Using the `listening` Event
    - 2.5 Use a Plugin to Enable Express-Style Middleware
    - 2.6 Prefer Native Fastify Plugins Over Generic Middleware
    - 2.7 Do Not Monkey-Patch Core Node.js Modules
    - 2.8 Use the `onClose` Hook for Graceful Database Connection Cleanup
    - 2.9 Leverage Plugin Encapsulation for Modular Architecture
    - 2.10 Pre-define Request/Reply Properties with Decorators for Performance
    - 2.11 Use Route Prefixing for Modular Routing
3.  Validation, Serialization & Type Safety (schema) — **HIGH**
    - 3.1 Customize AJV for Advanced Validation
    - 3.2 Use `fluent-json-schema` for Programmatic Schema Definition
    - 3.3 Infer Route Types from JSON Schema for Type Safety
    - 3.4 Re-apply Type Provider Context in Encapsulated Plugins
    - 3.5 Use Response Schemas for Faster Serialization and Security
    - 3.6 Use Shared Schemas with `$ref` for DRY Code
4.  Error Handling & Robustness (error) — **HIGH**
    - 4.1 Set a Custom Error Handler for Standardized Responses
    - 4.2 Use Encapsulated Error Handlers for Plugin-Specific Errors
    - 4.3 Do Not Send a Response in an `onError` Hook
    - 4.4 Always Throw `Error` Instances for Predictable Error Handling
5.  Security (security) — **HIGH**
    - 5.1 Rely on Fastify's Built-in Parser to Prevent Prototype Poisoning
    - 5.2 Avoid Shared State by Initializing Request/Reply Decorators in `onRequest`
    - 5.3 Redact Sensitive Information from Logs
    - 5.4 Enable `trustProxy` for Accurate IP Detection Behind a Proxy
6.  Handler & Lifecycle Logic (handler) — **MEDIUM**
    - 6.1 Await or Return `reply.send()` When Sending Streams in `async` Handlers
    - 6.2 Detect Client Aborts by Listening to `request.raw`'s `close` Event
    - 6.3 Add Custom Content-Type Parser for Google Cloud Functions
    - 6.4 Use Hooks for Cross-Cutting Concerns
    - 6.5 Log the Request Body in the `preHandler` Hook
    - 6.6 Do Not Mix `async` with the `done` Callback in Plugins
    - 6.7 Avoid Using `reply.raw` to Preserve Lifecycle Integrity
    - 6.8 Use the `parseAs` Option to Simplify Custom Content-Type Parsers
    - 6.9 Use `preSerialization` to Modify Payloads Before Serialization
    - 6.10 Conditionally Reject Requests Using an `onRequest` Hook
    - 6.11 Use `reply.redirect()` for HTTP Redirections
    - 6.12 Return `reply` When Sending a Response Asynchronously in an `async` Hook
7.  API Design & Routing (api) — **MEDIUM**
    - 7.1 Normalize Route Paths with `ignoreTrailingSlash`
    - 7.2 Register Specific Content-Type Parsers After General Ones
    - 7.3 Use Route Constraints for API Versioning
8.  Development & Deployment (devops) — **HIGH**
    - 8.1 Add a Benchmark Script for Performance Testing
    - 8.2 Await Server Start for Asynchronous Initialization
    - 8.3 Always Close the Fastify Instance in Tests
    - 8.4 Listen on `0.0.0.0` and `process.env.PORT` for Containerized Environments
    - 8.5 Use Environment-Specific Logger Configurations
    - 8.6 Use `fastify.inject()` for Fast and Reliable API Testing
    - 8.7 Separate Application Logic from Server Initialization for Testability
    - 8.8 Structure App for Both Serverless and Local Execution
    - 8.9 Unit Test Plugin Functionality in Isolation

---

## 1. Performance & Resource Management (perf)

**Impact: CRITICAL**

Optimizing for speed is a core Fastify principle. These rules focus on maximizing throughput and efficiently managing server resources to prevent bottlenecks.

### 1.1 Prefer the Built-in Logger for High-Performance Logging

**Impact: HIGH (Avoids performance penalties from synchronous I/O operations like `console.log`.)**

Fastify includes a built-in, high-performance logger (Pino) that operates asynchronously. Using synchronous methods like `console.log()` can block the Node.js event loop, significantly degrading your application's performance under load. Always use the logger provided on the `fastify` instance or the `request` object.

**Incorrect: Using `console.log` is synchronous and will block the event loop, harming performance**

```javascript
const fastify = require('fastify')();

fastify.post('/', (req, reply) => {
  // This is a synchronous I/O operation that blocks the event loop.
  console.log('Received request body:', req.body);
  reply.send({ status: 'ok' });
});
```

**Correct: Enable the logger and use the asynchronous `request.log` object to avoid blocking the event loop**

```javascript
const fastify = require('fastify')({
  // Enable the built-in logger.
  logger: true
});

fastify.post('/', (req, reply) => {
  // This is an asynchronous operation that does not block the event loop.
  // It also provides structured logging benefits.
  req.log.info({ body: req.body }, 'Received request body');
  reply.send({ status: 'ok' });
});
```

### 1.2 Enable HTTP/2 with an HTTPS Configuration for Browser Support

**Impact: CRITICAL (Required for modern browser compatibility and the performance benefits of HTTP/2.)**

To enable HTTP/2 in a way that is compatible with modern browsers, you must instantiate Fastify with both the `http2` option set to `true` and a valid `https` configuration object. Browsers do not support HTTP/2 over unencrypted, plaintext connections (`h2c`), only over secure connections (`h2`).

**Incorrect: This server will not be accessible via HTTP/2 from a browser because it is not served over a secure connection**

```javascript
const fastify = require('fastify')({
  // This enables h2c, which is not supported by browsers.
  http2: true
});

fastify.get('/', (request, reply) => {
  reply.code(200).send({ protocol: request.raw.httpVersion });
});

fastify.listen({ port: 3000 });
```

**Correct: Providing both `http2: true` and an `https` object creates a secure server that can negotiate an HTTP/2 connection with browsers**

```javascript
const fs = require('node:fs');
const path = require('node:path');
const fastify = require('fastify')({
  http2: true,
  https: {
    key: fs.readFileSync(path.join(__dirname, 'https.key')),
    cert: fs.readFileSync(path.join(__dirname, 'https.cert'))
  }
});

fastify.get('/', (request, reply) => {
  reply.code(200).send({ protocol: request.raw.httpVersion });
});

fastify.listen({ port: 3000 });
```

### 1.3 Set `handlerTimeout` for Application-Level Request Timeouts

**Impact: CRITICAL (Protects server from slow or hung handlers that can exhaust resources.)**

To protect your server from slow handlers, set a default `handlerTimeout` at the server level. This application-level timeout aborts the request lifecycle if it exceeds the specified duration, returning a `503 Service Unavailable` error. This is distinct from lower-level socket timeouts and works correctly across keep-alive connections.

**Incorrect: Not setting a timeout leaves the server vulnerable to handlers that run indefinitely, consuming resources**

```javascript
const fastify = require('fastify')();

// Without a timeout, this handler could hang forever if the external
// service is unresponsive, holding the connection open.
fastify.get('/data', async (request, reply) => {
  // Assumes Node.js 18+ where fetch is global.
  const response = await fetch('https://api.example.com/slow-endpoint');
  return response.json();
});
```

**Correct: Setting a global `handlerTimeout` and using `request.signal` for cooperative cancellation makes the application robust**

```javascript
const fastify = require('fastify')({
  // Set a global 10-second timeout for all routes.
  handlerTimeout: 10000
});
const fetch = require('node-fetch');

fastify.get('/data', async (request, reply) => {
  try {
    // Pass the signal to fetch. If the handler times out, this fetch
    // call will be aborted.
    const response = await fetch('https://api.example.com/slow-endpoint', {
      signal: request.signal
    });
    return response.json();
  } catch (err) {
    if (err.name === 'AbortError') request.log.warn('Request timed out');
    throw err; // Allow Fastify's error handler to manage the response.
  }
});
```

### 1.4 Use `request.signal` for Cooperative Cancellation of Async Operations

**Impact: CRITICAL (Prevents wasted server resources from aborted client requests or timeouts.)**

For long-running asynchronous operations within a route handler, such as `fetch` requests or database queries, you must pass the `request.signal` property to them. This allows the operation to be cancelled if the client aborts the request or if the route's `handlerTimeout` is exceeded, preventing wasted server resources.

**Incorrect: The `fetch` call will continue to run to completion on the server, even if the client has already disconnected**

```javascript
const fastify = require('fastify')();
const fetch = require('node-fetch');

fastify.get('/data', async (request, reply) => {
  try {
    const response = await fetch('https://api.example.com/slow-endpoint');
    const data = await response.json();
    return data;
  } catch (err) {
    return { error: err.message };
  }
});
```

**Correct: Passing `request.signal` links the operation's lifecycle to the request, allowing it to be cancelled automatically**

```javascript
const fastify = require('fastify')();
const fetch = require('node-fetch');

fastify.get('/data', async (request, reply) => {
  try {
    const response = await fetch('https://api.example.com/slow-endpoint', {
      signal: request.signal
    });
    const data = await response.json();
    return data;
  } catch (err) {
    if (err.name === 'AbortError') request.log.warn('Data fetch was aborted.');
    return { error: err.message };
  }
});
```

---

## 2. Application Architecture & Plugins (arch)

**Impact: CRITICAL**

Fastify's power comes from its plugin architecture. Correctly structuring your application with plugins, decorators, and hooks is essential for maintainability and scalability.

### 2.1 Define Plugins Using `async` Functions

**Impact: MEDIUM (Simplifies asynchronous logic and improves code readability by avoiding callbacks.)**

Instead of using the traditional `done` callback, define your plugin as an `async` function. This is the modern and recommended approach for handling asynchronous operations within a plugin (such as connecting to a database), as it leads to cleaner, more readable code.

**Incorrect: Using the `done` callback for asynchronous operations can lead to more complex, nested code**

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

**Correct: Using an `async` function allows for linear, easier-to-read asynchronous logic with `await`**

```javascript
const fp = require('fastify-plugin');

async function dbPlugin(fastify, opts) {
  const db = require('db-library');
  const client = await db.connect(opts.url);
  fastify.decorate('db', client);
}

module.exports = fp(dbPlugin);
```

### 2.2 Use `fastify-plugin` to Expose Functionality to Parent Scopes

**Impact: CRITICAL (Essential for creating a scalable, shared plugin architecture.)**

By default, Fastify plugins are fully encapsulated. To share functionality (like decorators or hooks) from a plugin with its parent and sibling scopes, you must wrap the plugin function with the `fastify-plugin` utility. This breaks the encapsulation for that specific plugin, making its additions globally accessible.

**Incorrect: The decorator `db` will only be available within this plugin's scope and will not be accessible in other routes**

```javascript
const fastify = require('fastify')();

// This plugin is encapsulated by default.
async function dbPlugin(fastify, options) {
  const db = { name: 'my-database' };
  fastify.decorate('db', db);
}

// Register the plugin without `fastify-plugin`.
fastify.register(dbPlugin);

fastify.get('/', (req, reply) => {
  // This will throw an error because `fastify.db` is not defined in this scope.
  reply.send({ dbName: fastify.db.name });
});
```

**Correct: Wrapping the plugin with `fp` makes the `db` decorator available to all routes registered after it**

```javascript
const fastify = require('fastify')();
const fp = require('fastify-plugin');

async function dbPlugin(fastify, options) {
  const db = { name: 'my-database' };
  fastify.decorate('db', db);
}

// Wrap the plugin with `fp` to make its decorators global.
fastify.register(fp(dbPlugin));

fastify.get('/', (req, reply) => {
  // This now works correctly.
  reply.send({ dbName: fastify.db.name });
});
```

### 2.3 Prefer Hooks Over Middleware to Access the Fastify Reply API

**Impact: CRITICAL (Ensures access to the full Fastify API and proper lifecycle integration.)**

Middleware (enabled via `@fastify/middie`) operates on raw Node.js `req` and `res` objects and does not have access to the decorated Fastify `Reply` instance or its methods like `reply.send()`. For logic that needs to interact with the Fastify API, you must use a hook (e.g., `preHandler`).

**Incorrect: Middleware receives the raw Node.js `res` object, so `res.send` is not a function and will throw a TypeError**

```javascript
const fastify = require('fastify')();
await fastify.register(require('@fastify/middie'));

fastify.use((req, res, next) => {
  // `res.send` is not a function on the raw Node response object.
  // This will cause a TypeError.
  res.send({ message: 'This will fail' });
});
```

**Correct: A hook has access to the full Fastify `request` and `reply` objects and is fully integrated into the lifecycle**

```javascript
const fastify = require('fastify')();

fastify.addHook('preHandler', async (request, reply) => {
  console.log('Hook is running');
  // You can safely use the reply object to end the request here.
  // For example:
  if (!request.headers['x-auth']) {
    return reply.code(401).send({ error: 'Unauthorized' });
  }
});
```

### 2.4 Trigger Post-Listen Initialization Using the `listening` Event

**Impact: MEDIUM (Decouples server startup from initialization logic that requires a listening server.)**

For initialization tasks that must run *after* the server has bound to a port (e.g., to receive an OAuth callback), attach a listener to the underlying Node.js server's `listening` event. This pattern, typically implemented in a plugin, cleanly separates application logic from server startup code.

**Incorrect: Placing complex initialization logic inside the `listen` callback mixes concerns and bloats the main server file**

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

**Correct: A dedicated plugin encapsulates the initialization logic and hooks into the `listening` event**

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

### 2.5 Use a Plugin to Enable Express-Style Middleware

**Impact: CRITICAL (Required to use any Express/Connect middleware.)**

Fastify does not support Express-style middleware by default. To use it, you must first register a compatibility plugin like `@fastify/middie` or `@fastify/express`. Attempting to call `fastify.use()` without registering one of these plugins will result in a `TypeError`.

**Incorrect: This will throw a `TypeError: fastify.use is not a function` because the method does not exist on a default Fastify instance**

```javascript
const fastify = require('fastify')();
const cors = require('cors');

// This will throw a TypeError.
fastify.use(cors());
```

**Correct: After registering `@fastify/middie`, the `fastify.use()` method becomes available**

```javascript
const fastify = require('fastify')();
const middie = require('@fastify/middie');
const cors = require('cors');

async function start() {
  // First, register the middleware plugin.
  await fastify.register(middie);

  // Now, fastify.use() is available to use.
  fastify.use(cors());

  // ... your routes
}
start();
```

### 2.6 Prefer Native Fastify Plugins Over Generic Middleware

**Impact: CRITICAL (Ensures better performance and full integration with Fastify's architecture.)**

While Fastify can run generic Connect/Express middleware (like `cors`) using the `@fastify/middie` plugin, it is strongly recommended to use the native Fastify ecosystem equivalents (e.g., `@fastify/cors`). Native plugins are optimized for Fastify's asynchronous architecture, offering better performance and deeper integration with the lifecycle.

**Incorrect: Using a generic middleware via `@fastify/middie` works, but it is less performant and not fully integrated**

```javascript
const fastify = require('fastify')();
const cors = require('cors'); // The generic Express/Connect middleware

async function start() {
  await fastify.register(require('@fastify/middie'));
  fastify.use(cors({ origin: 'https://example.com' }));
}
start();
```

**Correct: Directly registering the native Fastify plugin is the idiomatic and most performant method**

```javascript
const fastify = require('fastify')();
const fastifyCors = require('@fastify/cors'); // The native Fastify plugin

async function start() {
  await fastify.register(fastifyCors, {
    origin: 'https://example.com'
  });
}
start();
```

### 2.7 Do Not Monkey-Patch Core Node.js Modules

**Impact: CRITICAL (Prevents unpredictable behavior, conflicts, and breaking changes across the application.)**

Fastify's design principles forbid altering core Node.js objects. Monkey-patching can lead to unpredictable behavior and conflicts with other dependencies. Instead, use Fastify's decorator API to extend functionality in a safe, encapsulated way.

**Incorrect: Modifying the prototype of a core module is dangerous and affects the entire application globally**

```javascript
const http = require('node:http');
const fastify = require('fastify')();

// DANGEROUS: Modifying the prototype of a core module.
http.ServerResponse.prototype.sendJson = function (payload) {
  this.setHeader('Content-Type', 'application/json');
  this.end(JSON.stringify(payload));
};

fastify.get('/', (request, reply) => {
  // This relies on a global modification and is not an idiomatic Fastify pattern.
  reply.raw.sendJson({ hello: 'world' });
});
```

**Correct: Using `decorateReply` within a plugin adds the method safely and is scoped by Fastify's encapsulation model**

```javascript
const fastify = require('fastify')();
const fp = require('fastify-plugin');

async function customReplyPlugin(fastify, options) {
  fastify.decorateReply('sendJson', function (payload) {
    this.type('application/json').send(payload);
  });
}

fastify.register(fp(customReplyPlugin));

fastify.get('/', (request, reply) => {
  reply.sendJson({ hello: 'world' });
});
```

### 2.8 Use the `onClose` Hook for Graceful Database Connection Cleanup

**Impact: CRITICAL (Prevents resource leaks and ensures graceful server shutdown.)**

When creating a database connection inside a plugin, you must register an `onClose` hook to properly close that connection when the Fastify server shuts down. Failing to do so will result in open connections, leading to resource leaks and preventing a graceful process exit.

**Incorrect: The database connection is created but never destroyed, which will cause the application to hang on shutdown**

```javascript
const fp = require('fastify-plugin');
const knex = require('knex');

async function knexPlugin(fastify, options) {
  const dbConnection = knex(options);
  fastify.decorate('knex', dbConnection);

  // No cleanup logic is provided. The connection will leak.
}

module.exports = fp(knexPlugin);
```

**Correct: The `onClose` hook ensures the connection is closed gracefully during the server shutdown sequence**

```javascript
const fp = require('fastify-plugin');
const knex = require('knex');

async function knexPlugin(fastify, options) {
  const dbConnection = knex(options);
  fastify.decorate('knex', dbConnection);

  // The onClose hook ensures the connection is closed gracefully.
  fastify.addHook('onClose', (instance, done) => {
    instance.knex.destroy(done);
  });
}

module.exports = fp(knexPlugin);
```

### 2.9 Leverage Plugin Encapsulation for Modular Architecture

**Impact: CRITICAL (Essential for creating a maintainable, scalable, and testable application.)**

Structure your application by encapsulating related routes, decorators, and hooks within distinct plugins using `fastify.register()`. This creates isolated scopes, preventing decorators and hooks from unintentionally affecting parent or sibling plugins, which is fundamental for building a modular application that can be easily refactored or split into microservices.

**Incorrect: Defining all routes and logic in a single file creates a monolith that is hard to maintain and test**

```javascript
const fastify = require('fastify')();

// All logic is in the root scope.
fastify.decorate('db', { query: (sql) => `(MOCK) ${sql}` });

fastify.get('/users', async (request, reply) => {
  const users = await fastify.db.query('SELECT * FROM users');
  return { users };
});

fastify.get('/products', async (request, reply) => {
  const products = await fastify.db.query('SELECT * FROM products');
  return { products };
});

fastify.listen({ port: 3000 });
```

**Correct: Grouping related logic into self-contained plugins improves separation of concerns and modularity**

```javascript
const fastify = require('fastify')();
const fp = require('fastify-plugin');

// plugins/db-connector.js
async function dbConnector(fastify, options) {
  fastify.decorate('db', { query: (sql) => `(MOCK) ${sql}` });
}

// plugins/user-routes.js
async function userRoutes(fastify, options) {
  fastify.get('/users', async (request, reply) => {
    const users = await fastify.db.query('SELECT * FROM users');
    return { users };
  });
}

// app.js
fastify.register(fp(dbConnector)); // Use fastify-plugin to make 'db' available to other plugins
fastify.register(userRoutes);

// server.js
fastify.listen({ port: 3000 });
```

### 2.10 Pre-define Request/Reply Properties with Decorators for Performance

**Impact: HIGH (Prevents JS engine de-optimization on hot paths by maintaining a stable object shape.)**

To avoid performance penalties, you must declare properties that will be added to `Request` or `Reply` objects using `decorateRequest` or `decorateReply`. Dynamically adding properties to an object after its creation (e.g., in a hook) without pre-defining them changes the object's shape, forcing the JavaScript engine to de-optimize it.

**Incorrect: Dynamically adding `req.user` changes the `Request` object's shape at runtime, causing de-optimization**

```javascript
const fastify = require('fastify')();

// This hook mutates the request object's shape, which is bad for performance.
fastify.addHook('preHandler', (req, reply, done) => {
  req.user = 'Bob Dylan';
  done();
});

fastify.get('/', (req, reply) => {
  reply.send(`Hello, ${req.user}`);
});
```

**Correct: The `user` property is declared upfront, preserving the `Request` object's shape for engine optimization**

```javascript
const fastify = require('fastify')();

// Decorate the Request object with the 'user' property and an initial value.
fastify.decorateRequest('user', null);

fastify.addHook('preHandler', (req, reply, done) => {
  // Now we are only changing the value, not the object's shape.
  req.user = 'Bob Dylan';
  done();
});

fastify.get('/', (req, reply) => {
  reply.send(`Hello, ${req.user}!`);
});
```

### 2.11 Use Route Prefixing for Modular Routing

**Impact: HIGH (Organizes routes into logical groups without hardcoding prefixes in every URL.)**

To organize related routes, such as different versions of an API, you should encapsulate them in a plugin and apply a `prefix` using `fastify.register()`. This avoids manually adding the prefix to every route's URL, making the code cleaner and easier to maintain.

**Incorrect: Hardcoding the version prefix in every route path is repetitive and error-prone**

```javascript
const fastify = require('fastify')();

// All routes have the '/v1' prefix manually added.
fastify.get('/v1/users', (req, reply) => { /* ... */ });
fastify.get('/v1/posts', (req, reply) => { /* ... */ });

fastify.listen({ port: 3000 });
```

**Correct: The prefix is applied to all routes within the registered plugin, keeping route definitions clean**

```javascript
// routes/v1.js
async function v1Routes(fastify, options) {
  // These routes will automatically be prefixed with '/v1'.
  fastify.get('/users', (req, reply) => { /* handler for /v1/users */ });
  fastify.get('/posts', (req, reply) => { /* handler for /v1/posts */ });
}

module.exports = v1Routes;

// server.js
const fastify = require('fastify')();

// Register the plugin and apply the prefix.
fastify.register(require('./routes/v1'), { prefix: '/v1' });

fastify.listen({ port: 3000 });
```

---

## 3. Validation, Serialization & Type Safety (schema)

**Impact: HIGH**

Leveraging Fastify's schema-based validation and serialization is key to both performance and creating robust, type-safe applications.

### 3.1 Customize AJV for Advanced Validation

**Impact: HIGH (Makes APIs more robust by handling common data formats automatically.)**

To enable advanced validation features like type coercion, provide a custom AJV configuration in the Fastify server options. This allows you to tailor the validation engine to your application's specific needs, such as automatically converting string query parameters to numbers.

**Incorrect: The default configuration is strict and will fail validation if a query parameter `/?page="1"` is passed for a `number` type**

```javascript
const fastify = require('fastify')();

const schema = {
  querystring: {
    type: 'object',
    properties: { page: { type: 'number' } },
    required: ['page']
  }
};

// A request to /?page="1" will fail validation because "1" is a string.
fastify.get('/', { schema }, (req, reply) => {
  reply.send({ page: req.query.page });
});
```

**Correct: Enabling `coerceTypes: true` allows AJV to automatically convert strings to numbers, making the API more flexible**

```javascript
const fastify = require('fastify')({
  ajv: {
    customOptions: {
      coerceTypes: true // Enable type coercion
    }
  }
});

const schema = { querystring: { type: 'object', properties: { page: { type: 'number' } }, required: ['page'] } };

// A request to /?page="1" will now pass validation, and req.query.page will be the number 1.
fastify.get('/', { schema }, (req, reply) => {
  reply.send({ page: req.query.page, type: typeof req.query.page });
});
```

### 3.2 Use `fluent-json-schema` for Programmatic Schema Definition

**Impact: MEDIUM (Improves schema readability, reusability, and maintainability.)**

For defining validation and serialization schemas, use the `fluent-json-schema` library instead of writing raw JSON objects. This provides a chainable, programmatic API that makes schemas easier to read, compose, and reuse, reducing the likelihood of typos and structural errors.

**Incorrect: Defining complex schemas as large, raw JSON objects is verbose and hard to maintain**

```javascript
const bodyJsonSchema = {
  type: 'object',
  required: ['requiredKey'],
  properties: {
    someKey: { type: 'string' },
    someOtherKey: { type: 'number' },
    requiredKey: {
      type: 'array',
      maxItems: 3,
      items: { type: 'integer' }
    }
  }
};

const schema = { body: bodyJsonSchema };
fastify.post('/the/url', { schema }, handler);
```

**Correct: Using `fluent-json-schema` provides a clean, readable, and chainable interface for building the same schema**

```javascript
const S = require('fluent-json-schema');

const bodyJsonSchema = S.object()
  .prop('someKey', S.string())
  .prop('someOtherKey', S.number())
  .prop('requiredKey', S.array().maxItems(3).items(S.integer()).required());

// The `.valueOf()` method is not needed when passing to the schema option.
const schema = { body: bodyJsonSchema };

fastify.post('/the/url', { schema }, handler);
```

### 3.3 Infer Route Types from JSON Schema for Type Safety

**Impact: HIGH (Creates a single source of truth, ensuring compile-time safety matches runtime behavior.)**

In TypeScript, avoid defining manual interfaces for your routes that can diverge from your runtime validation schemas. Instead, use a type provider or a library like `json-schema-to-ts` to automatically generate TypeScript types from your JSON schemas, creating a single source of truth.

**Incorrect: A manual `interface` and a separate `schema` can diverge, leading to a mismatch between static types and runtime validation**

```typescript
import fastify, { FastifyRequest } from 'fastify';

const app = fastify();

// 1. Manual type definition
interface Body { name: string; age: number; } // Mismatch: age is a number

// 2. Runtime validation schema
const schema = {
  body: {
    type: 'object',
    properties: { name: { type: 'string' }, age: { type: 'string' } }, // Mismatch: age is a string
    required: ['name', 'age']
  }
};

app.post('/', { schema }, (req: FastifyRequest<{ Body: Body }>, reply) => {
  // Type system thinks `req.body.age` is a number, but at runtime it's a string.
  console.log(req.body.age.toFixed(2)); // Throws a runtime error.
});
```

**Correct: Using a type provider or `json-schema-to-ts` with `as const` infers types directly from the schema**

```typescript
import fastify from 'fastify';
import { FromSchema } from 'json-schema-to-ts';

const app = fastify();

// Define the schema once, using `as const`
const schema = {
  body: {
    type: 'object',
    properties: { name: { type: 'string' }, age: { type: 'number' } },
    required: ['name', 'age']
  }
} as const; // `as const` is critical for type inference

app.post<{ Body: FromSchema<typeof schema.body> }>('/', { schema }, (req, reply) => {
  // `req.body` is now correctly and automatically typed as `{ name: string; age: number; }`
  console.log(req.body.age.toFixed(2)); // This is now type-safe.
  reply.send({ name: req.body.name, age: req.body.age });
});
```

### 3.4 Re-apply Type Provider Context in Encapsulated Plugins

**Impact: CRITICAL (Maintains end-to-end type safety across encapsulated plugins.)**

When using a TypeScript Type Provider (like `@fastify/type-provider-typebox`), the type context is not automatically inherited by encapsulated plugins. To maintain type safety within a plugin, you must re-apply the type provider by calling `fastify.withTypeProvider<...>()` on the encapsulated `fastify` instance passed to the plugin.

**Incorrect: Without re-applying the type provider, `req.body` inside the plugin loses its strong type and becomes `any`**

```typescript
import Fastify, { FastifyInstance } from 'fastify';
import { TypeBoxTypeProvider } from '@fastify/type-provider-typebox';
import { Type } from '@sinclair/typebox';

const server = Fastify().withTypeProvider<TypeBoxTypeProvider>();

function incorrectPlugin(fastify: FastifyInstance, opts, done) {
  // This route loses type safety because withTypeProvider was not called.
  fastify.post('/user', { schema: { body: Type.Object({ name: Type.String() }) } }, (req) => {
    // `req.body` is `any`, so `req.body.name` has no type checking.
    console.log(req.body.name);
  });
  done();
}

server.register(incorrectPlugin);
```

**Correct: Calling `withTypeProvider()` on the `fastify` instance inside the plugin re-applies the type context, ensuring type safety**

```typescript
import Fastify, { FastifyInstance } from 'fastify';
import { TypeBoxTypeProvider } from '@fastify/type-provider-typebox';
import { Type } from '@sinclair/typebox';

const server = Fastify().withTypeProvider<TypeBoxTypeProvider>();

function correctPlugin(fastify: FastifyInstance, opts, done) {
  const typedInstance = fastify.withTypeProvider<TypeBoxTypeProvider>();

  typedInstance.post('/user', { schema: { body: Type.Object({ name: Type.String() }) } }, (req) => {
    // This is now type-safe. `req.body` is correctly typed as `{ name: string }`.
    console.log(req.body.name);
  });
  done();
}

server.register(correctPlugin);
```

### 3.5 Use Response Schemas for Faster Serialization and Security

**Impact: HIGH (Drastically increases throughput and prevents accidental disclosure of sensitive data.)**

You must define a `response` schema for your routes. This allows Fastify to use `fast-json-stringify`, a highly performant serializer that is significantly faster than `JSON.stringify`. It also acts as a whitelist, preventing sensitive data from being accidentally exposed in the API response.

**Incorrect: Returning an object without a response schema is slow and can leak sensitive data like a user's password hash**

```javascript
const fastify = require('fastify')();

fastify.get('/user/:id', async (req, reply) => {
  const user = {
    id: req.params.id,
    email: 'test@example.com',
    passwordHash: 'a-very-long-and-secret-hash' // This will be exposed.
  };
  // Uses the slower, default JSON.stringify and sends all properties.
  return user;
});
```

**Correct: The response schema ensures only whitelisted properties are serialized, and uses a much faster engine**

```javascript
const fastify = require('fastify')();

const schema = {
  response: {
    200: {
      type: 'object',
      properties: {
        id: { type: 'string' },
        email: { type: 'string' }
        // The passwordHash property is omitted and will not be sent.
      }
    }
  }
};

fastify.get('/user/:id', { schema }, async (req, reply) => {
  const user = { id: req.params.id, email: 'test@example.com', passwordHash: 'a-very-long-and-secret-hash' };
  return user; // Only id and email will be serialized.
});
```

### 3.6 Use Shared Schemas with `$ref` for DRY Code

**Impact: HIGH (Improves maintainability, reduces code duplication, and can improve startup performance.)**

To avoid duplicating common schema definitions (like a `user` object) across multiple routes, register them once using `fastify.addSchema()` and then reference them using `$ref`. This keeps your schemas DRY (Don't Repeat Yourself) and makes them easier to maintain.

**Incorrect: Copying and pasting the same schema object into multiple route definitions leads to code bloat and maintenance issues**

```javascript
const fastify = require('fastify')();

const userObject = { type: 'object', properties: { id: { type: 'string' }, name: { type: 'string' } } };

// The user object schema is duplicated.
fastify.get('/user/:id', { schema: { response: { 200: userObject } } }, (req, reply) => { /* handler */ });

fastify.post('/users', { schema: { body: userObject, response: { 201: userObject } } }, (req, reply) => { /* handler */ });
```

**Correct: Registering the schema once with `addSchema` and referencing it with `$ref` keeps code DRY and improves performance**

```javascript
const fastify = require('fastify')();

// Add the shared schema once with a unique ID.
fastify.addSchema({
  $id: 'user',
  type: 'object',
  properties: {
    id: { type: 'string' },
    name: { type: 'string' }
  }
});

// Reference the schema using its ID.
fastify.get('/user/:id', { schema: { response: { 200: { $ref: 'user#' } } } }, (req, reply) => { /* handler */ });

fastify.post('/users', { schema: { body: { $ref: 'user#' }, response: { 201: { $ref: 'user#' } } } }, (req, reply) => { /* handler */ });
```

---

## 4. Error Handling & Robustness (error)

**Impact: HIGH**

Building resilient applications requires a consistent and predictable error handling strategy. These rules ensure errors are managed gracefully.

### 4.1 Set a Custom Error Handler for Standardized Responses

**Impact: HIGH (Ensures a consistent and predictable error format for all API clients.)**

To provide a consistent error structure across your application, you must define a custom error handler with `fastify.setErrorHandler()`. This allows you to intercept all errors (including validation errors and uncaught exceptions from routes) and format them into a standardized JSON payload, rather than relying on Fastify's default plain text or generic JSON responses.

**Incorrect: Relying on the default handler results in inconsistent error formats for different types of errors**

```javascript
const fastify = require('fastify')();

// A validation error will produce a default JSON error.
fastify.get('/', {
  schema: { querystring: { type: 'object', properties: { id: { type: 'integer' } } } }
}, (req, reply) => reply.send('OK'));

// An uncaught exception will produce a different default JSON error.
fastify.get('/error', (req, reply) => {
  throw new Error('Something went wrong');
});
```

**Correct: A single custom error handler catches all errors and formats them into a consistent structure**

```javascript
const fastify = require('fastify')();

fastify.setErrorHandler((error, request, reply) => {
  // Log the error
  request.log.error(error);

  // Determine a user-friendly message and status code
  const statusCode = error.statusCode >= 400 ? error.statusCode : 500;
  const message = statusCode >= 500 ? 'Internal Server Error' : error.message;

  // Send a standardized JSON response
  reply.code(statusCode).send({
    error: { message, validation: error.validation }
  });
});

fastify.get('/error', (req, reply) => { throw new Error('Something went wrong'); });
```

### 4.2 Use Encapsulated Error Handlers for Plugin-Specific Errors

**Impact: HIGH (Allows for modular and context-aware error handling within plugins.)**

To handle errors from a specific part of your application differently, register an `setErrorHandler` inside an encapsulated plugin. This local handler will only catch errors originating from routes within that plugin, allowing you to provide context-specific responses or logging without affecting the global error handling strategy.

**Incorrect: A single global error handler must use complex logic to differentiate between error sources**

```javascript
const fastify = require('fastify')();

// Global handler must inspect the request or error to determine the source.
fastify.setErrorHandler((error, request, reply) => {
  if (request.url.startsWith('/api/v1')) {
    reply.code(500).send({ apiError: error.message });
  } else {
    reply.code(500).send('A generic error occurred.');
  }
});

fastify.register(require('./api-v1-plugin'));
fastify.get('/other', () => { throw new Error('other error'); });
```

**Correct: The plugin defines its own error handler, which only applies to routes within its scope, keeping logic separate**

```javascript
const fastify = require('fastify')();

// Global (parent) error handler for all other routes.
fastify.setErrorHandler((error, request, reply) => {
  reply.code(500).send('A generic error occurred.');
});

async function apiV1Plugin(app, opts) {
  // This handler is encapsulated and only runs for errors in this plugin.
  app.setErrorHandler((error, request, reply) => {
    app.log.error(error, 'API v1 Error');
    reply.code(500).send({ apiError: error.message });
  });

  app.get('/api/v1/data', () => { throw new Error('v1 data error'); });
}

fastify.register(apiV1Plugin);
```

### 4.3 Do Not Send a Response in an `onError` Hook

**Impact: CRITICAL (Prevents application crashes by respecting the error handling lifecycle.)**

The `onError` hook is strictly for logging or performing side effects when an error occurs. You must not attempt to send a response to the client from this hook by calling `reply.send()`. Doing so will throw an exception. The final response must be sent by the custom error handler defined with `setErrorHandler`.

**Incorrect: Calling `reply.send()` inside an `onError` hook will cause the application to crash**

```javascript
const fastify = require('fastify')();

// This will cause a crash.
fastify.addHook('onError', (request, reply, error, done) => {
  request.log.error(error, 'Caught an error');
  // DANGEROUS: Attempting to send a response from here is not allowed.
  reply.code(500).send({ error: 'Logged via onError' });
  done();
});

fastify.get('/', (req, reply) => {
  throw new Error('Something went wrong');
});
```

**Correct: Use `onError` for logging and `setErrorHandler` for sending the response, separating the concerns**

```javascript
const fastify = require('fastify')();

// 1. Use the `onError` hook for logging or other side-effects.
fastify.addHook('onError', async (request, reply, error) => {
  request.log.error(error, 'Error occurred on request');
});

// 2. Use `setErrorHandler` to format and send the final error response.
fastify.setErrorHandler((error, request, reply) => {
  reply.code(error.statusCode || 500).send({ error: 'A controlled error response' });
});

fastify.get('/', (req, reply) => {
  throw new Error('Something went wrong');
});
```

### 4.4 Always Throw `Error` Instances for Predictable Error Handling

**Impact: CRITICAL (Ensures errors correctly propagate through encapsulated error handlers.)**

You must always throw an object that is an `instanceof Error`. If you throw a primitive (like a string), the error will not propagate up through nested, encapsulated `setErrorHandler` functions. Instead, it will be caught directly by the root-level error handler, bypassing any plugin-specific error logic and leading to unpredictable behavior.

**Incorrect: Throwing a string bypasses the plugin's error handler and is caught by the parent handler, breaking encapsulation**

```javascript
const fastify = require('fastify')();

// Parent error handler
fastify.setErrorHandler((error, request, reply) => {
  reply.code(500).send({ error: 'Caught by parent handler' });
});

fastify.register(async (app, opts) => {
  // Child error handler that is supposed to re-throw
  app.setErrorHandler((error, request, reply) => {
    throw error; // This should propagate to the parent
  });

  app.get('/bad', async () => {
    // This string is NOT an `instanceof Error` and will not propagate correctly.
    throw 'a string error';
  });
});
```

**Correct: Throwing a `new Error()` ensures the error propagates correctly through the chain of handlers**

```javascript
const fastify = require('fastify')();

fastify.setErrorHandler((error, request, reply) => {
  reply.code(500).send({ error: `Caught by parent: ${error.message}` });
});

fastify.register(async (app, opts) => {
  app.setErrorHandler((error, request, reply) => {
    error.message = `Handled by child -> ${error.message}`;
    throw error; // Propagates to the parent handler as expected.
  });

  app.get('/good', async () => {
    throw new Error('a proper error');
  });
});
```

---

## 5. Security (security)

**Impact: HIGH**

Essential rules for securing your Fastify application against common web vulnerabilities and preventing sensitive data leaks.

### 5.1 Rely on Fastify's Built-in Parser to Prevent Prototype Poisoning

**Impact: CRITICAL (Protects against a common and severe security vulnerability.)**

Fastify's default JSON parser automatically protects against prototype poisoning vulnerabilities. Avoid manually parsing JSON request bodies or using methods like `Object.assign` and object spreading (`{...obj}`) before validation, as this can re-introduce the vulnerability that Fastify protects against.

**Incorrect: Manually cloning a JSON payload with `Object.assign` in a hook can activate a malicious `__proto__` property, bypassing security measures**

```javascript
const fastify = require('fastify')();

// This hook manually re-parses and clones the body, re-introducing the vulnerability.
fastify.addHook('preValidation', (request, reply, done) => {
  if (request.body) {
    // This is dangerous. Object.assign can be tricked by a `__proto__` property.
    const clonedBody = Object.assign({}, request.body);
    request.body = clonedBody; // The cloned body might now have a poisoned prototype.
  }
  done();
});

fastify.post('/', { schema: { body: { type: 'object', properties: { name: { type: 'string' } } } } }, (req, reply) => {
  // An attacker could have injected properties via the prototype.
  console.log(req.body.isAdmin); // Potentially true
  reply.send({ status: 'ok' });
});
```

**Correct: Trust Fastify's built-in, secure parser and access `request.body` directly without any manual pre-processing**

```javascript
const fastify = require('fastify')();

// No manual parsing hook is needed. Fastify handles it securely.

fastify.post('/', { schema: { body: { type: 'object', properties: { name: { type: 'string' } } } } }, (req, reply) => {
  // Fastify has already parsed the body securely.
  // A malicious `__proto__` in the raw JSON will not affect the req.body object.
  console.log(req.body.isAdmin); // undefined
  reply.send({ status: 'ok' });
});
```

### 5.2 Avoid Shared State by Initializing Request/Reply Decorators in `onRequest`

**Impact: CRITICAL (Prevents security vulnerabilities and memory leaks from shared state across requests.)**

You must not initialize a `decorateRequest` or `decorateReply` with a reference type (e.g., an object or array). Doing so creates a singleton that is shared across all requests, leading to race conditions and severe security vulnerabilities. Instead, declare the decorator with a `null` value and then assign a new, request-specific object inside an `onRequest` hook.

**Incorrect: The `user` object is shared across ALL requests. One user's data could leak to another**

```javascript
const fastify = require('fastify')();

// DANGEROUS: This object is a singleton shared by every request.
fastify.decorateRequest('user', { authenticated: false });

fastify.addHook('preHandler', (req, reply, done) => {
  if (req.headers['x-api-key'] === 'secret') {
    req.user.authenticated = true; // This mutates the shared object!
  }
  done();
});

fastify.get('/admin', (req, reply) => {
  // If another request set `authenticated` to true, this check could pass incorrectly.
  if (req.user.authenticated) return { status: 'ok' };
  return reply.code(401).send('Unauthorized');
});
```

**Correct: A new `user` object is created for each request, ensuring proper encapsulation**

```javascript
const fastify = require('fastify')();
const fp = require('fastify-plugin');

async function requestUserPlugin(fastify, opts) {
  fastify.decorateRequest('user', null);
  fastify.addHook('onRequest', (req, reply, done) => {
    // A new object is created for each request, ensuring isolation.
    req.user = { authenticated: req.headers['x-api-key'] === 'secret' };
    done();
  });
}

fastify.register(fp(requestUserPlugin));

fastify.get('/admin', (req, reply) => {
  if (req.user.authenticated) return { status: 'ok' };
  return reply.code(401).send('Unauthorized');
});
```

### 5.3 Redact Sensitive Information from Logs

**Impact: CRITICAL (Prevents leaking sensitive data like API keys or session tokens into application logs.)**

To prevent sensitive information from being written to logs, you must use the logger's `redact` option. Specify an array of JSON paths pointing to the properties on the log object that should be obscured. This is essential for protecting data like authorization headers, passwords, or personally identifiable information (PII).

**Incorrect: Logging the entire `request.headers` object directly can expose sensitive tokens and credentials**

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

**Correct: The `redact` option automatically censors the specified fields in the final log output**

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

### 5.4 Enable `trustProxy` for Accurate IP Detection Behind a Proxy

**Impact: HIGH (Ensures accurate client IP detection for security features like rate limiting.)**

When your Fastify application runs behind a reverse proxy (like Nginx or a load balancer), the `request.ip` property will report the proxy's IP address by default. To correctly identify the originating client's IP address from the `X-Forwarded-For` header, you must enable the `trustProxy` option in the Fastify server constructor.

**Incorrect: Without `trustProxy`, `request.ip` will report the proxy's IP, not the client's, making it unreliable for security or logging**

```javascript
// Assuming this server is behind a proxy at 127.0.0.1
const fastify = require('fastify')();

fastify.get('/', (request, reply) => {
  // If a client with IP 8.8.8.8 makes a request,
  // request.ip will be '127.0.0.1' (the proxy's IP), not '8.8.8.8'.
  return { ip: request.ip, ips: request.ips };
});
```

**Correct: Instantiating Fastify with `trustProxy: true` tells it to respect the `X-Forwarded-For` header**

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

---

## 6. Handler & Lifecycle Logic (handler)

**Impact: MEDIUM**

Best practices for writing clean and predictable route handlers by correctly interacting with the Fastify request lifecycle and its hooks.

### 6.1 Await or Return `reply.send()` When Sending Streams in `async` Handlers

**Impact: CRITICAL (Prevents race conditions and premature connection closure.)**

When sending a stream in an `async` route handler, you must either `return reply.send(stream)` or `await reply.send(stream)`. If you do not, the `async` function will resolve and complete before the stream has finished piping to the client, leading to unpredictable behavior and potential race conditions.

**Incorrect: The `async` handler's promise resolves immediately after `reply.send()` is called, not when the stream finishes**

```javascript
const fastify = require('fastify')();
const fs = require('node:fs');

fastify.get('/', async (request, reply) => {
  const stream = fs.createReadStream(__filename);
  reply.type('application/javascript');

  // The handler finishes here, but the stream is still sending. This is a race condition.
  reply.send(stream);
});
```

**Correct: Returning `reply.send(stream)` passes control to Fastify, which correctly waits for the stream to end**

```javascript
const fastify = require('fastify')();
const fs = require('node:fs');

fastify.get('/', async (request, reply) => {
  const stream = fs.createReadStream(__filename);
  reply.type('application/javascript');

  return reply.send(stream);
});
```

### 6.2 Detect Client Aborts by Listening to `request.raw`'s `close` Event

**Impact: HIGH (Prevents wasting server resources on requests that are no longer needed.)**

To detect when a client intentionally aborts a request, you can attach a `'close'` event listener to the underlying Node.js request object (`request.raw`). Inside the listener, check if `request.raw.aborted` is `true`. This allows you to stop long-running processes. For modern `fetch`-based APIs, prefer using `request.signal` for cooperative cancellation.

**Incorrect: The handler will complete its execution even if the client disconnects, wasting CPU time and memory**

```javascript
const fastify = require('fastify')();
const sleep = (ms) => new Promise(resolve => setTimeout(resolve, ms));

fastify.get('/', async (request, reply) => {
  console.log('Starting long process...');
  await sleep(5000);
  // This will still be logged even if the client disconnected.
  console.log('Long process finished.');
  return { status: 'done' };
});
```

**Correct: The `'close'` event listener sets a flag that the handler can check to stop processing**

```javascript
const fastify = require('fastify')({ logger: true });
const sleep = (ms) => new Promise(resolve => setTimeout(resolve, ms));

fastify.get('/', async (request, reply) => {
  let aborted = false;
  request.raw.on('close', () => {
    if (request.raw.aborted) {
      aborted = true;
      request.log.warn('Client aborted the request');
    }
  });

  for (let i = 0; i < 5; i++) {
    if (aborted) {
      // Stop processing and exit the handler logic.
      return;
    }
    await sleep(1000);
  }

  if (!aborted) return { status: 'done' };
});
```

### 6.3 Add Custom Content-Type Parser for Google Cloud Functions

**Impact: CRITICAL (Fixes broken request bodies for POST/PATCH requests on Google Cloud Functions.)**

The Google Cloud Functions (GCF) platform pre-parses the body of incoming `application/json` requests before they reach the Fastify instance. This interferes with Fastify's internal parser. To fix this, you must add a custom `contentTypeParser` for `application/json` that correctly extracts the pre-parsed body from the request object provided by GCF.

**Incorrect: Without the custom parser, `request.body` will be empty or incorrect for JSON POST/PATCH requests on GCF**

```javascript
const fastify = require('fastify')();

fastify.post('/hello', (request, reply) => {
  // On GCF, request.body will be empty here.
  const { name } = request.body;
  reply.send({ message: `Hello ${name || 'World'}!` });
});

exports.fastifyFunction = async (request, reply) => {
  await fastify.ready();
  fastify.server.emit('request', request, reply);
};
```

**Correct: The custom parser tells Fastify how to find the body that GCF has already parsed**

```javascript
const fastify = require('fastify')();

// Add the custom parser to handle GCF's pre-parsed body.
fastify.addContentTypeParser('application/json', {}, (req, body, done) => {
  // The actual body is on the `body` property of the object GCF provides.
  done(null, body.body);
});

fastify.post('/hello', (request, reply) => {
  const { name } = request.body;
  reply.send({ message: `Hello ${name}!` });
});

exports.fastifyFunction = async (request, reply) => {
  await fastify.ready();
  fastify.server.emit('request', request, reply);
};
```

### 6.4 Use Hooks for Cross-Cutting Concerns

**Impact: HIGH (Avoids code duplication and improves maintainability by centralizing logic.)**

To apply logic across multiple routes (e.g., authentication, logging, adding data to the request object), use a Fastify hook like `preHandler` or `onRequest`. This avoids repeating the same code in every route handler, adhering to the DRY (Don't Repeat Yourself) principle.

**Incorrect: Repeating the same logic in every route handler is inefficient and error-prone**

```javascript
const fastify = require('fastify')();

fastify.get('/route-one', (request, reply) => {
  // Repeated logic
  request.timestamp = Date.now();
  console.log('Request received for /route-one');
  reply.send({ timestamp: request.timestamp });
});

fastify.get('/route-two', (request, reply) => {
  // Repeated logic
  request.timestamp = Date.now();
  console.log('Request received for /route-two');
  reply.send({ timestamp: request.timestamp });
});
```

**Correct: A hook centralizes the logic, applying it automatically to all routes within its scope**

```javascript
const fastify = require('fastify')();

// This hook runs for every request handled by this Fastify instance.
fastify.addHook('preHandler', (request, reply, done) => {
  request.timestamp = Date.now();
  console.log(`Request received for ${request.url}`);
  done();
});

fastify.get('/route-one', (request, reply) => {
  // The timestamp is already attached to the request object.
  reply.send({ timestamp: request.timestamp });
});

fastify.get('/route-two', (request, reply) => {
  reply.send({ timestamp: request.timestamp });
});
```

### 6.5 Log the Request Body in the `preHandler` Hook

**Impact: MEDIUM (Ensures the request body is logged correctly after it has been parsed.)**

You must not attempt to log the request body from within a `req` logger serializer. The request is serialized when the child logger is created, which occurs before the body has been parsed. To log the body, you must use a `preHandler` hook, which runs after the parsing stage of the request lifecycle.

**Incorrect: The `req` serializer runs before the body is parsed, so `request.body` will be `null` or `undefined`**

```javascript
const fastify = require('fastify')({
  logger: {
    serializers: {
      req(request) {
        // This will not work. `request.body` is not available here.
        return {
          method: request.method,
          url: request.url,
          body: request.body
        };
      }
    }
  }
});
```

**Correct: The `preHandler` hook has access to the fully parsed `request.body` object**

```javascript
const fastify = require('fastify')({ logger: true });

// This hook runs after the body has been parsed.
fastify.addHook('preHandler', (req, reply, done) => {
  if (req.body) {
    req.log.info({ body: req.body }, 'parsed body');
  }
  done();
});

fastify.post('/', (req, reply) => {
  reply.send({ status: 'ok' });
});
```

### 6.6 Do Not Mix `async` with the `done` Callback in Plugins

**Impact: MEDIUM (Prevents unpredictable behavior and double execution of hooks, triggering `FSTWRN002`.)**

In Fastify hooks and plugins, you must signal completion using *either* an `async` function (which implicitly returns a promise) *or* the `done` callback, but never both. Using both can lead to unpredictable behavior, such as the function being called twice, and will trigger a `FSTWRN002` warning.

**Incorrect: Declaring a function as `async` and also calling the `done` callback is redundant and causes unpredictable behavior**

```javascript
const fastify = require('fastify')();

// INCORRECT: This hook uses both async and the done callback.
// Fastify will log a warning and the behavior is unpredictable.
fastify.addHook('preHandler', async (request, reply, done) => {
  console.log('This might run twice or cause issues.');
  await new Promise(resolve => setTimeout(resolve, 10));
  done();
});

fastify.get('/', (req, reply) => reply.send({ hello: 'world' }));
```

**Correct: Choose one method: either `async/await` for promise-based logic or the `done` callback for synchronous/callback-based logic**

```javascript
const fastify = require('fastify')();

// CORRECT (Async/Await): Preferred for async operations.
fastify.addHook('preHandler', async (request, reply) => {
  console.log('Async hook running.');
  await new Promise(resolve => setTimeout(resolve, 10));
  // No `done()` call needed. The promise resolution signals completion.
});

// CORRECT (Callback): Suitable for synchronous or callback-based logic.
fastify.addHook('onRequest', (request, reply, done) => {
  console.log('Callback hook running.');
  done();
});

fastify.get('/', (req, reply) => reply.send({ hello: 'world' }));
```

### 6.7 Avoid Using `reply.raw` to Preserve Lifecycle Integrity

**Impact: CRITICAL (Ensures hooks, serialization, and logging are not bypassed.)**

Accessing the underlying Node.js response object via `reply.raw` to send a response bypasses crucial parts of the Fastify lifecycle, including `onSend` and `onResponse` hooks, serialization, and error handling. Always use the Fastify `Reply` methods like `.code()`, `.header()`, and `.send()` to ensure predictable behavior.

**Incorrect: Using `reply.raw.end()` bypasses Fastify's lifecycle, so the `onSend` hook will not run**

```javascript
const fastify = require('fastify')();

fastify.addHook('onSend', (request, reply, payload, done) => {
  console.log('onSend hook running...'); // This will NOT run.
  done(null, payload);
});

fastify.get('/', (request, reply) => {
  reply.raw.statusCode = 200;
  reply.raw.setHeader('Content-Type', 'application/json');
  reply.raw.end(JSON.stringify({ hello: 'world' }));
});
```

**Correct: Using `reply.send()` ensures that the entire request lifecycle, including all registered hooks, is executed correctly**

```javascript
const fastify = require('fastify')();

fastify.addHook('onSend', (request, reply, payload, done) => {
  console.log('onSend hook running...'); // This hook will now run as expected.
  const newPayload = payload.replace('world', 'universe');
  done(null, newPayload);
});

fastify.get('/', (request, reply) => {
  reply.send({ hello: 'world' });
});
```

### 6.8 Use the `parseAs` Option to Simplify Custom Content-Type Parsers

**Impact: HIGH (Avoids manual stream handling, reducing boilerplate and potential errors.)**

When adding a custom content-type parser, use the `parseAs` option to let Fastify handle the stream aggregation. By setting `parseAs` to `'string'` or `'buffer'`, you avoid manually handling stream `'data'` and `'end'` events. Your parser function will receive the complete, buffered body, which is simpler and less error-prone.

**Incorrect: Manually handling the payload stream is verbose and requires you to implement body size limits yourself**

```javascript
const fastify = require('fastify')();

fastify.addContentTypeParser('application/x-yaml', (request, payload, done) => {
  let data = '';
  payload.on('data', chunk => {
    data += chunk;
  });
  payload.on('end', () => {
    try {
      const parsed = require('yaml').parse(data);
      done(null, parsed);
    } catch (err) {
      done(err);
    }
  });
});
```

**Correct: Using `{ parseAs: 'string' }` lets Fastify handle the stream and body limits, simplifying the parser logic**

```javascript
const fastify = require('fastify')();

fastify.addContentTypeParser('application/x-yaml', { parseAs: 'string' }, (req, body, done) => {
  try {
    const parsed = require('yaml').parse(body);
    done(null, parsed);
  } catch (err) {
    err.statusCode = 400;
    done(err, undefined);
  }
});
```

### 6.9 Use `preSerialization` to Modify Payloads Before Serialization

**Impact: MEDIUM (Provides a clean way to wrap or transform response data before it's converted to JSON.)**

To apply a consistent transformation to your response data, such as wrapping it in a `data` property, use the `preSerialization` hook. This avoids repeating the wrapping logic in every route handler and ensures a uniform response structure. This hook is only called for payloads that are objects, not for strings, buffers, or streams.

**Incorrect: Manually wrapping the payload in every route handler is repetitive and error-prone**

```javascript
const fastify = require('fastify')();

fastify.get('/user', (req, reply) => {
  const user = { id: 1, name: 'John' };
  // Manual wrapping is repeated in every route.
  reply.send({ data: user });
});

fastify.get('/products', (req, reply) => {
  const products = [{ id: 101, name: 'Laptop' }];
  // Manual wrapping is repeated in every route.
  reply.send({ data: products });
});
```

**Correct: A single `preSerialization` hook applies the wrapping logic to all applicable responses automatically**

```javascript
const fastify = require('fastify')();

// This hook wraps the payload before it gets serialized to JSON.
fastify.addHook('preSerialization', (request, reply, payload, done) => {
  const newPayload = { data: payload };
  done(null, newPayload);
});

fastify.get('/user', (req, reply) => {
  // The handler can now return the raw data directly.
  reply.send({ id: 1, name: 'John' });
});
```

### 6.10 Conditionally Reject Requests Using an `onRequest` Hook

**Impact: HIGH (Protects unready services from processing requests and provides immediate client feedback.)**

To prevent an application from processing requests before it is fully initialized (e.g., before a database connection is established), use an `onRequest` hook as a readiness gate. Within an encapsulated plugin, this hook can check a state flag. If the service is not ready, it should immediately send a `503 Service Unavailable` response and halt the request lifecycle.

**Incorrect: Checking for readiness inside every route handler is repetitive, error-prone, and does not fail as early**

```javascript
const fastify = require('fastify')();
let isReady = false;
setTimeout(() => { isReady = true; }, 5000);

fastify.get('/data', (req, reply) => {
  // This check is repeated in every sensitive route.
  if (!isReady) {
    return reply.code(503).send({ error: 'Service not ready' });
  }
  reply.send({ data: 'sensitive-data' });
});
```

**Correct: An `onRequest` hook in a dedicated plugin centralizes the readiness check for a group of routes**

```javascript
const fastify = require('fastify')({ logger: true });
let isReady = false;
setTimeout(() => { isReady = true; fastify.log.info('Service is now ready!'); }, 5000);

async function protectedRoutes(fastify, opts) {
  // This hook applies only to routes defined within this plugin.
  fastify.addHook('onRequest', (request, reply, done) => {
    if (!isReady) {
      reply.code(503).header('Retry-After', 5).send({ error: 'Service Unavailable' });
      // A reply has been sent, so we return to halt the lifecycle.
      return;
    }
    done();
  });

  fastify.get('/data', (req, reply) => reply.send({ data: 'sensitive-data' }));
}

fastify.register(protectedRoutes);
```

### 6.11 Use `reply.redirect()` for HTTP Redirections

**Impact: MEDIUM (Improves code clarity and reduces the chance of errors.)**

To perform an HTTP redirection, use the dedicated `reply.redirect()` method. It correctly sets the `Location` header and the appropriate status code (defaulting to `302`), making the intent clear and the code less error-prone than setting headers manually.

**Incorrect: Manually setting the status code and `Location` header is verbose and can lead to mistakes**

```javascript
const fastify = require('fastify')();

fastify.get('/old-path', (request, reply) => {
  reply
    .code(301)
    .header('Location', '/new-path')
    .send();
});

fastify.get('/new-path', (request, reply) => reply.send({ message: 'You have arrived!' }));
```

**Correct: The dedicated `reply.redirect()` method is concise and clearly expresses the intent**

```javascript
const fastify = require('fastify')();

fastify.get('/old-path', (request, reply) => {
  reply.redirect(301, '/new-path');
});

fastify.get('/new-path', (request, reply) => reply.send({ message: 'You have arrived!' }));
```

### 6.12 Return `reply` When Sending a Response Asynchronously in an `async` Hook

**Impact: CRITICAL (Prevents double execution of the request lifecycle and `FST_ERR_REP_ALREADY_SENT` errors.)**

When you need to send a reply from an `async` hook but the `reply.send()` call is not part of the promise chain (e.g., it's in a `setTimeout` or a callback), you must `return reply`. This signals to Fastify that the reply will be sent later, preventing the framework from continuing the lifecycle and executing the route handler.

**Incorrect: The `async` hook resolves before `reply.send` is called, so Fastify proceeds to the route handler, causing a "Reply already sent" error**

```javascript
const fastify = require('fastify')();

fastify.addHook('preHandler', async (request, reply) => {
  setTimeout(() => {
    // This is called after the handler has already run.
    reply.send({ hello: 'from prehandler' });
  }, 10);
  // The promise resolves immediately, so the lifecycle continues.
});

fastify.get('/', (req, reply) => {
  reply.send({ hello: 'from handler' }); // This runs, then the hook tries to reply again.
});
```

**Correct: Returning `reply` tells Fastify to wait for the reply to be sent, halting the lifecycle**

```javascript
const fastify = require('fastify')();

fastify.addHook('preHandler', async (request, reply) => {
  setTimeout(() => {
    reply.send({ hello: 'from prehandler' });
  }, 10);

  // This is mandatory to signal that the reply will be sent asynchronously.
  return reply;
});

fastify.get('/', (req, reply) => {
  // This handler will NOT be executed.
  reply.send({ hello: 'from handler' });
});
```

---

## 7. API Design & Routing (api)

**Impact: MEDIUM**

Rules for designing clean, versionable, and user-friendly routing interfaces for your API.

### 7.1 Normalize Route Paths with `ignoreTrailingSlash`

**Impact: MEDIUM (Prevents duplicate content issues and unexpected 404 errors from trailing slashes.)**

To ensure consistent route matching regardless of trailing slashes, set `ignoreTrailingSlash: true` in the server's `routerOptions`. This makes the router treat paths like `/users` and `/users/` as identical, preventing unexpected 404 errors.

**Incorrect: By default, `/users` and `/users/` are distinct routes, which can lead to unexpected 404 errors**

```javascript
const fastify = require('fastify')();

// This only matches the exact path '/users'.
fastify.get('/users', (req, reply) => {
  reply.send({ path: '/users' });
});

// A request to '/users/' would result in a 404 Not Found error.
```

**Correct: Enabling `ignoreTrailingSlash` instructs the router to normalize incoming URLs, so a single route handles both cases**

```javascript
const fastify = require('fastify')({
  routerOptions: {
    ignoreTrailingSlash: true
  }
});

// This route will now match both '/users' and '/users/'.
fastify.get('/users', (req, reply) => {
  reply.send({ message: 'This handler matches /users and /users/' });
});
```

### 7.2 Register Specific Content-Type Parsers After General Ones

**Impact: MEDIUM (Ensures the correct parser is invoked for overlapping or vendor-specific content types.)**

Fastify resolves content-type parsers in Last-In, First-Out (LIFO) order. When you have overlapping content types (e.g., a general `application/vnd.custom` and a specific `application/vnd.custom+xml`), you must register the most general parser *first* and the most specific parser *last* to ensure the correct one is matched.

**Incorrect: The more general parser is registered last, so it will incorrectly match requests intended for the specific parser**

```javascript
const fastify = require('fastify')();

// 1. Specific parser is registered first.
fastify.addContentTypeParser('application/vnd.custom+xml', (req, body, done) => {
  console.log('XML parser called');
  done(null, body);
});

// 2. General parser is registered last. It will be checked first.
fastify.addContentTypeParser('application/vnd.custom', (req, body, done) => {
  console.log('Generic parser called'); // This will always be called.
  done(null, body);
});

// A request with 'Content-Type: application/vnd.custom+xml' will be handled by the generic parser.
```

**Correct: The specific parser is registered last, so it is checked first and correctly matched**

```javascript
const fastify = require('fastify')();

// 1. General parser is registered first.
fastify.addContentTypeParser('application/vnd.custom', (req, body, done) => {
  console.log('Generic parser called');
  done(null, body);
});

// 2. Specific parser is registered last. It will be checked first.
fastify.addContentTypeParser('application/vnd.custom+xml', (req, body, done) => {
  console.log('XML parser called'); // This will be called for the specific content type.
  done(null, body);
});
```

### 7.3 Use Route Constraints for API Versioning

**Impact: MEDIUM (Enables clean, maintainable API versioning without polluting URLs.)**

To manage different versions of an API endpoint, use the `constraints` route option instead of embedding the version number in the URL path. This allows multiple handlers for the same URL path to coexist, with Fastify selecting the correct one based on the request's `Accept-Version` header.

**Incorrect: Manually prefixing routes with version numbers creates distinct, unrelated routes that are harder to maintain**

```javascript
const fastify = require('fastify')();

// Version is part of the URL, creating separate routes.
fastify.get('/v1/user/:id', async (request, reply) => {
  return { id: request.params.id, version: 1 };
});

fastify.get('/v2/user/:id', async (request, reply) => {
  return { id: request.params.id, version: 2, extraField: true };
});
```

**Correct: Using the `constraints` option allows Fastify to match the route based on the `Accept-Version` header**

```javascript
const fastify = require('fastify')();

// This route handles requests with 'Accept-Version: 1.x'
fastify.get('/user/:id', {
  constraints: { version: '1.0.0' }
}, async (request, reply) => {
  return { id: request.params.id, version: 1 };
});

// This route handles requests with 'Accept-Version: 2.x'
fastify.get('/user/:id', {
  constraints: { version: '2.0.0' }
}, async (request, reply) => {
  return { id: request.params.id, version: 2, extraField: true };
});
```

---

## 8. Development & Deployment (devops)

**Impact: HIGH**

Best practices for the development lifecycle, including critical patterns for testing, structured logging, and deploying to serverless or containerized environments.

### 8.1 Add a Benchmark Script for Performance Testing

**Impact: HIGH (Enables consistent performance measurement and regression testing.)**

To consistently measure your application's performance and detect regressions, add a dedicated `benchmark` script to your `package.json`. This script should use tools like `concurrently` to start your application and run a load generator like `autocannon` against it in a single, repeatable command.

**Incorrect: No standardized way to run benchmarks, leading to inconsistent results and manual effort**

```json
// package.json
{
  "name": "my-app",
  "scripts": {
    "start": "node server.js",
    "test": "node test.js"
    // No benchmark script
  }
}
```

**Correct: A `benchmark` script provides a one-command way to start the server and run a performance test**

```json
// package.json
{
  "name": "my-app",
  "scripts": {
    "start": "node server.js",
    "test": "node test.js",
    "benchmark": "concurrently -k -s first \"node server.js\" \"autocannon -c 100 -d 5 -p 10 localhost:3000\""
  },
  "devDependencies": {
    "autocannon": "^7.10.0",
    "concurrently": "^7.0.0"
  }
}
```

### 8.2 Await Server Start for Asynchronous Initialization

**Impact: CRITICAL (Ensures the server is fully initialized before attempting to accept traffic or proceed.)**

The `fastify.listen()` method is asynchronous. You must `await` its result or use the promise it returns to ensure the server has successfully bound to the port and is ready to accept connections before your script continues or exits.

**Incorrect: The script may exit or log a "ready" message before the server is actually listening for connections, leading to race conditions**

```javascript
const fastify = require('fastify')();

async function start() {
  fastify.get('/', (req, reply) => reply.send({ hello: 'world' }));

  // Not awaiting `listen` is a race condition.
  fastify.listen({ port: 3000 });

  console.log('Server is supposedly ready...'); // This logs immediately.
}
start();
```

**Correct: Using `await` pauses the function execution until the server has successfully started, preventing race conditions**

```javascript
const fastify = require('fastify')({ logger: true });

async function start() {
  fastify.get('/', (req, reply) => reply.send({ hello: 'world' }));

  await fastify.listen({ port: 3000 });
  // This code only runs after the server is confirmed to be listening.
}
start();
```

### 8.3 Always Close the Fastify Instance in Tests

**Impact: CRITICAL (Prevents hanging test processes and resource leaks from open connections.)**

At the end of each test file or suite where a Fastify instance is created, you must call `fastify.close()` to shut down the server and release any open resources, such as database connections. Failing to do so will cause the test runner to hang.

**Incorrect: The test finishes, but the Fastify instance and its connections remain open, causing the process to hang**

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

**Correct: Using the test runner's teardown hook ensures `fastify.close()` is always called, allowing a clean exit**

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

### 8.4 Listen on `0.0.0.0` and `process.env.PORT` for Containerized Environments

**Impact: CRITICAL (Required for the application to be reachable in container-based serverless platforms like Google Cloud Run.)**

When deploying a Fastify application inside a container (e.g., Docker for Google Cloud Run, AWS Fargate), you must configure the server to listen on the host `0.0.0.0` to accept connections from outside the container. The port should be read from the `process.env.PORT` environment variable, which is set by the platform.

**Incorrect: Hardcoding `localhost` and a specific port will prevent the container from receiving external traffic**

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

**Correct: The server correctly binds to the platform-provided port and accepts external connections**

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

### 8.5 Use Environment-Specific Logger Configurations

**Impact: HIGH (Improves developer experience in development and optimizes for performance in production.)**

To optimize logging, you must use different configurations for different environments. In development, use a human-readable transport like `pino-pretty` for easy debugging. In production, use the default high-performance JSON logger to enable efficient log processing and analysis by external services.

**Incorrect: Using the same simple logger for all environments is either inefficient for production or hard to read in development**

```javascript
const fastify = require('fastify')({
  // This is either too verbose for development or not structured enough for production.
  logger: true
});
```

**Correct: A map is used to select the appropriate logger configuration based on the current `NODE_ENV`**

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

### 8.6 Use `fastify.inject()` for Fast and Reliable API Testing

**Impact: HIGH (Avoids network overhead, leading to faster and more stable tests.)**

For unit and integration tests, use Fastify's built-in injection mechanism, `fastify.inject()`. This simulates HTTP requests directly without going through the network stack, resulting in significantly faster and more reliable tests compared to running a live server and using an HTTP client.

**Incorrect: Starting a live server for tests is slow, requires port management, and is more prone to intermittent failures**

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

**Correct: Using `fastify.inject()` is fast, requires no network, and is the idiomatic way to test Fastify applications**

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

### 8.7 Separate Application Logic from Server Initialization for Testability

**Impact: CRITICAL (Enables effective unit and integration testing without running a live server.)**

To make your Fastify application testable, you must separate the application's definition (routes, plugins) from the code that starts the server. This allows you to import the application logic into test files without actually starting a listening server.

**Incorrect: Combining app logic and server startup in one file makes it impossible to test without running a live server**

```javascript
// server.js
const fastify = require('fastify')({ logger: true });

fastify.get('/', async (request, reply) => {
  return { hello: 'world' };
});

// This makes the file untestable in isolation.
fastify.listen({ port: 3000 }, (err) => {
  if (err) throw err;
});
```

**Correct: The application logic is in `app.js` and can be imported, while `server.js` is only for running it**

```javascript
// app.js
const fastify = require('fastify');

function build(opts = {}) {
  const app = fastify(opts);
  app.get('/', async (request, reply) => {
    return { hello: 'world' };
  });
  return app;
}

module.exports = build;

// server.js
const server = require('./app')({ logger: true });
server.listen({ port: 3000 });
```

### 8.8 Structure App for Both Serverless and Local Execution

**Impact: CRITICAL (Enables local development and testing while allowing serverless deployment from the same codebase.)**

To allow a Fastify application to be deployed to a serverless environment (like AWS Lambda) and also run locally for development, you must separate the app's initialization logic from the server's `listen()` call. The initialization function should be exported for the serverless handler, while the `listen()` call should only be executed when the file is run directly as a script.

**Incorrect: The server always tries to listen on a port, which is not how serverless environments work and makes the file non-importable for a serverless handler**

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

**Correct: The app is only started when run directly, otherwise the init function is exported for the serverless wrapper**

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

### 8.9 Unit Test Plugin Functionality in Isolation

**Impact: CRITICAL (Ensures plugin reliability, functionality, and prevents regressions.)**

When testing a plugin, you must create tests that validate its specific functionality in isolation. Do not rely on testing it as part of a larger application. A proper plugin test builds a temporary Fastify instance, registers only the plugin, and asserts that its specific additions (like decorators or hooks) work as expected.

**Incorrect: Testing a route in the main app that happens to use the plugin does not properly test the plugin itself**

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

**Correct: A dedicated test file for the plugin builds a minimal Fastify instance to test only the plugin's functionality**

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
