# 1 · Architecture

[← Overview](../README.md) · Next: [Integration and failure case →](02-integration-room-charge.md)

[![Simplified C4 container view of MindTab: four Angular apps (PMS, POS, Guests, Platform) call one Spring Boot modular-monolith backend over HTTPS with JWT. The backend owns one PostgreSQL 18 database with Flyway migrations and calls Stripe Billing, Resend and Cloudflare R2. A .NET 8 Local Agent on the property network pulls print jobs and drives the printers. Card terminals, channel managers, AI features and offline operation are marked as not implemented.](../diagrams/c4-container.png)](../diagrams/c4-container.svg)

*C4 context and container view, simplified reference deployment. Blue: MindTab containers · Navy: backend · Grey: external systems · Dashed: not implemented. An additional static copy of the PMS app served by the backend is omitted.*

## Products and ownership

| Product | Users | Owns |
|---|---|---|
| **PMS** | Front desk and managers | Stays, folios and night audit |
| **POS** | Outlet and kitchen staff | Outlet orders, payments and the kitchen display |
| **Guests** | In-house guests | In-stay requests: menu orders, service requests, chat with staff |
| **Platform** | Owners and platform admins | The business, its properties, team access and subscriptions |

Property configuration is one shared core capability, not a copy per product.

## One backend, one database

- **One deployable.** A Java 21 and Spring Boot backend, organised as modules: identity and access, the business and property core, the PMS, POS and Guests domains, and integration handlers.
- **One database.** PostgreSQL with Flyway migrations. Because the modules share one database, an operation that crosses products, such as a room charge, commits or rolls back as one ACID transaction ([section 2](02-integration-room-charge.md)).
- **Boundaries are tested.** Architecture tests fail the CI run when a module reaches into another module's internals ([section 5](05-verification.md)).

## Tenancy: Business → Property

A **Business** owns one or more **Properties**. On the newer routes, a request scoped to a Property is checked for membership, product entitlement and permission before any Property-scoped query runs. A Property's data is not visible from another Property: in the tested flows the answer is "not found".

**Known limit:** older routes still use hotel-scoped checks while they are migrated in stages.

## External systems

| System | Used for | Direction |
|---|---|---|
| Stripe Billing | SaaS subscriptions | HTTPS API out; signature-checked, idempotent webhooks in |
| Resend | Transactional email | HTTPS API out |
| Cloudflare R2 | Document storage | S3 API out |
| Property printers | Receipts and documents | Driven by the on-site agent, never by the cloud |

## Stack

Java 21 · Spring Boot · JPA/Hibernate · PostgreSQL · Flyway · Angular · TypeScript · .NET 8 · GitHub Actions · Docker · Railway · Vercel · Stripe · Cloudflare R2

## Not implemented

Card payment terminals, channel managers and OTAs, AI features in the product, and offline operation.
