# Sections

This file defines all sections, their ordering, impact levels, and descriptions for Fastify best practices.
The section ID (in parentheses) is the filename prefix used to group rules.

---

## 1. Performance & Resource Management (perf)

**Impact:** CRITICAL
**Description:** Optimizing for speed is a core Fastify principle. These rules focus on maximizing throughput and efficiently managing server resources to prevent bottlenecks.

## 2. Application Architecture & Plugins (arch)

**Impact:** CRITICAL
**Description:** Fastify's power comes from its plugin architecture. Correctly structuring your application with plugins, decorators, and hooks is essential for maintainability and scalability.

## 3. Validation, Serialization & Type Safety (schema)

**Impact:** HIGH
**Description:** Leveraging Fastify's schema-based validation and serialization is key to both performance and creating robust, type-safe applications.

## 4. Error Handling & Robustness (error)

**Impact:** HIGH
**Description:** Building resilient applications requires a consistent and predictable error handling strategy. These rules ensure errors are managed gracefully.

## 5. Security (security)

**Impact:** HIGH
**Description:** Essential rules for securing your Fastify application against common web vulnerabilities and preventing sensitive data leaks.

## 6. Handler & Lifecycle Logic (handler)

**Impact:** MEDIUM
**Description:** Best practices for writing clean and predictable route handlers by correctly interacting with the Fastify request lifecycle and its hooks.

## 7. API Design & Routing (api)

**Impact:** MEDIUM
**Description:** Rules for designing clean, versionable, and user-friendly routing interfaces for your API.

## 8. Development & Deployment (devops)

**Impact:** HIGH
**Description:** Best practices for the development lifecycle, including critical patterns for testing, structured logging, and deploying to serverless or containerized environments.
