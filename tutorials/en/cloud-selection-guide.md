# Multi-Cloud Selection Quick Reference

> Source: [https://buyaws.xyz/en/blog/cloud-selection-guide](https://buyaws.xyz/en/blog/cloud-selection-guide)
> Note: This is a technical selection overview without hardcoded prices or live stock counts. Always verify current specifications, availability, and pricing on the [BuyAWS product catalog](https://buyaws.xyz/en/products) and each provider's official documentation.

## 1. Selection by Workload

| Workload | Typical Options | Key Evaluation Criteria |
|---|---|---|
| **East Asia / Low-Latency Web & Routing** | Akamai Linode · GCP $300 · Oracle Osaka · AWS `us-west-2` | Regional latency, peering, and outbound bandwidth policies |
| **US/EU Multi-Instance Compute & Testing** | AWS EC2 8 vCPU / 32 vCPU / High-Quota | Regional On-Demand & Spot vCPU quotas and AZ instance availability |
| **LLM API Integration & Inference** | AWS Bedrock (10/50 RPM, Enterprise) · Azure AI 1M TPM | Concurrency limits (RPM) vs token throughput (TPM) |
| **Transactional & Compliant Email Delivery** | AWS SES 50K / High-Quota Production | Production Access status, 24h sending quota, and Max Send Rate |
| **Short-Term Project Evaluation** | GCP (90-day) · Azure Trial (30-day) · OVH $200 · Vultr $250/$300 | Trial expiry rules, eligible services, backup & cleanup discipline |
| **European Traffic & Steady Workloads** | Hetzner Verified · Azure PAYG · Oracle PAYG · Scaleway | Included traffic allowances, non-trial billing, and regional capacity |

## 2. AWS Product Distinctions

- **Builder vs. Standard Management Roles**: For routine EC2, Lightsail, ECR, and CLI usage, capabilities are similar; when multiple Builder ID session cards appear, select the management role session (e.g., `AccountFullAccessRole`) before operating resources or creating least-privilege IAM credentials.
- **EC2 Quotas**: Standard On-Demand vCPU quotas are scoped per region and exclude GPU instance families. Having quota does not guarantee capacity in every AZ.
- **Bedrock RPM vs. TPM**: RPM caps requests per minute (concurrency); TPM caps combined input/output tokens per minute (critical for RAG and long-context workflows).
- **SES Production**: Designed for verified transactional notifications, alerts, and compliant mail. Requires custom domain verification (SPF, DKIM, DMARC).

## 3. Public Clouds, Lightweight VPS & European Providers

- **Microsoft Azure**: Use Trial ($200) for short evaluation, PAYG for continuous commercial workloads, and Azure AI 1M TPM (Microsoft Foundry) for high-throughput model deployments.
- **Google Cloud (GCP)**: Often provides a longer evaluation period (check current official terms) with common East Asia, US, and EU regions.
- **Oracle Cloud**: Home Region is locked at tenancy creation. Always review `Limits, Quotas and Usage` for target shapes and regional capacity.
- **DigitalOcean / Linode / Vultr**: DigitalOcean suits straightforward web hosting and small clusters; Akamai Linode balances East Asia/global nodes and developer UX; Vultr offers broad region coverage for short-term testing.
- **Hetzner / OVHcloud / Scaleway / UpCloud**: Strong options for European regional hosting and outbound bandwidth evaluation.

## 4. Cost Control & Operational Continuity

1. **Configure Budget Alerts Early**: Use AWS Budgets, Azure Cost Management, or GCP Billing Budgets before launching automated workloads.
2. **Adopt Infrastructure as Code & Off-Site Backups**: Keep deployments reproducible with Terraform/Ansible and back up databases and configuration outside any single cloud environment.
3. **Follow Terms of Service**: Use all cloud infrastructure strictly for lawful, compliant workloads in line with each provider's Acceptable Use Policy.

---

**Catalog:** [https://buyaws.xyz/en/products](https://buyaws.xyz/en/products) · **API Troubleshooting:** [api-quota-troubleshooting.md](api-quota-troubleshooting.md)
