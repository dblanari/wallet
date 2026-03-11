# Google Pay wallet integration for PSPs

This bundle contains C4-PlantUML diagrams for a PSP that wants to support Google Pay payment acceptance for merchants.

Files:
- google-pay-system-context.puml
- google-pay-containers.puml
- google-pay-components-cit.puml
- google-pay-components-mit.puml

Modeling assumptions:
- This architecture is for Google Pay payment acceptance, not Google Wallet passes.
- The PSP path shown is the supported processor or gateway model using Google Pay `PAYMENT_GATEWAY` tokenization.
- Web hosted checkout is modeled as an optional PSP pattern for mass enablement.
- Merchant-initiated recurring or auto-reload charges reuse stored credentials through the PSP and do not call Google Pay again.
