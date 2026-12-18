# Sources

[← Overview](README.md)

This repository is a public view of two approved sources:

1. **MindTab Architecture & Engineering Brief, V5.0 rev. 2.** Its three diagrams and the PDF are byte-for-byte copies of that source; they are never edited here. Documents 1–5 restate the brief's content in more detail and add synthetic examples.
2. **Integration Engineering evidence, Career V5.1.** The sanitised hardware evidence published in the [Integration Engineering case study](https://tabtomg.vercel.app/work/mindtab/integration-engineering/). Document 6 and its diagram are written from it.

| Here | Canonical source |
|---|---|
| `diagrams/c4-container.svg`, `room-charge-flow.svg`, `ai-engineering-lifecycle.svg` | The brief's diagram sources (source 1) |
| `diagrams/integration-engineering.svg` | Drawn for this repository from the Integration Engineering case study (source 2); it shows no endpoints, ports or credentials |
| `diagrams/*.png` | Rendered from the SVGs on a white background, so they stay readable in GitHub's dark theme; regenerated, never edited |
| `assets/integrations/*.webp` | Byte-for-byte copies of the nine 1200 px photographs published in the portfolio (source 2). Third-party commercial branding, serial numbers, test identifiers and unrelated equipment were masked with opaque blocks before publication, and the files carry no metadata. Relevant manufacturer branding (iggual, maxPOS, HP) and MindTab branding are kept |
| `brief/mindtab-architecture-engineering-brief.pdf` | The published brief, also served at [tabtomg.vercel.app/docs/mindtab-architecture-engineering-brief.pdf](https://tabtomg.vercel.app/docs/mindtab-architecture-engineering-brief.pdf) |
| `docs/01`–`05` | Written from the brief and the [portfolio case study](https://tabtomg.vercel.app/work/mindtab/) |
| `docs/06-integration-engineering.md` | Written from the Integration Engineering case study; the physical tests are historical (29–31 August 2026) |

When a source changes, the copies are refreshed from it and the checksums below are rewritten; a copy that differs from its source is an error.

<!-- checksums:start -->
| File | SHA-256 |
|---|---|
| `diagrams/c4-container.svg` | `253bd9a9dc0aefc238aac5c11d402ab327b7c19889d20a7c8c038adf56ed4d80` |
| `diagrams/room-charge-flow.svg` | `8964a6063cd93fe075860a53f28e0400274005a87f4dc1806b7200f6464afb2b` |
| `diagrams/ai-engineering-lifecycle.svg` | `97dc2f470e8233bc18abd005482fa7199b438040bb5049fbb97d6cbb1e9c5c62` |
| `brief/mindtab-architecture-engineering-brief.pdf` | `fa8600df40d3ca91ef62387a9caefc2f20d9423ee4a14cb7117d93b074680a43` |
| `diagrams/integration-engineering.svg` | `4318701427af97a1fadcbc0b985bcd96b683e7aab987786d1946898d57e3d002` |
| `diagrams/integration-engineering.png` | `d781418d0039bce9ebc3c57c2ca1380661ef66722c42cce58f7aeb542c1e6d74` |
| `assets/integrations/touch-terminal.webp` | `31c0f97bfff5d0e28e4a0a11a3ad03350208c7c7a59c4d3f736e40d6e21a0940` |
| `assets/integrations/touch-quick-sale.webp` | `7bd60fb8387b939084b7805b74e160dd3f59ece252cb739bd3f845bfffcbe8bc` |
| `assets/integrations/touch-active-order.webp` | `eee73b4fa691fca6c2f36f5a71bbbfdfcddca46145c1872da6d7ed3afabc0c13` |
| `assets/integrations/touch-card-prompt.webp` | `82b53ef0603c5155d4763fbc3b57d6f1106f66bd08ff9680455b9403b54bea05` |
| `assets/integrations/hardware-bench.webp` | `f33e7abf604a4b9011098e90054aaf6a2ffb142628b3122f7c25c3b201ae84b8` |
| `assets/integrations/tp8002-test-receipts.webp` | `26580326c5e223dcd2a343425d0eb485bb4d063aa0aa5a47c6c3cb5157c8664c` |
| `assets/integrations/max831-label.webp` | `6a37bc5b792fab0a6b811f5973a0242d2bf034b0e1418d47d58bf59074e8c63e` |
| `assets/integrations/max831-interfaces.webp` | `de6741a963a3ec1fe90de32c2b8df8808774c597eb11a526961b2f9c872a85d3` |
| `assets/integrations/a4-print-closeup.webp` | `794bcc6abb23728a1a35071eca716c67b14781b7a70f823bf0e15045d6bbbd4e` |
<!-- checksums:end -->

## Deliberately omitted

Source code, internal endpoints, database schemas, security configuration, infrastructure identifiers, private audit evidence, test logs, and any material from third-party assessments.
