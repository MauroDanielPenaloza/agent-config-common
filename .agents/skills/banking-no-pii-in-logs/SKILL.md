---
name: banking-no-pii-in-logs
description: >-
  Guides safe logging in banking projects — no PII in logs, structured logging,
  masking, and redaction. Use when writing or reviewing logging, error handling,
  console output, or debug statements in backend (Java) or frontend (React) code.
---

# Banking — No PII in Logs

## Required practices

- Log only non-identifying correlation IDs, internal opaque IDs, or masked values (e.g. last 4 digits of account/card).
- Never log full HTTP request/response bodies, SQL parameters, or exception messages that embed customer objects.
- Use structured logging; redact or omit PII fields explicitly.
- In tests, avoid asserting on real-looking PII in log output.
- Do not suggest `toString()` on domain entities that may contain PII unless those fields are explicitly excluded.

## Examples — Java
EDITADO

```java
// BAD
log.info("Transfer for customer {} IBAN {}", customer.getName(), customer.getIban());
log.error("Failed to process request: {}", requestBody);
log.debug("Customer entity: {}", customer);

// GOOD
log.info("Transfer completed",
    kv("customerId", customer.getId()),
    kv("correlationId", correlationId));
log.error("Failed to process transfer",
    kv("correlationId", correlationId),
    kv("errorCode", e.getCode()));
```

## Examples — React

```javascript
// BAD
console.log("User logged in", user);
console.error("Payment failed", { name: customer.name, iban: customer.iban });
console.debug("Form submit", formData); // may contain email, DNI, address

// GOOD
console.info("Payment completed", {
  customerId: customer.id,
  correlationId,
});
console.error("Payment failed", {
  customerId: customer.id,
  correlationId,
  errorCode: error.code,
});
console.debug("Form submit", { formId: "kyc-step-2", correlationId });
```

When reviewing or writing logging code, flag violations and propose masked or redacted alternatives.
