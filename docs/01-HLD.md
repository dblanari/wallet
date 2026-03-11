# High-Level Design (HLD)

## 1. Purpose

This document defines the target high-level architecture for adding **Apple Pay merchant token / MPAN support** to a Payment Service Provider (PSP) that already supports **standard Apple Pay one-time payments**.

The design covers:

- merchant onboarding for Apple Pay web at scale
- Apple Pay specialized payment request support for merchant tokens
- MPAN creation and storage
- initial **Cardholder-Initiated Transaction (CIT)**
- subsequent **Merchant-Initiated Transactions (MIT)**
- token lifecycle notifications and unlink handling
- production controls, observability, and operational support

## 2. Business objective

Enable merchants to use Apple Pay as a reusable card-on-file payment method for use cases such as:

- recurring subscriptions
- usage-based billing
- automatic reload / top-up
- deferred or delayed charges

The PSP must preserve existing Apple Pay checkout behavior while introducing a new reusable credential flow.

## 3. Reference requirements summary

The architecture aligns to the following Apple requirements and behaviors:

1. A PSP can support merchant onboarding using a **merchant-managed Apple Developer Account** and should support this for app-based Apple Pay.
2. For web mass enablement, a PSP can use the **Apple Pay Web Merchant Registration API** to register merchant domains on behalf of merchants.
3. Merchant domains must be prepared for verification by hosting the domain association file under `/.well-known/`.
4. Merchant-token capable flows are initiated through supported Apple Pay request types such as recurring, automatic reload, and deferred payment requests.
5. The initial shopper-approved flow results in a tokenized credential that can be used for a first **CIT** and later **MIT** processing.
6. Token lifecycle events are pushed to the merchant or PSP using `tokenNotificationURL`; the event details are fetched from Apple using the `eventId`.
7. The lifecycle events include at least **UNLINK**, **UPDATED_METADATA**, and **UPDATED_CARD_ART**.
8. Token management API interactions require secure transport and Apple documentation specifies **mutual TLS** for merchant-token management interactions.

## 4. In scope

- standard Apple Pay checkout remains available
- merchant-token capable checkout mode
- web merchant registration and domain onboarding
- token vault extension to store MPAN-related artifacts
- MIT processing API
- lifecycle event processing
- unlink / invalidate token flow
- audit, logging, monitoring, and support tooling

## 5. Out of scope

- redesign of the existing standard Apple Pay integration
- acquirer certification specifics for each network
- consumer-facing subscription management UI
- downstream ERP or billing engine redesign
- app SDK implementation details for each merchant platform

## 6. Architectural principles

### 6.1 Backward compatibility first
The standard Apple Pay one-time flow must continue to work without merchant impact.

### 6.2 Reusable credential as a first-class payment method
MPAN is modeled as a stored payment agreement, not as a variant of a one-time token.

### 6.3 Separation of concerns
The design separates:

- merchant onboarding
- checkout orchestration
- token vault / agreement management
- MIT charging
- token lifecycle processing
- observability and support

### 6.4 Explicit lifecycle control
The PSP must stop MIT charging immediately when a token is unlinked or invalidated.

### 6.5 Security by default
Sensitive data is encrypted at rest, key material is isolated, and mTLS is used where required.

## 7. System context

### External actors and systems

- **Merchant** — configures Apple Pay and initiates payments via PSP APIs
- **Customer** — authorizes Apple Pay payment in wallet
- **Apple Pay** — wallet and payment gateway interactions
- **Apple Web Merchant Registration API** — onboarding API for web merchants
- **Merchant Token Notification Services** — lifecycle event retrieval
- **Payment Network / Token Service Provider** — tokenization and transaction linkage
- **Acquirer / Processor** — authorization and clearing path

### PSP responsibilities

- onboard merchant for Apple Pay web and app support
- orchestrate Apple Pay request generation and payment processing
- persist MPAN and transaction linkage values
- expose charging API for MIT
- receive and process token lifecycle notifications
- support merchant operations and audit

## 8. Target capabilities

### 8.1 Onboarding capability
Support two onboarding modes:

- **Merchant-managed Apple Developer Account**
- **PSP-managed web onboarding via Registration API**

### 8.2 Checkout capability
Support two checkout modes:

- **standard Apple Pay**
- **merchant-token capable Apple Pay**

### 8.3 Vault capability
Store:

- merchant token reference / MPAN
- merchant identifier mapping
- customer / agreement linkage
- original transaction linkage reference (TRID or equivalent)
- token status and event history

### 8.4 Payments capability
Support:

- initial CIT using tokenized Apple Pay data
- later MIT using stored references
- idempotent charging and error classification

### 8.5 Lifecycle capability
Support:

- callback reception
- event detail retrieval from Apple
- state transition and merchant notification
- explicit unlink / invalidation

## 9. High-level architecture

The solution is divided into the following logical containers:

1. **Merchant Portal / Admin UI**
   - onboarding, domain setup, status visibility, support actions
2. **PSP API Gateway**
   - merchant-facing REST APIs, authN/authZ, throttling, idempotency
3. **Merchant Onboarding Service**
   - Apple web registration, domain verification, merchant configuration
4. **Checkout Orchestration Service**
   - standard Apple Pay and merchant-token request building, session orchestration
5. **Payment Processing Service**
   - CIT processing, MIT charging, processor integration
6. **Token Vault Service**
   - secure storage and lifecycle state management for MPAN credentials
7. **Notification Service**
   - receives Apple callbacks and fetches event details
8. **Event Bus / Queue**
   - async decoupling for lifecycle and support notifications
9. **Operational Data Stores**
   - merchant config DB, token DB, payment DB, audit log store

## 10. Core end-to-end flows

### 10.1 Merchant onboarding (web)
1. Merchant submits domains in PSP portal.
2. PSP validates input and instructs merchant to host the Apple verification file.
3. PSP verifies domain reachability and readiness.
4. PSP calls Apple Web Merchant Registration API.
5. PSP stores registration state and exposes status to the merchant.

### 10.2 Initial setup + first charge (CIT)
1. Merchant creates Apple Pay payment request using a merchant-token capable request type.
2. Customer approves with Apple Pay.
3. Apple Pay returns payment object for a merchant-token capable flow.
4. PSP processes the authorization as the first CIT.
5. PSP stores MPAN and original linkage values for future MIT.
6. PSP returns payment success and agreement status to merchant.

### 10.3 Subsequent MIT
1. Merchant billing engine calls PSP MIT charge API.
2. PSP resolves active token by agreement ID.
3. PSP submits MIT using stored token reference and original transaction linkage.
4. PSP stores outcome and returns response to merchant.

### 10.4 Token lifecycle event
1. Apple calls `tokenNotificationURL` with `eventId`.
2. PSP receives callback.
3. PSP fetches event details from Apple.
4. PSP updates token state.
5. PSP notifies merchant systems or blocks future MIT where necessary.

## 11. Non-functional requirements

### 11.1 Availability
- checkout path target: high availability
- lifecycle callback endpoint must be internet-facing and resilient
- MIT charging must be retry-safe and idempotent

### 11.2 Security
- encryption at rest for stored token data and references
- secrets in vault / KMS
- mTLS where Apple requires it
- least-privilege service-to-service access
- audited admin actions for unlink and merchant reconfiguration

### 11.3 Observability
- metrics for onboarding success/failure
- metrics for CIT vs MIT volumes and declines
- metrics for token lifecycle event counts by type
- alerts on callback failures, event retrieval failures, and revoked-token charge attempts

### 11.4 Scalability
- onboarding and notifications must be asynchronous
- MIT charging API must support retry and horizontal scale
- event handling must tolerate duplicates and out-of-order arrival

## 12. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Acquirer field mapping differs by processor | MIT failures | Isolate processor adapters and certification mappings |
| Merchant-token capable request misconfiguration | MPAN not created | Validate request type and merchant config before checkout |
| Lifecycle callback lost or delayed | Stale token state | Queue callback processing and reconcile event failures |
| Domain verification incomplete | Merchant onboarding blocked | Add readiness checks and self-service status visibility |
| Certificate rotation issues | Service outage | Dual-certificate support and rotation runbook |

## 13. Deployment strategy

### Phase 1 — Pilot MVP
- recurring flow only
- one processor/acquirer path
- web onboarding via ops-assisted flow
- UNLINK handling only

### Phase 2 — Production core
- full self-service domain registration
- UPDATED_METADATA / UPDATED_CARD_ART handling
- richer support tooling and alerts

### Phase 3 — Productization
- deferred and automatic reload support
- multi-processor adapters
- enhanced reconciliation and reporting

## 14. Success criteria

- existing Apple Pay one-time merchants continue without change
- pilot merchant can create MPAN and complete first CIT
- MIT succeeds using stored token linkage
- revoked token blocks future MIT within SLA
- onboarding time for web merchants is reduced through PSP-managed registration

