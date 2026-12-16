# 3 · Decisions

[← Integration and failure case](02-integration-room-charge.md) · Next: [Human-led, AI-assisted engineering →](04-ai-assisted-engineering.md)

Two decisions, written in the shape of an architecture decision record. I made both; AI agents drafted options and records for my review.

## Decision 1 · A modular monolith with one database

**Context.** Four products serve one small property. Several operations cross products in a single user action, such as the room charge in [section 2](02-integration-room-charge.md). The team is one engineer working with AI agents, and running costs must stay low while MindTab is early-stage.

**Decision.** One Spring Boot deployable and one PostgreSQL database, divided into modules with explicit boundaries. Architecture tests fail the CI run when a module reaches into another module's internals.

| Option | For | Against |
|---|---|---|
| **Modular monolith, one database** (chosen) | A cross-product action is one local ACID transaction; one thing to deploy, monitor and pay for; refactoring across modules is cheap | Modules can couple silently unless the boundaries are enforced; everything scales and deploys together |
| A service per product, one database each | Independent deployment and scaling | A room charge becomes a distributed workflow: an outbox, a saga or compensation, and a reconciliation for partial failures; more infrastructure and more cost for one engineer |
| Separate services sharing one database | Looks simpler than full services | Combines the costs of both: network calls between services, and no clear owner of the shared tables |

**Consequences.** Boundary rules are code, not convention, so the 78 architecture test methods (a static count) carry real weight. Splitting a module out later stays possible because its boundary is already explicit, but it is not planned.

## Decision 2 · Pull-based printing through an on-site agent

**Context.** Receipts and kitchen documents print on printers inside the property's network, behind its router. The cloud backend cannot reach them directly, and small properties rarely have IT staff to open ports or run a VPN.

**Decision.** A .NET 8 Windows service on the property network claims print jobs from the API under a lease, prints them through ESC/POS over TCP or the Windows spooler, and reports the result. The cloud never connects into the site.

| Option | For | Against |
|---|---|---|
| **On-site agent that pulls jobs** (chosen) | Only outbound HTTPS from the site; no inbound ports; a job whose lease expires can be claimed again after a crash | One more component to install and update at each property |
| The cloud pushes to the printers | No on-site software | Needs inbound access to the property network (port forwarding or a VPN): a security and support burden |
| Printing from the browser | Nothing to install | Depends on which device has the page open; no reliable unattended kitchen printing |

**Consequences and limits.** The tests cover lease exclusion, lease expiry, recovery of the result report, scope isolation, durable local state and report retries. "Delivered" means the printer or spooler accepted the job. After a crash the physical outcome can be uncertain, so a duplicate paper copy is not ruled out; a reprint is a new job.

## Other decisions in brief

- **Business → Property tenancy.** A Business owns Properties; Property-scoped routes check membership, product entitlement and permission. Older hotel-scoped routes are migrated in stages ([section 1](01-architecture.md#tenancy-business--property)).
- **Stripe Billing through a webhook inbox.** Subscription webhooks arrive through a signature-checked, idempotent inbox, so a redelivered event is not applied twice. Commercial activation is not claimed.
