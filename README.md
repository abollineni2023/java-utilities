
# Billing System Enhancement (Java Spring Boot)

Minimal reference implementation for a Billing System in **Java 17 + Spring Boot 3** with JWT auth, billing and payment endpoints, H2 DB, Swagger UI, and Docker packaging.

## Quick Start

```bash
mvn spring-boot:run
```

### Authenticate (get a JWT)
```bash
curl -X POST http://localhost:8080/auth/login -H "Content-Type: application/json" -d '{"username":"demo","password":"demo"}'
```

Copy the `token` value and use it in the next calls:

### List invoices
```bash
curl -H "Authorization: Bearer <TOKEN>" "http://localhost:8080/api/billing/invoices?customerId=1"
```

### Charge a payment
```bash
curl -X POST http://localhost:8080/api/payments/charge   -H "Authorization: Bearer <TOKEN>" -H "Content-Type: application/json"   -d '{"invoiceId":1,"amount":49.99,"method":"CARD"}'
```

Swagger UI: http://localhost:8080/swagger-ui/index.html

## Notes
- Replace demo login with real user validation.
- Switch H2 to MySQL/Postgres for production.
- Kafka config is a placeholder; enable if needed.
- Do not hardcode secrets; externalize via env vars or vault.
