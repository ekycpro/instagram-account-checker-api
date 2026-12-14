# Instagram Checker API — official examples | eKYC Pro

The eKYC Pro Instagram Checker API accepts an E.164 phone number or an email address and returns a synchronous JSON response.

- Product page: https://ekycpro.com/tools/instagram
- API base URL: `https://api.ekycpro.com`
- Authentication: `X-API-Key`
- API key environment variable: `EKYCPRO_API_KEY`
- License: MIT

## Processing model

Each request contains one identifier. Read `success` before interpreting the result.

```bash
curl -X POST "https://api.ekycpro.com/v1/check" -H "X-API-Key: ${EKYCPRO_API_KEY}" -H "Content-Type: application/json" -d '{"service_type":"instagram","identifier":"+14155550100"}'
```

## Products and limits

| Code | Name | Input | Limits | Result fields | Documentation |
| --- | --- | --- | --- | --- | --- |
| `instagram` | Instagram Checker | phone | 1 identifier | `id, identifier, registered, billed, cost, cost_usd` | [docs](https://docs.ekycpro.com/instagram-number-checker) |
| `instagram_email` | Instagram Email Checker | email | 1 identifier | `id, identifier, registered, billed, cost, cost_usd` | [docs](https://docs.ekycpro.com/instagram-email-checker) |

## Response and boundaries

- A response with `success=false` and `error=NOT_FOUND` is inconclusive and unbilled. Keep it separate from a confirmed negative result.
- Authentication keys must come from environment variables or a secret manager; never commit keys or call private/internal endpoints.
- Product prices can change. Check the official pricing page at runtime; this repository intentionally does not hard-code a price.
- Use only identifiers you are authorized to process and follow applicable privacy, platform, and data-protection requirements.

## Runnable examples

Seven self-contained examples are provided under `examples/`: Python, Node.js, Go, Java, C#, PHP, and Shell each call the synchronous `POST /v1/check` endpoint with HTTP error handling. Set the server-side API-key environment variable before running them.

## Official resources

- `instagram`: https://docs.ekycpro.com/instagram-number-checker
- `instagram_email`: https://docs.ekycpro.com/instagram-email-checker
- Pricing: https://ekycpro.com/pricing
- OpenAPI contract: [openapi.yaml](openapi.yaml)

Last reviewed: 2026-12-14.
