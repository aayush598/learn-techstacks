# Error response design

> **Error response design** · Module 8 — API Design and API Management

## The idea in plain words
Error response design is a consistent, machine-readable format for failures: a status code plus a structured body with an error code, human message, optional field details, and a request/correlation ID.

## Why you care
Clients need to distinguish retryable failures from permanent ones, display helpful messages, and correlate reports with server logs. Inconsistent error formats make every consumer write brittle string-parsing hacks.

## A good error contract
```json
{
  "error": {
    "code": "PAYMENT_DECLINED",
    "message": "The card was declined.",
    "details": [{"field": "card.expiry", "reason": "expired"}],
    "retryable": false,
    "request_id": "req_8f2a"
  }
}
```
Rules:
1. Always pair the right HTTP status with a stable `code` enum (not just a message).
2. Use a consistent shape for all 4xx/5xx responses.
3. Include `request_id` for correlation; never leak stack traces or internal details.
4. Provide `details` for validation errors and `Retry-After` for `429`/`503`.

## Picture the flow
```text
Failure -> classify (status + stable code) -> structured body + request_id
   -> log with same request_id -> client branches on code/retryable
```

## A concrete example
`422` with `code: VALIDATION_FAILED` and `details` listing the exact invalid fields lets a form highlight inputs, while `503` with `retryable: true` tells the client to back off and retry.

## Common mistakes
- Returning HTML error pages or plain strings from a JSON API.
- Changing error messages/codes arbitrarily (clients parse messages).
- Exposing stack traces, SQL errors, or PII that leak internals.

## What to watch (metrics)
- Error-code distribution, unhandled 500 rate, client retry rate on non-retryable errors, correlation-ID coverage.

## 30-second interview answer
"I use one consistent error envelope with HTTP status, a stable machine-readable code, a safe message, field details for validation, a retryable hint, and a request_id matching server logs. Never leak stack traces, and never make clients parse free-form messages."
