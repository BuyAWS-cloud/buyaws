# BuyAWS

[中文](README.md) | English

**BuyAWS** is a bilingual (Chinese / English) self-service storefront for overseas cloud accounts and developer digital products, supporting CNY and USDT settlement.

This repository curates official BuyAWS links, product category indexes, multi-cloud technical selection guides, and API/quota/billing troubleshooting references.

---

## Official Links

| Resource | URL | Notes |
|---|---|---|
| **Storefront (EN)** | [https://buyaws.xyz/en](https://buyaws.xyz/en) | Bilingual storefront with CNY & USDT checkout |
| **Full Product Catalog** | [https://buyaws.xyz/en/products](https://buyaws.xyz/en/products) | Live availability, options, and current pricing |
| **Pre-Purchase Notice** | [https://buyaws.xyz/en/blog/store-notice](https://buyaws.xyz/en/blog/store-notice) | Delivery, first-login warranty, refund rules & guidelines |
| **Restock Channel** | [https://t.me/buyawschannel](https://t.me/buyawschannel) | Real-time restock updates (`@buyawschannel`) |
| **Stock Alert Bot** | [https://t.me/BuyAWSShopBot](https://t.me/BuyAWSShopBot) | Subscribe to alerts for out-of-stock items (`@BuyAWSShopBot`) |
| **Community Group** | [https://t.me/buyaws](https://t.me/buyaws) | User discussion and feedback (`@buyaws`) |
| **Support** | [https://t.me/tobuyaws](https://t.me/tobuyaws) | Pre-sales inquiries & warranty support (`@tobuyaws`) |

---

## Core Product Catalog

> **Real-time pricing, specifications, and stock status are always subject to the live product pages.**

### 1. [AWS Series](https://buyaws.xyz/en/categories/aws)

| Product | Typical Use Case | Link |
|---|---|---|
| **AWS EC2 8 vCPU** | Standard compute workloads and testing | [View Product](https://buyaws.xyz/en/products/aws-ec2-8v) |
| **AWS EC2 32 vCPU** | Higher-quota compute and multi-instance testing | [View Product](https://buyaws.xyz/en/products/aws-ec2-32v) |
| **AWS Bedrock 10/50 RPM** | LLM API integration and prototyping | [View Product](https://buyaws.xyz/en/products/aws-bedrock-api) |
| **AWS High EC2 / Bedrock Enterprise** | Higher-concurrency inference and compute workloads | [View Product](https://buyaws.xyz/en/products/aws-enterprise-bedrock) |
| **AWS SES 50K** | Production transactional and compliant email sending | [View Product](https://buyaws.xyz/en/products/aws-ses-50k) |

### 2. [Major Public Clouds](https://buyaws.xyz/en/categories/public-cloud)

| Product | Notes | Link |
|---|---|---|
| **Oracle Cloud** | Selectable Home Region & configurations per live page | [View Product](https://buyaws.xyz/en/products/oracle-cloud-payg) |
| **Microsoft Azure $200 Trial** | Short-term evaluation and testing | [View Product](https://buyaws.xyz/en/products/azure-trial-200) |
| **Microsoft Azure PAYG** | Pay-as-you-go cloud deployment | [View Product](https://buyaws.xyz/en/products/azure-payg) |
| **Azure AI 1M TPM** | High-throughput model deployment and API calls | [View Product](https://buyaws.xyz/en/products/azure-ai-1m-tpm) |
| **Google Cloud $300** | General cloud evaluation and deployment | [View Product](https://buyaws.xyz/en/products/google-cloud-trial-300) |

### 3. [Cloud VPS & European Providers](https://buyaws.xyz/en/categories/cloud-vps)

| Product | Typical Use Case | Link |
|---|---|---|
| **DigitalOcean (3/10 Droplets)** | Lightweight apps, web hosting, and testing | [View Product](https://buyaws.xyz/en/products/digitalocean-droplets) |
| **Akamai Linode** | General-purpose cloud instances and web hosting | [View Product](https://buyaws.xyz/en/products/linode-cloud-account) |
| **Vultr ($250 / $300 Promo)** | Multi-region short-term deployments and testing | [View Product](https://buyaws.xyz/en/products/vultr-promo-credit) |
| **Hetzner Verified** | European workloads and higher outbound traffic needs | [View Product](https://buyaws.xyz/en/products/hetzner-verified-account) |
| **OVHcloud $200** | European multi-instance testing | [View Product](https://buyaws.xyz/en/products/ovh-cloud-trial-200) |
| **Scaleway** | European lightweight and container workloads | [View Product](https://buyaws.xyz/en/products/scaleway-cloud-account) |
| **UpCloud** | European compute testing | [View Product](https://buyaws.xyz/en/products/upcloud-cloud-account-291) |

### 4. [Developer & Digital Essentials](https://buyaws.xyz/en/categories/accounts)

- **Developer Platforms**: [GitHub Aged Account](https://buyaws.xyz/en/products/github-aged-account) · [Cloudflare 5-Year Account](https://buyaws.xyz/en/products/cloudflare-aged-account) · [Discord Aged Account](https://buyaws.xyz/en/products/discord-aged-account)
- **Email**: [Google Gmail](https://buyaws.xyz/en/products/gmail-clean-account) · [Microsoft Outlook](https://buyaws.xyz/en/products/outlook-clean-email)
- **Additional Tools**: [Perplexity Pro](https://buyaws.xyz/en/products/perplexity-pro-account) · [Windows 11 Pro / Office LTSC 2024 Keys](https://buyaws.xyz/en/products/windows-office-license) · [Telegram Account](https://buyaws.xyz/en/products/telegram-usa-account) · [Telegram Premium](https://buyaws.xyz/en/products/telegram-premium-sub) · [US Apple ID](https://buyaws.xyz/en/products/us-apple-id-account)

---

## Technical Documentation

### English Guides (`tutorials/en/`)

| Document | Overview | Audience |
|---|---|---|
| [cloud-selection-guide.md](tutorials/en/cloud-selection-guide.md) | Multi-cloud selection quick reference (AWS, Azure, GCP, Oracle, VPS) | Developers & teams |
| [api-quota-troubleshooting.md](tutorials/en/api-quota-troubleshooting.md) | IAM, DNS, quota, and 429/404/400 troubleshooting for Bedrock, SES & Foundry | Backend & DevOps engineers |

### Chinese Guides (`tutorials/`)

- [cloud-selection-guide.md](tutorials/cloud-selection-guide.md) — 多云 1 分钟选型速查
- [aws-bedrock-guide.md](tutorials/aws-bedrock-guide.md) — AWS Bedrock 选型、IAM 权限与报错排查
- [aws-ses-production-guide.md](tutorials/aws-ses-production-guide.md) — AWS SES 产区配额、DNS 认证与退信管控
- [azure-foundry-quota-guide.md](tutorials/azure-foundry-quota-guide.md) — Azure AI 1M TPM 与常见报错排查
- [aws-ec2-quota-summary.md](tutorials/aws-ec2-quota-summary.md) — AWS EC2 配额与隐性计费排查
- [azure-gcp-oracle-billing-summary.md](tutorials/azure-gcp-oracle-billing-summary.md) — Azure / GCP / Oracle 计费核对与预算告警
- [vps-selection-summary.md](tutorials/vps-selection-summary.md) — 六家轻量/欧洲云主机选型与账单要点
- [account-security-note.md](tutorials/account-security-note.md) — 多平台账号与密钥安全基础清单
- [residential-proxy-overview.md](tutorials/residential-proxy-overview.md) — 海外网络与代理服务合规选型要点

---

## Delivery, Warranty & Compliance Summary

Full policies are governed by the [Pre-Purchase Notice](https://buyaws.xyz/en/blog/store-notice) and the order description at checkout:

1. **Delivery & Preorders**: In-stock items marked for automatic delivery are fulfilled automatically upon payment and delivered on the order page and by email. Eligible preorder items follow the storefront preorder rules.
2. **First-Login Warranty**: Only specifications explicitly marked **"30 minutes after actual delivery"** on the product page are covered by the corresponding first-login and initial-spec warranty (starting when credentials become viewable on the order page or designated channel; resending emails or reopening the order does not reset the timer). All other items follow the warranty terms shown at checkout.
3. **Claim Evidence**: For eligible issues within the warranty window (such as invalid initial credentials or specification mismatch), stop repeated attempts and contact Telegram support (`@tobuyaws`) with your order number and full error screenshots. Eligibility timing is determined by the timestamp of your first message.
4. **Replacement & Refund**: Valid claims are prioritized for replacement. If replacement is unavailable, refunds are offered either as store balance equal to the actual amount paid or in USDT (TRC20) under the store's published refund and settlement rules.
5. **Compliance Reminder**: Restrictions or suspensions occurring after normal delivery due to misuse, abuse, or violations of cloud provider/platform Terms of Service or Acceptable Use Policies are excluded from warranty. Use services strictly for lawful, compliant workloads.

---

## Sources & Trademarks

See [SOURCE_LOG.md](SOURCE_LOG.md) for document provenance and trademark notices.
