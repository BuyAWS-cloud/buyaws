# API Quota & Troubleshooting Reference (Bedrock, SES & Azure AI Foundry)

> Source: [BuyAWS](https://buyaws.xyz/en) — Engineering reference condensed from our technical guides ([Bedrock](https://buyaws.xyz/en/guides/aws-bedrock-guide) · [SES](https://buyaws.xyz/en/blog/aws-ses-production-guide) · [Azure AI Foundry](https://buyaws.xyz/en/blog/azure-foundry-quota-guide)). Always confirm live rules against official provider documentation.

## 1. AWS Bedrock

### Key Checklist
- Quotas are enforced per **region + model** across both **RPM** (requests/min) and **TPM** (tokens/min).
- Most serverless models auto-subscribe via AWS Marketplace on first invocation (allow 2–15 minutes to activate).
- Custom IAM roles/users performing first-time invocation need `aws-marketplace:Subscribe`, `aws-marketplace:Unsubscribe`, and `aws-marketplace:ViewSubscriptions` alongside `bedrock:InvokeModel`.
- Anthropic Claude models require submitting the First-Time Use (FTU) form in the console or via `PutUseCaseForModelAccess`.

### Common Errors

| Error | Likely Cause | Recommended Fix |
|---|---|---|
| `UnauthorizedOperation` | Restricted role/session or missing IAM policy | Switch to the management session (`AccountFullAccessRole`) and generate least-privilege IAM / Bedrock API credentials |
| `AccessDeniedException` | Missing Marketplace IAM permissions, activation pending, or missing FTU form | Add Marketplace subscribe permissions, wait 2–15 minutes, and verify FTU submission for Claude |
| `ThrottlingException` (HTTP 429) | Exceeded regional RPM or TPM limit | Implement exponential backoff with jitter, or move to a higher quota tier |
| `ValidationException` | Wrong region or missing Inference Profile ID | Match SDK `region_name` and use cross-region inference profile IDs where required (e.g., `us.anthropic...` / `eu.anthropic...`) |

---

## 2. AWS SES (Production)

### Key Thresholds & Authentication
- Track three separate metrics per region: **Production Access**, **24-hour sending quota**, and **Max Send Rate**.
- Keep **Bounce Rate < 5%** (10% commonly triggers suspension) and **Complaint Rate < 0.1%** (0.5% commonly halts sending).
- Publish **SPF, DKIM (CNAME), and DMARC** records (plus a custom `MAIL FROM` domain) on a dedicated sending subdomain (e.g., `mail.yourdomain.com`).
- Test delivery against `success@simulator.amazonses.com` and attach SNS feedback loops to automatically suppress hard bounces and complaints.
- Warm up new domains gradually over 7–14 days and isolate transactional mail from marketing traffic.

### Common Errors

| Error / Symptom | Likely Cause | Recommended Fix |
|---|---|---|
| `MessageRejected: Email address is not verified` | Unverified domain or wrong SES region | Confirm domain verification in the exact region targeted by your code |
| `Throttling: Maximum sending rate exceeded` | Request rate exceeds `Max Send Rate` | Add a rate limiter and exponential backoff in the sending queue |
| Emails land in spam | Missing DNS authentication or poor content reputation | Verify SPF/DKIM/DMARC propagation and monitor Gmail Postmaster Tools |

---

## 3. Azure AI Foundry (1M TPM)

### Key Rules
- **1M TPM** measures combined input + output tokens per minute (distinct from raw request concurrency).
- Prefer **Global Standard** for larger throughput pools; use **Standard** when strict single-region data residency is required.
- Quotas are bound to **subscription + model + deployment type**.
- API calls reference your custom **Deployment Name** and a matching `api-version`, not the raw base model name.

### Common Errors

| Error | Likely Cause | Recommended Fix |
|---|---|---|
| `429 TooManyRequests` | Deployment TPM or RPM saturated | Split workloads across deployments with independent caps and respect the `Retry-After` response header |
| `404 DeploymentNotFound` | Base model name passed instead of Deployment Name, or wrong `api-version`/endpoint | Verify exact Deployment Name, endpoint region, and API version |
| `400 content_filter` | Request or output triggered built-in safety filtering | Review prompt inputs and policy compliance |

---

## Security & Cost Controls

- Store all keys in environment variables or a dedicated secrets manager; never commit credentials to source control.
- Protect any proxy/gateway layer (e.g., LiteLLM, One-API) with strong authentication and rate limits.
- Enable **AWS Budgets** and **Azure Cost Management** alerts before production traffic.
- Follow each provider's Terms of Service and Acceptable Use Policy.

---

**Related Store Pages:** [AWS Bedrock](https://buyaws.xyz/en/products/aws-bedrock-api) · [AWS SES 50K](https://buyaws.xyz/en/products/aws-ses-50k) · [Azure AI 1M TPM](https://buyaws.xyz/en/products/azure-ai-1m-tpm) · [Storefront](https://buyaws.xyz/en)
