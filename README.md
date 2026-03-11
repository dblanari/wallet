# Apple Pay MPAN for PSP Architecture Pack

This package contains a High-Level Design (HLD), Low-Level Design (LLD), and PlantUML diagrams for integrating **Apple Pay merchant tokens / MPAN** into a PSP that already supports standard Apple Pay.

## Contents

- `docs/01-HLD.md` — high-level architecture, scope, capabilities, non-functional requirements, rollout.
- `docs/02-LLD.md` — logical services, APIs, data model, workflows, state machine, error handling, security.
- `diagrams/context.puml` — C4 Level 1 context diagram.
- `diagrams/container.puml` — C4 Level 2 container diagram.
- `diagrams/components-checkout.puml` — C4 Level 3 component diagram for onboarding and checkout.
- `diagrams/components-token-lifecycle.puml` — C4 Level 3 component diagram for token lifecycle and MIT charging.
- `diagrams/sequence-mpan-flow.puml` — sequence diagram for MPAN creation, CIT, and MIT.
- `diagrams/sequence-onboarding-registration.puml` — sequence diagram for merchant web onboarding and registration.

## Scope

- Apple Pay one-time payments continue to work unchanged.
- Adds support for Apple Pay specialized request types that can create merchant tokens / MPAN.
- Supports:
  - initial cardholder-initiated transaction (CIT)
  - subsequent merchant-initiated transaction (MIT)
  - token lifecycle notifications
  - unlink / invalidate token
  - web merchant mass enablement using Apple Pay Web Merchant Registration API

## Key design points

- Existing standard Apple Pay path remains intact.
- New merchant-token path is added as a capability in the PSP orchestration layer.
- Initial approved shopper transaction creates the reusable payment agreement.
- Subsequent MIT uses stored token references and network transaction linkage.
- Token lifecycle is handled asynchronously using Apple notification callbacks.

## Reference sources

- Apple Pay Platform Integration Guide (Sept 2025)
- Apple Pay Web Merchant Registration API docs
- Merchant Token Notification Services docs
- Apple Pay Sandbox Testing docs

## Rendering PlantUML

These `.puml` files are self-contained and do not require remote includes.

Example:

```bash
plantuml diagrams/*.puml
```

