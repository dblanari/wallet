# Low-Level Design (LLD)

## 1. Overview

This document describes the logical services, APIs, data structures, workflows, and state transitions required to implement Apple Pay MPAN support in a PSP that already supports standard Apple Pay.

## 2. Logical service decomposition

### 2.1 API Gateway
Responsibilities:

- merchant authentication and authorization
- request validation
- idempotency enforcement
- routing to internal services
- audit context propagation

### 2.2 Merchant Onboarding Service
Responsibilities:

- merchant Apple Pay capability enablement
- onboarding mode management
- domain verification workflow
- register/unregister merchant domains with Apple
- merchant details sync

### 2.3 Checkout Orchestration Service
Responsibilities:

- build Apple Pay payment request payloads
- choose request type: standard, recurring, automatic reload, deferred
- validate merchant configuration for merchant-token capable flows
- create payment session context
- coordinate the first CIT processing request

### 2.4 Payment Processing Service
Responsibilities:

- submit initial CIT authorization
- classify MIT charging requests
- build processor payloads
- processor adapter routing
- persist authorization outcomes

### 2.5 Token Vault Service
Responsibilities:

- store MPAN and linkage values
- maintain token state machine
- expose token lookup by agreement, customer, merchant
- process lifecycle updates and explicit unlink

### 2.6 Notification Service
Responsibilities:

- receive GET notification callback from Apple
- extract `eventId`
- fetch event details from Apple using merchant context
- publish normalized event to queue

### 2.7 Event Processor
Responsibilities:

- consume normalized token lifecycle events
- update vault state
- notify merchant-facing webhook or internal systems
- create support/audit entries

## 3. Proposed merchant-facing APIs

## 3.1 Merchant onboarding

### POST `/v1/apple-pay/merchants`
Creates or updates Apple Pay capability for a merchant.

Request:

```json
{
  "merchantId": "mrc_123",
  "channel": "web",
  "onboardingMode": "PSP_MANAGED_WEB",
  "displayName": "Example Merchant Ltd"
}
```

### POST `/v1/apple-pay/merchants/{merchantId}/domains`
Registers one or more domains for Apple Pay web.

Request:

```json
{
  "domains": [
    "checkout.example.com",
    "pay.example.com"
  ]
}
```

### DELETE `/v1/apple-pay/merchants/{merchantId}/domains`
Unregisters one or more domains.

Request:

```json
{
  "domains": ["pay.example.com"]
}
```

### GET `/v1/apple-pay/merchants/{merchantId}`
Returns onboarding status, domain status, and registration summary.

## 3.2 Checkout and charging

### POST `/v1/payments/apple-pay/sessions`
Creates a checkout session context.

Request:

```json
{
  "merchantId": "mrc_123",
  "orderId": "ord_456",
  "mode": "RECURRING",
  "amount": 1299,
  "currency": "EUR",
  "countryCode": "RO",
  "customerId": "cus_001",
  "agreement": {
    "agreementId": "agr_001",
    "label": "Monthly Pro Plan",
    "frequency": "MONTHLY",
    "amountType": "FIXED"
  },
  "tokenNotificationUrl": "https://psp.example.com/v1/apple-pay/token-notifications"
}
```

### POST `/v1/payments/apple-pay/authorize`
Handles initial customer-authorized CIT.

Request:

```json
{
  "merchantId": "mrc_123",
  "sessionId": "aps_123",
  "agreementId": "agr_001",
  "applePayPaymentData": "<opaque or encrypted payload>",
  "idempotencyKey": "43bb5..."
}
```

### POST `/v1/payments/apple-pay/mit`
Charges a stored Apple Pay merchant token.

Request:

```json
{
  "merchantId": "mrc_123",
  "agreementId": "agr_001",
  "customerId": "cus_001",
  "amount": 1299,
  "currency": "EUR",
  "merchantReference": "inv_2025_10_001",
  "reasonCode": "RECURRING",
  "idempotencyKey": "cb920..."
}
```

Response:

```json
{
  "paymentId": "pay_001",
  "status": "AUTHORIZED",
  "networkResponseCode": "00"
}
```

### POST `/v1/apple-pay/tokens/{agreementId}/unlink`
Explicitly invalidates a merchant token and blocks future MIT.

## 4. Internal service APIs

### 4.1 Token Vault Service
- `createAgreementToken()`
- `getActiveTokenByAgreementId()`
- `markTokenUnlinked()`
- `applyLifecycleEvent()`
- `storeInitialTransactionLinkage()`

### 4.2 Processor Adapter API
- `authorizeInitialCIT()`
- `authorizeMIT()`
- `voidOrRefund()`

### 4.3 Apple Integration Client
- `registerMerchantDomains()`
- `unregisterMerchantDomains()`
- `getMerchantDetails()`
- `fetchMerchantTokenEvent(eventId, merchantContext)`
- `invalidateMerchantToken()`

## 5. Canonical domain model

## 5.1 MerchantApplePayProfile

| Field | Type | Notes |
|---|---|---|
| merchant_id | string | PSP merchant identifier |
| channel | enum | WEB, APP, BOTH |
| onboarding_mode | enum | MERCHANT_MANAGED, PSP_MANAGED_WEB |
| apple_merchant_identifier | string | logical mapping to Apple merchant context |
| registration_status | enum | PENDING, ACTIVE, FAILED, DISABLED |
| created_at | timestamp | audit |
| updated_at | timestamp | audit |

## 5.2 MerchantDomain

| Field | Type | Notes |
|---|---|---|
| domain_name | string | FQDN |
| verification_status | enum | PENDING, READY, VERIFIED, FAILED |
| registration_status | enum | NOT_REGISTERED, REGISTERED, UNREGISTERED |
| last_check_at | timestamp | last readiness check |
| last_error | string | failure summary |

## 5.3 ApplePayAgreementToken

| Field | Type | Notes |
|---|---|---|
| agreement_id | string | merchant or PSP agreement key |
| merchant_id | string | owner merchant |
| customer_id | string | customer reference |
| token_type | enum | MPAN, FALLBACK_DPAN |
| token_reference | string | encrypted token / reference |
| token_status | enum | PENDING, ACTIVE, UNLINKED, INVALID, SUSPENDED |
| original_transaction_id | string | internal payment id for first CIT |
| trid | string | original transaction linkage from network / processor |
| merchant_token_identifier | string | if exposed by downstream response |
| payment_network | string | VISA, MC, AMEX, etc |
| funding_hint | string | optional masked card metadata |
| expires_at | timestamp | optional |
| created_at | timestamp | audit |
| updated_at | timestamp | audit |

## 5.4 PaymentRecord

| Field | Type | Notes |
|---|---|---|
| payment_id | string | PSP payment id |
| merchant_id | string | owner merchant |
| agreement_id | string | optional for token flows |
| payment_type | enum | APPLE_PAY_STANDARD, APPLE_PAY_CIT, APPLE_PAY_MIT |
| amount | integer | minor units |
| currency | string | ISO 4217 |
| status | enum | AUTHORIZED, DECLINED, FAILED, CAPTURED |
| processor_reference | string | acquirer / processor ref |
| network_reference | string | network ref / TRID if returned |
| created_at | timestamp | audit |

## 5.5 TokenLifecycleEvent

| Field | Type | Notes |
|---|---|---|
| event_id | string | Apple event identifier |
| merchant_id | string | resolved from request context |
| agreement_id | string | resolved after token match |
| merchant_token_identifier | string | Apple token id |
| event_type | enum | UNLINK, UPDATED_METADATA, UPDATED_CARD_ART |
| event_reason | string | e.g. UNLINKDEVICE |
| raw_payload | json | original Apple payload |
| processed_status | enum | RECEIVED, PROCESSED, FAILED |
| created_at | timestamp | audit |

## 6. State machines

## 6.1 Token state transitions

| Current | Event | Next | Action |
|---|---|---|---|
| PENDING | Initial CIT authorized and linkage stored | ACTIVE | enable MIT |
| ACTIVE | UNLINK event | UNLINKED | block MIT immediately |
| ACTIVE | Explicit unlink | UNLINKED | call Apple invalidate endpoint |
| ACTIVE | Metadata updated | ACTIVE | refresh metadata |
| ACTIVE | Processing integrity issue | SUSPENDED | manual review |
| SUSPENDED | Manual re-enable | ACTIVE | restore MIT eligibility |
| Any | Hard corruption / compliance action | INVALID | permanent block |

## 7. Detailed workflows

## 7.1 Merchant onboarding workflow (web)

1. Merchant submits domains.
2. Onboarding Service creates domain records with `PENDING` status.
3. Domain Verification Worker checks:
   - DNS resolvable
   - HTTPS reachable
   - verification file present at expected path
4. Status becomes `READY` when checks pass.
5. Apple Integration Client calls registration API.
6. On success, domain status becomes `REGISTERED`; merchant profile becomes `ACTIVE` if all mandatory domains are registered.
7. On failure, errors are stored and surfaced to the portal.

## 7.2 Initial CIT workflow

1. Merchant creates Apple Pay session for `RECURRING`, `AUTOMATIC_RELOAD`, or `DEFERRED` mode.
2. Checkout Service validates merchant capability and domain registration.
3. Merchant frontend presents Apple Pay to customer.
4. Customer approves and payment data is posted to PSP.
5. Payment Processing Service calls processor adapter to submit initial authorization.
6. Processor response is normalized.
7. Token Vault stores:
   - token type / reference
   - TRID or equivalent linkage
   - merchant token identifier if available
   - status `ACTIVE` after successful persistence
8. Payment result is returned to merchant.

## 7.3 MIT workflow

1. Merchant billing system calls MIT API.
2. API Gateway validates idempotency key.
3. Token Vault resolves active agreement token.
4. If token is not `ACTIVE`, request fails with deterministic error.
5. Payment Processing Service builds MIT request using token reference and original linkage.
6. Processor adapter submits authorization.
7. Result is stored in PaymentRecord.
8. Merchant receives normalized response.

## 7.4 Token notification workflow

1. Apple calls `GET /v1/apple-pay/token-notifications/{eventId}`.
2. Notification Service persists receipt record.
3. Notification Service resolves merchant context from route or associated mapping.
4. Notification Service calls Apple event endpoint.
5. Raw event is published to event queue.
6. Event Processor applies state transition:
   - `UNLINK` => mark token `UNLINKED`
   - `UPDATED_METADATA` => refresh masked metadata and expiry
   - `UPDATED_CARD_ART` => optional display update only
7. Event outcome is logged and support alerts are emitted when needed.

## 7.5 Explicit unlink workflow

1. Merchant or support user requests unlink.
2. Token Vault checks token state.
3. Apple Integration Client calls invalidate endpoint.
4. If Apple call succeeds, token is marked `UNLINKED`.
5. Merchant billing system is notified to stop future charges.

## 8. Error handling model

### 8.1 Merchant-facing error categories

| Category | Code | Meaning |
|---|---|---|
| configuration | `APPLE_PAY_NOT_ENABLED` | merchant capability missing |
| configuration | `DOMAIN_NOT_REGISTERED` | web onboarding incomplete |
| processing | `TOKEN_NOT_ACTIVE` | token unlinked, invalid, or suspended |
| processing | `MIT_LINKAGE_MISSING` | original linkage value not stored |
| external | `APPLE_EVENT_FETCH_FAILED` | notification event lookup failed |
| external | `PROCESSOR_DECLINED` | authorization declined by processor/network |
| security | `REQUEST_NOT_AUTHORIZED` | failed authN/authZ |

### 8.2 Retry policy

- callback receipt processing: safe retry
- Apple event fetch: exponential backoff with dead-letter queue
- processor authorization: only retry for technical failures, not declines
- registration API: retry only when request is known to be idempotent

## 9. Security design

### 9.1 Data protection
- encrypt token references at rest with envelope encryption
- never log full token references
- mask merchant token metadata in support UIs

### 9.2 Key and certificate management
- Apple credentials and certificates stored in managed secret store
- dual active certificates supported for rotation
- separate non-production and production trust material

### 9.3 Access control
- onboarding actions scoped to merchant admins
- unlink is privileged and fully audited
- internal service-to-service communication uses mTLS or signed service identity

## 10. Idempotency and consistency

- all merchant-facing POST APIs accept idempotency key
- MIT requests store idempotency outcome for replay safety
- lifecycle event processing keyed by `eventId`
- onboarding domain registration keyed by merchant + domain set hash

## 11. Logging and monitoring

### 11.1 Metrics
- `applepay_onboarding_register_success_total`
- `applepay_cit_authorized_total`
- `applepay_mit_authorized_total`
- `applepay_token_unlinked_total`
- `applepay_notification_fetch_failed_total`

### 11.2 Structured logs
Mandatory log fields:

- merchantId
- agreementId
- paymentId
- eventId
- idempotencyKey
- processor
- resultCategory

## 12. Suggested implementation order

1. merchant profile and domain model
2. onboarding and registration integration
3. checkout request mode extension
4. token vault schema and state machine
5. initial CIT persistence of linkage values
6. MIT API and processor adapter
7. token notification callback and event processing
8. explicit unlink
9. observability and hardening

