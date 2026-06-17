---
name: banking-no-secrets-in-code
description: >-
  Guides secure secret handling in banking projects — env vars, secret managers,
  config placeholders, and test credentials. Use when writing or reviewing code
  that handles passwords, API keys, tokens, connection strings, or committed
  configuration files.
---

# Banking — No Secrets in Code

## Required practices

- Read secrets from environment variables, secret managers (e.g. Azure Key Vault, AWS Secrets Manager), or runtime injection — never from literals in code.
- Keep `.env` and local secret files out of git; use `.env.example` with placeholders only.
- In YAML, properties, or JSON config committed to the repo, use `${ENV_VAR}` placeholders, not real values.
- In tests, use fake credentials (`"test-password"`, `"changeme"`) — never production-like secrets.

## Examples

```java
// BAD
private static final String DB_PASSWORD = "Pr0d_S3cret!";
String apiKey = "sk-live-abc123xyz";

// GOOD
@Value("${db.password}")
private String dbPassword;
```

```yaml
# BAD (application.yml)
spring:
  datasource:
    password: MyRealPassword123

# GOOD
spring:
  datasource:
    password: ${DB_PASSWORD}
```

Refuse to add plaintext secrets; suggest env vars or secret-manager integration. When spotting existing secrets, recommend rotation and removal from git history — do not run destructive git commands unless explicitly asked.
