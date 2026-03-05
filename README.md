# AI Skill: Fastify Best Practices

This document defines a skill for AI agents, providing a knowledge base of best practices for generating and refactoring high-quality, performant, and secure applications using the [Fastify](https://www.fastify.io/) framework.

## Core Skill Areas

The skill is organized into the following areas, derived from the definitions in `rules/_sections.md`. Each area has an associated impact level to prioritize application of the rules. The ID is used as a filename prefix for individual rules.

| ID       | Skill Area                              | Impact   | Description                                                                                                                                            |
| :------- | :-------------------------------------- | :------- | :----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `perf`   | Performance & Resource Management       | CRITICAL | Optimizing for speed is a core Fastify principle. These rules focus on maximizing throughput and efficiently managing server resources to prevent bottlenecks. |
| `arch`   | Application Architecture & Plugins      | CRITICAL | Fastify's power comes from its plugin architecture. Correctly structuring your application with plugins, decorators, and hooks is essential for maintainability and scalability. |
| `schema` | Validation, Serialization & Type Safety | HIGH     | Leveraging Fastify's schema-based validation and serialization is key to both performance and creating robust, type-safe applications.                     |
| `error`  | Error Handling & Robustness             | HIGH     | Building resilient applications requires a consistent and predictable error handling strategy. These rules ensure errors are managed gracefully.             |
| `security` | Security                                | HIGH     | Essential rules for securing your Fastify application against common web vulnerabilities and preventing sensitive data leaks.                              |
| `devops` | Development & Deployment                | HIGH     | Rules for the development lifecycle, including patterns for testing, structured logging, and deploying to serverless or containerized environments. |
| `handler`| Handler & Lifecycle Logic               | MEDIUM   | Best practices for writing clean and predictable route handlers by correctly interacting with the Fastify request lifecycle and its hooks.                 |
| `api`    | API Design & Routing                    | MEDIUM   | Rules for designing clean, versionable, and user-friendly routing interfaces for your API.                                                               |

---

## Skill Application Protocol

This protocol instructs an AI agent on how to apply the rules from the knowledge base when performing tasks related to Fastify code.

### For Code Generation

When generating new Fastify code, apply rules from the relevant skill areas:

*   **Plugin Creation:** Prioritize rules from **Application Architecture & Plugins (`arch`)**.
*   **Route Definition:** Apply rules from **Validation, Serialization & Type Safety (`schema`)** and **API Design & Routing (`api`)**.
*   **Data Handling:** Consult **Security (`security`)** and **Handler & Lifecycle Logic (`handler`)** rules to ensure data is processed safely and correctly.

### For Code Analysis & Refactoring

When asked to review, analyze, or refactor existing Fastify code, use this skill as the primary evaluation metric:

1.  **Identify Deviations:** Scan the code and identify patterns that conflict with the rules defined in this knowledge base.
2.  **Prioritize by Impact:** Focus feedback and refactoring suggestions on deviations from rules with `CRITICAL` or `HIGH` impact.
3.  **Generate Improvements:** Provide specific code modifications to align the existing code with the best practices.

### Rule Knowledge Base

The rules are stored as individual markdown files. The file format `[ID]-[##]-[rule-name].md` links each rule to its corresponding skill area. The content of each file contains the rationale, examples, and anti-patterns for a specific best practice.
