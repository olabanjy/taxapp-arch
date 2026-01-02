# Wethax – MBS e-Invoicing Service Provider Architecture

## Overview

Wethax is designed to operate as an **e-Invoicing Service Provider / Access Point** within Nigeria’s **MBS e-Invoicing framework**, enabling:

- Invoice ingestion from merchant systems (ERP/POS/billing tools)
- Canonical transformation and validation
- Secure digital signing using managed cryptographic keys
- Secure real-time exchange with MBS infrastructure
- Reliable acknowledgment, status tracking, and auditability

---

## Architectural Goals

- Regulatory alignment with the MBS e-Invoicing framework
- Security-first design (mTLS, signing, audit trails)
- Multi-tenant isolation for merchants
- High availability and resilience
- Real-time processing with guaranteed delivery
- Extensible validation rules and connectors

---

## Logical System Architecture Diagram

## End-to-End Invoice Processing Flow (Sequence)

This section describes the complete lifecycle of an invoice as it flows from a merchant system, through the Wethax platform, and into the MBS e-Invoicing infrastructure.

## End-to-End Invoice Flow (Logical Diagram)

## End-to-End Invoice Processing Flow (Boxed Flow Chart)

```
┌──────────────────────────────┐
│        Merchant ERP / POS    │
│  (Invoice Generation System) │
└───────────────┬──────────────┘
                │
                │ POST /invoices
                │ (payload + idempotency key)
                ▼
┌──────────────────────────────┐
│      Wethax API Gateway      │
│  - Authentication            │
│  - Rate limiting             │
│  - Idempotency enforcement   │
└───────────────┬──────────────┘
                │
                ▼
┌──────────────────────────────┐
│        Invoice Ledger        │
│        Status: RECEIVED      │
└───────────────┬──────────────┘
                │
                ▼
┌──────────────────────────────┐
│       Validation Engine      │
│  - Schema validation         │
│  - Business & tax rules      │
└───────────────┬──────────────┘
        ┌───────┴────────┐
        │                │
        │ FAIL           │ PASS
        ▼                ▼
┌──────────────────┐  ┌──────────────────────────────┐
│ Validation Error │  │        Signing Service        │
│ 422 Response     │  │  - Hash generation            │
└───────┬──────────┘  │  - Digital signature          │
        │             └───────────────┬──────────────┘
        │                             │
        │                             ▼
        │             ┌──────────────────────────────┐
        │             │          HSM / KMS            │
        │             │  Private key never exposed    │
        │             └───────────────┬──────────────┘
        │                             │
        │                             ▼
        │             ┌──────────────────────────────┐
        │             │        Signed Invoice         │
        │             │        Status: SIGNED         │
        │             └───────────────┬──────────────┘
        │                             │
        │                             ▼
        │             ┌──────────────────────────────┐
        │             │    IRN & QR Generation        │
        │             └───────────────┬──────────────┘
        │                             │
        │                             ▼
        │             ┌──────────────────────────────┐
        │             │  Message Queue (Retry / DLQ)  │
        │             └───────────────┬──────────────┘
        │                             │
        │                             ▼
        │             ┌──────────────────────────────┐
        │             │        MBS Connector          │
        │             │  - mTLS                      │
        │             │  - Signed API request        │
        │             └───────────────┬──────────────┘
        │                             │
        │                             ▼
        │             ┌──────────────────────────────┐
        │             │           MBS API             │
        │             │  Government e-Invoicing Hub   │
        │             └───────────────┬──────────────┘
        │                             │
        │               ┌─────────────┴─────────────┐
        │               │                           │
        │               ▼                           ▼
        │   ┌──────────────────────┐   ┌────────────────────────┐
        │   │  Acknowledgement     │   │  Async Status Events     │
        │   │  - IRN / Reference   │   │  - CLEARED               │
        │   │  - Initial status    │   │  - REJECTED              │
        │   └───────────┬──────────┘   └───────────┬────────────┘
        │               │                            │
        │               └──────────────┬─────────────┘
        │                              ▼
        │             ┌──────────────────────────────┐
        │             │        Invoice Ledger         │
        │             │  Immutable lifecycle record  │
        │             └───────────────┬──────────────┘
        │                             │
        │                             ▼
        │             ┌──────────────────────────────┐
        │             │   Merchant Notification       │
        │             │  - Webhook or polling         │
        │             └───────────────┬──────────────┘
        │                             │
        └─────────────────────────────┘
                │
                ▼
┌──────────────────────────────┐
│        Merchant ERP / POS    │
│     Status updated locally   │
└──────────────────────────────┘
```


## Endpoints

This section describes the external and internal interfaces used for invoice submission, processing, exchange, and status tracking within the Wethax MBS e-Invoicing platform.

---

## 1. Merchant → Wethax (Inbound APIs)

These endpoints are exposed by Wethax for merchant ERP, POS, or billing systems.

### Authentication
- OAuth 2.0 / JWT for portal users and service accounts
- API Key–based authentication per merchant (tenant)
- All requests must be sent over HTTPS

---

### Invoice Submission

#### Submit Single Invoice
- **POST** `/api/v1/invoices`

Submits a single invoice for validation, signing, and onward transmission to MBS.

**Required Headers**
- `Authorization: Bearer <token>` or `X-API-Key: <key>`
- `Idempotency-Key: <unique-key-per-invoice>`

**Responses**
- `201 Created` – Invoice accepted for processing
- `422 Unprocessable Entity` – Validation failed
- `409 Conflict` – Duplicate idempotency key

---

#### Submit Bulk Invoices
- **POST** `/api/v1/invoices/bulk`

Submits multiple invoices in a single request.  
Supports partial success (some invoices may fail validation).

---

### Invoice Query & Status

#### Get Invoice Details
- **GET** `/api/v1/invoices/{invoice_id}`

Returns the canonical invoice record as stored by Wethax.

---

#### Get Invoice Status
- **GET** `/api/v1/invoices/{invoice_id}/status`

Returns the current lifecycle status and timestamps.

---

#### Get Invoice Events
- **GET** `/api/v1/invoices/{invoice_id}/events`

Returns the full append-only event timeline for the invoice.

---

### Invoice Artifacts

#### Download Signed Invoice
- **GET** `/api/v1/invoices/{invoice_id}/artifact`

Downloads signed artifacts such as:
- Signed JSON or XML
- PDF representation (if generated)

Access is restricted by tenant isolation and RBAC.

---

### Merchant Webhooks (Outbound from Wethax)

Merchants may register webhook endpoints to receive real-time status updates.

#### Webhook Event Delivery
- **POST** `/api/v1/webhooks/merchant/events`

**Common Events**
- `invoice.validation_failed`
- `invoice.signed`
- `invoice.acked`
- `invoice.cleared`
- `invoice.rejected`

**Security Recommendations**
- HMAC signature header (e.g. `X-Wethax-Signature`)
- Timestamp header to prevent replay attacks

---

## 2. Wethax → MBS (Outbound Integration)

These interactions are handled internally by the Wethax MBS Connector.  
Exact endpoint paths depend on the official MBS API specification.

### Core Actions
- **SUBMIT_INVOICE**
  - Transmit validated and signed invoice using mutual TLS (mTLS)

- **QUERY_INVOICE_STATUS**
  - Fetch invoice processing state from MBS when required

- **RETRY_TRANSMISSION**
  - Automatic retry with exponential backoff via queue system

---

## 3. MBS → Wethax (Inbound Callbacks)

Wethax exposes secure callback endpoints for MBS acknowledgements and status updates.

### Invoice Status Callback
- **POST** `/api/v1/mbs/callbacks/invoice-status`

**Typical Payloads**
- Invoice acknowledgement (IRN or reference assigned)
- Clearance confirmation
- Rejection notification

**Security Controls**
- Mutual TLS (if supported by MBS)
- Request signature verification
- IP allow-listing
- Strict schema validation

---

## 4. Invoice Lifecycle States

Wethax exposes a consistent lifecycle model across all interfaces.

### Primary States
- `RECEIVED`
- `VALIDATED`
- `SIGNED`
- `READY_TO_SEND`
- `ACKED`
- `CLEARED`
- `REJECTED`


