---
title: Add a Benchmark Script for Performance Testing
impact: HIGH
impactDescription: Enables consistent performance measurement and regression testing.
tags: devops, performance, benchmarking
---

## Add a Benchmark Script for Performance Testing

**Impact: HIGH (Enables consistent performance measurement and regression testing.)**

To consistently measure your application's performance and detect regressions, add a dedicated `benchmark` script to your `package.json`. This script should use tools like `concurrently` to start your application and run a load generator like `autocannon` against it in a single, repeatable command.

**Incorrect (No standardized way to run benchmarks, leading to inconsistent results and manual effort):**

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

**Correct (A `benchmark` script provides a one-command way to start the server and run a performance test):**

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

Reference: Fastify Docs - Benchmarking