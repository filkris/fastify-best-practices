---
name: fastify-best-practices
description: A comprehensive guide to building high-performance, scalable, and secure applications with Fastify. This skill should be used when writing, reviewing, or refactoring Fastify code to ensure optimal performance and architectural patterns.
license: MIT
metadata:
  author: Filkris
  version: "1.0.0"
---

# Fastify Best Practices

A comprehensive guide to building high-performance, scalable, and secure applications with Fastify, designed for AI agents and LLMs. Contains 50+ rules across 8 categories, prioritized by impact to guide automated refactoring and code generation.

## When to Apply

Reference these guidelines when:
- Writing new Fastify plugins or routes
- Implementing data validation and serialization
- Reviewing code for performance or security issues
- Refactoring existing Fastify applications
- Setting up testing, logging, or deployment configurations

## Rule Categories by Priority

| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 1 | Performance & Resource Management | CRITICAL | `perf-` |
| 2 | Application Architecture & Plugins | CRITICAL | `arch-` |
| 3 | Validation, Serialization & Type Safety | HIGH | `schema-` |
| 4 | Error Handling & Robustness | HIGH | `error-` |
| 5 | Security | HIGH | `security-` |
| 6 | Development & Deployment | HIGH | `devops-` |
| 7 | Handler & Lifecycle Logic | MEDIUM | `handler-` |
| 8 | API Design & Routing | MEDIUM | `api-` |

## Quick Reference

### 1. Performance & Resource Management (CRITICAL)

- `perf-built-in-logger` - Prefer the Built-in Logger for High-Performance Logging
- `perf-enable-http2-with-https` - Enable HTTP/2 with an HTTPS Configuration for Browser Support
- `perf-handler-timeout` - Set `handlerTimeout` for Application-Level Request Timeouts
- `perf-request-signal` - Use `request.signal` for Cooperative Cancellation of Async Operations

### 2. Application Architecture & Plugins (CRITICAL)

- `arch-async-plugins` - Define Plugins Using `async` Functions
- `arch-fastify-plugin` - Use `fastify-plugin` to Expose Functionality to Parent Scopes
- `arch-prefer-hooks-over-middleware` - Prefer Hooks Over Middleware to Access the Fastify Reply API
- `arch-init-on-listening` - Trigger Post-Listen Initialization Using the `listening` Event
- `arch-middleware-compat` - Use a Plugin to Enable Express-Style Middleware
- `arch-native-plugins` - Prefer Native Fastify Plugins Over Generic Middleware
- `arch-no-monkeypatch` - Do Not Monkey-Patch Core Node.js Modules
- `arch-use-onclose-hook-for-db-cleanup` - Use the `onClose` Hook for Graceful Database Connection Cleanup
- `arch-plugin-encapsulation` - Leverage Plugin Encapsulation for Modular Architecture
- `arch-pre-define-decorators` - Pre-define Request/Reply Properties with Decorators for Performance
- `arch-route-prefixing` - Use Route Prefixing for Modular Routing
- `arch-declare-plugin-metadata` - Declare Plugin Version and Dependencies with fastify-plugin

### 3. Validation, Serialization & Type Safety (HIGH)

- `schema-customize-ajv` - Customize AJV for Advanced Validation
- `schema-fluent-schema` - Use `fluent-json-schema` for Programmatic Schema Definition
- `schema-infer-types` - Infer Route Types from JSON Schema for Type Safety
- `schema-re-apply-type-provider-in-plugins` - Re-apply Type Provider Context in Encapsulated Plugins
- `schema-response-serialization` - Use Response Schemas for Faster Serialization and Security
- `schema-shared-ref` - Use Shared Schemas with `$ref` for DRY Code

### 4. Error Handling & Robustness (HIGH)

- `error-custom-handler` - Set a Custom Error Handler for Standardized Responses
- `error-encapsulated-handlers` - Use Encapsulated Error Handlers for Plugin-Specific Errors
- `error-do-not-send-response-in-onerror-hook` - Do Not Send a Response in an `onError` Hook
- `error-throw-instances` - Always Throw `Error` Instances for Predictable Error Handling

### 5. Security (HIGH)

- `security-no-prototype-poisoning` - Rely on Fastify's Built-in Parser to Prevent Prototype Poisoning
- `security-no-shared-decorator-state` - Avoid Shared State by Initializing Request/Reply Decorators in `onRequest`
- `security-redact-logs` - Redact Sensitive Information from Logs
- `security-trust-proxy` - Enable `trustProxy` for Accurate IP Detection Behind a Proxy

### 6. Handler & Lifecycle Logic (MEDIUM)

- `handler-return-or-await-stream-send-in-async-handlers` - Await or Return `reply.send()` When Sending Streams in `async` Handlers
- `handler-check-raw-aborted-on-close` - Detect Client Aborts by Listening to `request.raw`'s `close` Event
- `handler-gcp-parser` - Add Custom Content-Type Parser for Google Cloud Functions
- `handler-hooks-for-concerns` - Use Hooks for Cross-Cutting Concerns
- `handler-log-body-in-prehandler` - Log the Request Body in the `preHandler` Hook
- `handler-no-mix-async-done` - Do Not Mix `async` with the `done` Callback in Plugins
- `handler-no-reply-raw` - Avoid Using `reply.raw` to Preserve Lifecycle Integrity
- `handler-parser-parseas` - Use the `parseAs` Option to Simplify Custom Content-Type Parsers
- `handler-preserialization-wrap` - Use `preSerialization` to Modify Payloads Before Serialization
- `handler-reject-with-hook` - Conditionally Reject Requests Using an `onRequest` Hook
- `handler-reply-redirect` - Use `reply.redirect()` for HTTP Redirections
- `handler-return-reply-in-hook` - Return `reply` When Sending a Response Asynchronously in an `async` Hook

### 7. API Design & Routing (MEDIUM)

- `api-normalize-paths` - Normalize Route Paths with `ignoreTrailingSlash`
- `api-register-specific-parsers-after-general-ones` - Register Specific Content-Type Parsers After General Ones
- `api-version-constraint` - Use Route Constraints for API Versioning

### 8. Development & Deployment (HIGH)

- `devops-add-benchmark-script` - Add a Benchmark Script for Performance Testing
- `devops-await-start` - Await Server Start for Asynchronous Initialization
- `devops-close-in-tests` - Always Close the Fastify Instance in Tests
- `devops-container-listen` - Listen on `0.0.0.0` and `process.env.PORT` for Containerized Environments
- `devops-env-loggers` - Use Environment-Specific Logger Configurations
- `devops-inject-for-testing` - Use `fastify.inject()` for Fast and Reliable API Testing
- `devops-separate-app-server` - Separate Application Logic from Server Initialization for Testability
- `devops-serverless-structure` - Structure App for Both Serverless and Local Execution
- `devops-unit-test-plugin-functionality` - Unit Test Plugin Functionality in Isolation

## How to Use

Read individual rule files for detailed explanations and code examples:

```
rules/async-parallel.md
rules/bundle-barrel-imports.md
```

Each rule file contains:
- Brief explanation of why it matters
- Incorrect code example with explanation
- Correct code example with explanation
- Additional context and references

## Full Compiled Document

For the complete guide with all rules expanded: `AGENTS.md`
