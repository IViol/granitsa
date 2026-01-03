# granitsa

**granitsa** is a consumer-aware, contract-first API tooling that makes service boundaries explicit and breaking changes safe **before** they reach production.

---

## 1. Problem statement

Modern APIs lack **explicit and enforceable knowledge of who consumes which endpoints and which fields**.

This leads to:

* fear of breaking changes
* hidden dependencies between services
* reliance on tribal knowledge
* manual audits and Slack discussions
* accidental production breakages

Existing solutions (OpenAPI, GraphQL, gRPC, Zod-only validation) do **not** model consumer dependencies at the field level and do **not** enforce them at compile time.

---

## 2. Core idea

Define APIs in a **single declarative contract** that explicitly lists **which consumers are allowed to use which endpoints and fields**, and generate **consumer-specific SDKs and validators** that enforce these boundaries automatically.

---

## 3. Source of truth

* A single **YAML (YML) contract** is the **only source of truth**
* No handwritten API clients
* No handwritten validators
* No manual HTTP code in consumer services

All generated artifacts must be derived strictly from the contract.

---

## 4. Contract responsibilities

### 4.1 Endpoints

* HTTP method
* path
* request schema
* response schema

### 4.2 Schemas

* primitive types
* object structures
* required vs optional fields
* nested objects

### 4.3 Consumers

* named consumers (e.g. web, ssr, admin, mobile)
* explicitly registered per endpoint
* explicitly registered per response field

---

## 5. Example contract (simplified)

```yaml
consumers:
  - web
  - ssr
  - admin

schemas:
  Booking:
    fields:
      id:
        type: string
        consumers: [web, ssr, admin]
      price:
        type: number
        consumers: [web, admin]
      internalNote:
        type: string
        consumers: [admin]

endpoints:
  booking.get:
    method: GET
    path: /booking/{id}
    consumers: [web, ssr, admin]
    response:
      schema: Booking
```

---

## 6. Generated artifacts

### 6.1 Consumer-specific SDKs

For each consumer, granitsa generates an SDK where:

* only allowed endpoints exist
* only allowed request fields are accepted
* only allowed response fields are exposed

Example behavior:

* web SDK returns: id, price
* admin SDK returns: id, price, internalNote

Consumers never:

* write HTTP code
* parse JSON manually
* implement schema validation

---

### 6.2 Runtime validation

granitsa generates **Zod schemas** from the contract.

Rules:

* API services use `parse()` (hard validation)
* Consumer SDKs use `safeParse()` (graceful handling)

This guarantees runtime correctness on both sides.

---

### 6.3 Type safety

Generated SDKs:

* expose strict TypeScript types (future: Kotlin)
* guarantee compile-time correctness
* prevent invalid usage from compiling

---

## 7. Enforcement model

### 7.1 Compile-time enforcement

* consumers cannot call endpoints they are not registered for
* consumers cannot access fields they are not allowed to see

### 7.2 CI enforcement

* contract changes are diffed
* removing or modifying a field used by a consumer is detected as a breaking change
* CI fails with explicit consumer impact

Example error message:

```
BREAKING CHANGE DETECTED

Field "internalNote" was removed.
Used by consumer: admin
```

---

## 8. Versioning

* contracts are explicitly versioned
* breaking changes require a version bump
* no implicit backward compatibility
* no silent fallbacks

---

## 9. Non-goals

granitsa does **not**:

* generate backend implementations
* act as an API gateway
* handle retries, auth, rate limiting, or networking policies
* support conditional schemas or logic
* become a programming language or DSL
* dynamically negotiate schemas at runtime
* hide breaking changes
* replace OpenAPI, GraphQL, or gRPC

granitsa is **tooling**, not a framework.

---

## 10. Design principles

* contract-first, not code-first
* consumer-aware by default
* compile-time safety over runtime magic
* explicit over implicit
* predictable over flexible
* boring runtime, strict build-time

---

## 11. Primary killer use case

### Safe removal of API fields

With granitsa:

* engineers see exactly who consumes a field
* breaking changes are detected in CI
* consumer SDKs fail to compile before merge
* no production surprises
* no tribal knowledge

---

## 12. Intended audience

* backend engineers working with multiple consumers
* teams maintaining long-lived APIs
* projects suffering from hidden API coupling
* engineers who value explicit contracts and governance

---

## 13. Maturity scope

* MVP: TypeScript + HTTP + JSON
* future: Kotlin SDKs
* SSR- and edge-friendly
* suitable for both monorepos and polyrepos

---

## 14. One-line summary

granitsa makes service boundaries explicit and API evolution safe by enforcing consumer-aware contracts at build time.
