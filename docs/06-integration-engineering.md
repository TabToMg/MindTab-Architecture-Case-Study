# 6 · Integration Engineering

[← Verification](05-verification.md) · [Overview](../README.md)

How MindTab's cloud software reaches the printers, cash drawer and terminals inside a hotel or venue, and how far each path has been tested on real hardware. The physical tests are historical: they ran on **29–31 August 2026** and were not repeated against the current release. The visual version of this page is the [portfolio case study](https://tabtomg.vercel.app/work/mindtab/integration-engineering/).

> Development and bench evidence only, with demonstration data. No customers, no provider certification and no compatibility guarantee for other devices. Internal endpoints, ports, credentials and network details are omitted.

## 1. Engineering challenge

A hotel runs on devices as much as on screens. Receipts, kitchen tickets and the cash drawer live on devices inside the property network, behind its router. Cloud code cannot reach them, and those devices fail in ordinary ways: a cable, an address that changed, a driver, an expired credential.

The question is how to deliver work to physical devices reliably, and how to report honestly what happened. Reaching a printer is not the same as paper coming out, and a retry is not the same as exactly one receipt.

## 2. Cloud-to-local architecture

<p align="center">
  <a href="../diagrams/integration-engineering.svg"><img src="../diagrams/integration-engineering.png" width="100%" alt="Integration Engineering architecture. Cloud: MindTab apps and backend, Ticket Bridge and Document Print Bridge, all built and software-validated. A Windows Local Agent on the property network pulls jobs over outbound HTTPS and runs a job loop, a compatibility registry and device adapters. Devices: thermal printing on an iggual TP8002 and a maxPOS MAX831, physically tested; an EQT-410 cash drawer through a printer port, partly tested; Windows document printing on an HP DeskJet 2800e, partly tested. Separate dashed lanes: an eSCL scanner command-line prototype outside the service job flow, with one physical scan; payment terminal integration, designed only and not built."></a>
</p>

The Local Agent does not require inbound connections from the cloud; it initiates outbound HTTPS requests to claim jobs and report results. The reasoning is in [decision 2](03-decisions.md#decision-2--pull-based-printing-through-an-on-site-agent).

| Box | Status |
|---|---|
| MindTab apps and backend, Ticket Bridge, Document Print Bridge | Built, software-validated |
| Windows Local Agent: job loop, compatibility registry, device adapters | Built, software-validated (Windows service and installer) |
| Thermal printing | Physically tested |
| Cash drawer | Partly tested: command-line pulse only |
| Windows document printing | Partly tested: interactive session only |
| eSCL scanner tool | Diagnostic prototype, outside the service job flow; one physical scan |
| Payment terminal | Designed only; not built |

## 3. Windows Local Agent and device adapters

| Piece | What it does |
|---|---|
| **Job loop** | Claims jobs under a lease over outbound HTTPS, records each job locally before every state change, then reports the result |
| **Compatibility registry** | One profile per device model; each route (TCP, USB, serial, Windows queue) has its own state, and an untried route is marked untested instead of assumed to work |
| **Device adapters** | Keep device specifics out of the job loop: ESC/POS over TCP for receipt printers, a drawer pulse through the printer, the Windows print queue for A4 documents |

ESC/POS is the receipt-printer command language. A new printer model means a new profile, not new job logic.

## 4. Touchscreen POS and UX engineering

<p align="center">
  <img src="../assets/integrations/touch-terminal.webp" width="80%" alt="MindTab POS in a browser on a commercial touchscreen terminal. Large colour-coded product tiles in three columns, an active order for Terrace, Table 16 and a payment panel with cash, card and note buttons. An EN and ES language switch is at the top left.">
  <br><sub>MindTab running on a commercial POS terminal, 29 August 2026, with demonstration data. Third-party bezel branding is masked.</sub>
</p>

Testing MindTab on a physical touchscreen terminal informed my later work on interaction responsiveness, interface layout and operational usability.

| Design point | On screen |
|---|---|
| Touch-first selection | Large tiles in a three-column grid, with category tabs and search |
| Category colour | Each product family has a colour that carries onto the order lines |
| Order entry | Quick Sale for the counter, table service for seated guests, numeric keypads |
| Always-visible payment | Total, paid and balance stay on screen beside large buttons |
| English and Spanish | The language switch is visible in the screens shown |

**Representative workflow screens from the same testing session.** The three photographs show different tables, not one continuous order:

| 1 · Product selection | 2 · Active order | 3 · Payment recording |
|---|---|---|
| <img src="../assets/integrations/touch-quick-sale.webp" alt="The Quick Sale screen on the terminal: product tiles grouped by family in distinct colours, category tabs, a search field, an empty order and the payment panel."> | <img src="../assets/integrations/touch-active-order.webp" alt="The right-hand panel of the POS on the terminal: an active order for Main Restaurant, Table 6 with six coloured line items, total, paid and balance figures, and large payment buttons including room charge."> | <img src="../assets/integrations/touch-card-prompt.webp" alt="The POS with a browser confirmation dialog asking to record a card payment for the current outstanding balance, with Accept and Cancel buttons."> |
| Products grouped and coloured by family | A table order with a colour dot per line and large payment buttons | The prompt before MindTab records a card payment. Not card processing. |

**Not shown.** The photographs show MindTab running on physical hardware in one session. They do not show measured latency, a usability study, customer acceptance, production use, banking authorisation or a payment terminal. Terminal, tablet and waiter-phone layouts share one touch policy with primary targets of at least 44 CSS px. Commits dated 31 August hardened touch input and added a touch keypad for the operator PIN; the commit messages give no reason, so the link to the 29 August session is my own account.

## 5. Physical hardware validation

<p align="center">
  <img src="../assets/integrations/hardware-bench.webp" width="80%" alt="Two black thermal receipt printers and an open cash drawer on a tiled floor, connected by power adapters and cables. An unrelated device in the corner is masked.">
  <br><sub>The 31 August 2026 bench: two thermal printers and a cash drawer. The open drawer shows the equipment, not a command-triggered opening. Unrelated equipment is masked.</sub>
</p>

| Device | Route | Result, 31 August 2026 | Still open |
|---|---|---|---|
| iggual TP8002 | ESC/POS over TCP | Thermal printing validated, with the cutter | USB, serial and Windows paths |
| maxPOS MAX831 | ESC/POS over TCP | Printing over TCP validated | USB, serial and Windows paths |
| EQT-410 cash drawer | Pulse through the MAX831 drawer port | Opened from a command-line pulse | Opening from a POS payment; no drawer-state read |

| TP8002 output | MAX831 identification | MAX831 ports |
|---|---|---|
| <img src="../assets/integrations/tp8002-test-receipts.webp" alt="Two printed test receipts marked as a MindTab hardware test, not a commercial receipt, for the iggual TP8002 profile. One lists Café ñandú, a euro price and accented letters."> | <img src="../assets/integrations/max831-label.webp" alt="The maxPOS MAX831 rating label: thermal receipt printer, 80 mm paper, ESC/POS, RS232, USB and LAN interfaces, cash drawer output. The serial area is masked."> | <img src="../assets/integrations/max831-interfaces.webp" alt="Rear panel of the maxPOS printer showing Ethernet, USB, serial and cash-drawer ports."> |
| From the TP8002, not the MAX831. Accents, ñ and € print correctly. Test identifiers masked. | The label identifies the model (serial masked). It lists what the printer offers, not what was tested. | Present is not proven: only TCP was validated. |

## 6. Standard-protocol printing and scanning

Beyond thermal POS devices, I tested one ordinary office multifunction printer, an **HP DeskJet 2800e**, through two separate paths.

| | Windows document printing | eSCL scanning prototype |
|---|---|---|
| **Path** | A4 job through the Windows printing subsystem; the installed Windows driver does the rendering | Known scanner endpoint (no network discovery); read and negotiate the scanner's capabilities; build the request from what it advertises |
| **Physical result** | A4 output confirmed on 31 August 2026 | One physical scan: 300 dpi RGB JPEG |
| **Boundary** | Interactive session only; service-context printing is pending; the full Reception flow is not yet accepted on a physical printer | Diagnostic command-line prototype; HP Smart and WIA not used; not wired into the PMS or POS; no storage or text recognition |

<p align="center">
  <img src="../assets/integrations/a4-print-closeup.webp" width="60%" alt="A sheet of A4 paper with a monospaced MindTab hardware test page: not a commercial receipt, destination TEST_HP_A4, zero-value test items, dated 31 August 2026. A faint test-PDF watermark crosses the page. Order and test identifiers are masked.">
  <br><sub>A MindTab A4 hardware-test page, printed 31 August 2026. It shows printed output, not scanning. Test identifiers are masked.</sub>
</p>

One device was tested. This is not a claim of universal HP compatibility, driverless printing or vendor independence. No scanner photograph or scanned image is published.

## 7. Troubleshooting and diagnostic findings

**The HTTP 409.**

| Problem | Investigation | Decision | Outcome |
|---|---|---|---|
| A scan request with generic settings was rejected with HTTP 409 | I read the scanner's capabilities and supported parameters | Build the request only from values the device advertises | The request was accepted and the prototype produced a valid JPEG |

**Reachable is not the same as working.**

| Check | State |
|---|---|
| Local TCP to bar, kitchen and drawer | Reachable |
| Cloud job authentication | Credential missing |
| Paper actually printed | Not established |

A readiness check sends nothing, so green means a device answered, not that paper came out. Authentication is separate from connectivity, and retries do not guarantee physical output.

## 8. Reliability and recovery

| Decision | What it means |
|---|---|
| Adapter-based interoperability | Explicit compatibility profiles and device-specific boundaries keep each route's claims separate |
| Controlled job processing | Jobs are recorded locally before each state change and are not normally re-claimed once past "claimed". A limit on lease reclaims stops one job looping. Retries and idempotency reduce duplicates; a single physical receipt is not claimed |
| Diagnostic separation | Reachability, authentication, compatibility and physical execution are reported separately. An uncertain outcome is reported as "outcome unknown", never as "printed" |
| Evidence-driven validation | Implementation, software tests, physical tests and pending provider validation are kept apart |

Ticket Bridge access control, backoff and stronger crash recovery exist only on an unmerged development branch. They are not released or deployed, and an isolated Windows pilot is not done. The tested printing guarantees, and their limits, are in [Verification](05-verification.md#tested-designed-not-claimed).

## 9. Payment integration boundaries

| Stage | Status |
|---|---|
| POS payment recording: cash, card and room charge recorded inside MindTab | Done |
| Architecture and provider design: integration notes for Authipay and AIB/Fiserv | Design only |
| Provider requirements and validation | Pending |
| Terminal integration and certification | Pending. No adapter exists; no payment processed on a physical terminal |

## 10. Validation matrix

| Device or integration | Evidence | Class |
|---|---|---|
| Touchscreen terminal | MindTab POS used on a physical terminal, 29 August 2026 | Physically tested |
| iggual TP8002 | Thermal printing over TCP validated | Physically tested |
| maxPOS MAX831 | Printing over TCP validated | Physically tested |
| EQT-410 cash drawer | Opened by a command-line pulse | Partly tested |
| HP DeskJet 2800e, printing | Physical A4 output in an interactive session | Partly tested |
| HP DeskJet 2800e, eSCL | One physical scan through the command-line prototype | Prototype |
| Windows Local Agent service and installer | Built and software-validated | Software-validated |
| Ticket Bridge and Document Print Bridge | Built and software-validated | Software-validated |
| Authipay, AIB/Fiserv | Design notes; provider validation and physical integration pending | Designed only |

**Not claimed:** exactly-once physical printing; HP printing from the Windows service; scanning integrated into the PMS; universal hardware compatibility; certified payment processing; commercial deployments or customers; experience inside a professional engineering team.

## 11. My engineering contribution

I owned the decisions and the evidence; I did not write every line.

| I did | Claude Code and Codex did |
|---|---|
| Product and architecture decisions, technical specifications, integration requirements, operational workflow design, engineering trade-offs | A substantial part of the implementation and tests, under my specifications |
| Directed the agents, reviewed code and tests, ran the physical hardware tests, made acceptance decisions | |

This is solo, AI-assisted work on an early-stage product. See [Human-led, AI-assisted engineering](04-ai-assisted-engineering.md).

## 12. Further reading

- [Architecture](01-architecture.md) · [Integration and failure case](02-integration-room-charge.md) · [Decisions](03-decisions.md) · [Verification](05-verification.md)
- [Integration Engineering, visual case study](https://tabtomg.vercel.app/work/mindtab/integration-engineering/)
- [Architecture & Engineering Brief (PDF)](../brief/mindtab-architecture-engineering-brief.pdf)
- [Sources and checksums](../SOURCES.md)
