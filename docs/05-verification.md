# 5 · Verification

[← Human-led, AI-assisted engineering](04-ai-assisted-engineering.md) · [Overview](../README.md) · [Integration Engineering →](06-integration-engineering.md)

This page separates what is **tested**, what is **designed and documented**, and what is **not in place**. Figures come from the private repositories at a fixed commit and cannot be reproduced from this repository.

## Kinds of control

| Kind of control | On MindTab |
|---|---|
| **Technically enforced** | Architecture tests fail the CI run on a module-boundary breach |
| **Automated workflow** | The backend CI workflow defines seven test profiles, a restore rehearsal on a test database, a container smoke test and an exact-commit deploy job. Which jobs run depends on the change. |
| **Recorded human approval** | Merge and deployment are authorised separately, against an exact commit, and recorded |
| **Documented procedure** | One agent directive in every repository; risk levels; scoped authorisations with stop conditions; a handoff registry for parallel work |
| **Observed practice** | A different AI model reviews selected changes and phases in a fresh session |
| **Not in place** | GitHub branch protection and required status checks. Approval is a recorded procedure, not enforced by GitHub. |

## Tested, designed, not claimed

| Area | Tested | Designed and documented | Not claimed or not in place |
|---|---|---|---|
| **Room charge** ([section 2](02-integration-room-charge.md)) | Concurrent accepts create one POS order; a replayed acceptance returns the same linked order; a requested room charge is charged once and a retried acceptance never charges again; a failure mid-acceptance leaves no partial state | The checks that run before the POS order is created | Exactly-once processing across systems or devices |
| **POS payments** | One payment can create several tax lines; voiding a room charge creates one refund, also when the void is replayed; another Property's booking returns "not found" | | |
| **Tenancy** | Architecture tests on module boundaries; "not found" for another Property's data in the tested flows | Business → Property checks on the newer routes | Complete migration: older routes still use hotel-scoped checks |
| **Printing** ([decision 2](03-decisions.md#decision-2--pull-based-printing-through-an-on-site-agent)) | Lease exclusion and expiry, recovery of the result report, scope isolation, durable local state, report retries | | That a crash can never produce a duplicate paper copy |
| **Physical devices** ([section 6](06-integration-engineering.md#10-validation-matrix)) | Bench tests on 29–31 August 2026: touchscreen POS, thermal printing on two models, a drawer pulse from the command line, interactive A4 printing, one eSCL prototype scan | Document Print Bridge, built and software-validated | Service-context HP printing; POS-triggered drawer opening; PMS scanning; a payment terminal |
| **Billing** | | Signature-checked, idempotent Stripe Billing webhook inbox | Commercial activation |
| **Delivery** | CI test profiles, restore rehearsal on a test database, container smoke test | Exact-commit deploy job; separate merge and deployment approvals | Branch protection; required status checks |

## Figures

| Figure | Meaning |
|---|---|
| 4 | Products on one backend |
| 7 | Backend CI test profiles defined in the workflow |
| 78 | Architecture test methods (static count) |

## Limits of this evidence

- This repository is documentation. It contains no source code, test output or CI logs.
- "Independent review" means a different AI model in its own session, not a human audit or a certification.
- MindTab runs in demo environments; nothing here describes production load or customers.
