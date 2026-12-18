# MindTab — Architecture Case Study

Public, sanitised documentation of **MindTab**, an early-stage hospitality SaaS for small hotels and venues, running in demo environments. It shows how the system is structured, how one cross-product integration behaves when things fail, which decisions shaped it and how the work is specified, built and checked.

**Author:** Marco Gudiño Rodriguez, founder and software engineer. I lead architecture, technical specifications, integration design and release decisions, using AI coding agents for substantial implementation work under my review and acceptance.

> This repository contains documentation only. MindTab's source code, infrastructure and internal evidence are private. The code and data examples are synthetic, and the screens shown use demonstration data, not customer data. The Integration Engineering photographs are different: they are genuine photographs from the historical hardware tests of 29–31 August 2026, sanitised before publication. The diagrams omit internal endpoints, schemas and security details.

<p align="center">
  <a href="diagrams/c4-container.svg"><img src="diagrams/c4-container.png" width="100%" alt="Simplified C4 container view of MindTab: four Angular apps (PMS, POS, Guests, Platform) call one Spring Boot modular-monolith backend, which owns one PostgreSQL database and calls Stripe Billing, Resend and Cloudflare R2. A .NET 8 agent on the property network pulls print jobs. Card terminals, channel managers, AI features and offline operation are marked as not implemented."></a>
</p>

## Read in five minutes

| # | Document | What it answers |
|---|---|---|
| 1 | [Architecture](docs/01-architecture.md) | What the four products are, who owns what, and how they share one backend and one database |
| 2 | [Integration and failure case](docs/02-integration-room-charge.md) | What happens when a guest's room-service order is charged to the room, and when that goes wrong |
| 3 | [Decisions](docs/03-decisions.md) | Why a modular monolith, and why printing is pull-based; the alternatives and the trade-offs |
| 4 | [Human-led, AI-assisted engineering](docs/04-ai-assisted-engineering.md) | What I decide, review and accept, and what AI agents do |
| 5 | [Verification](docs/05-verification.md) | What is tested, what is only designed or documented, and what is not in place |
| 6 | [Integration Engineering](docs/06-integration-engineering.md) | Cloud-to-local architecture and physical hardware validation |

The original architecture material (documents 1–5) in two pages: **[Architecture & Engineering Brief (PDF)](brief/mindtab-architecture-engineering-brief.pdf)**. The brief does not cover the full Integration Engineering chapter (document 6).

## In one paragraph

PMS (stays, folios, night audit), POS (outlet orders, payments, kitchen display), Guests (in-stay requests) and Platform (the business, its properties, team access and subscriptions) share one **Property** context. They run on one Java 21 and Spring Boot backend, built as a modular monolith with one PostgreSQL database. That keeps a cross-product operation such as a room charge inside one database transaction. Architecture tests guard the module boundaries. Printing runs through a .NET 8 agent on the property network that pulls jobs from the API, so the cloud never connects into the site.

## Integration Engineering — From cloud software to physical devices

A Windows Local Agent on the property network pulls jobs from the cloud and drives receipt printers, a cash drawer and an office printer through device adapters. On 29–31 August 2026 I tested it on real hardware; each path is labelled with how far it was validated.

<table>
  <tr>
    <td width="33%"><img src="assets/integrations/touch-terminal.webp" alt="MindTab POS in a browser on a commercial touchscreen terminal, with large colour-coded product tiles, an active order and a payment panel."></td>
    <td width="33%"><img src="assets/integrations/hardware-bench.webp" alt="Two black thermal receipt printers and an open cash drawer on a tiled floor, connected by power adapters and cables. An unrelated device is masked."></td>
    <td width="33%"><img src="assets/integrations/a4-print-closeup.webp" alt="An A4 MindTab hardware test page printed on 31 August 2026, marked as not a commercial receipt, with identifiers masked."></td>
  </tr>
  <tr>
    <td><sub>MindTab POS on a touchscreen terminal, 29 August 2026, demonstration data</sub></td>
    <td><sub>Thermal printers and cash drawer on the bench, 31 August 2026</sub></td>
    <td><sub>A4 hardware-test page from an HP DeskJet 2800e, 31 August 2026</sub></td>
  </tr>
</table>

Read the [technical write-up](docs/06-integration-engineering.md) or the [visual case study](https://tabtomg.vercel.app/work/mindtab/integration-engineering/). Development and bench evidence only: no customers, no certified payment terminal.

## Scope and honesty notes

- **Demo environments.** No adoption, customer or revenue figures are claimed.
- **No AI features in the product.** "AI-assisted" describes how MindTab is engineered, not what it does.
- **"Independent review"** means a different AI model in a fresh session, not a human certification.
- **Figures** (for example 78 architecture test methods, a static count) come from the private repositories at a fixed commit and are not reproducible from here.
- **Known limits** are listed next to each topic, not hidden.

## Links

[Portfolio case study](https://tabtomg.vercel.app/work/mindtab/) · [Integration Engineering](https://tabtomg.vercel.app/work/mindtab/integration-engineering/) · [Product site](https://www.mindtab.ie/) · [Portfolio](https://tabtomg.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/tabtomg)

[Sources and checksums](SOURCES.md) · © Marco Gudiño Rodriguez. All rights reserved. Shared for professional review; no licence to reuse is granted.
