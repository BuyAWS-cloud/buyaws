# Azure AI 1M TPM（Microsoft Foundry）配额与报错排查指南

> 来源：[https://buyaws.xyz/blog/azure-foundry-quota-guide](https://buyaws.xyz/blog/azure-foundry-quota-guide)（原始发布日期：2026-12-01）
> 说明：本文件为纯技术配额说明与排查版，聚焦 TPM 概念、部署类型、成本控制与常见报错；实际参数以 Microsoft Azure 官方最新文档为准。

## 一、理解 1M TPM 与部署类型差异

**1M TPM = 每分钟 100 万 Token（输入与输出合计）**，不同于每秒/每分钟请求并发数；各模型对应的 RPM 通常按微软官方规则随 TPM 配额比例联动。

| 维度 | Global Standard（全局标准） | Standard（单区标准） | 选型参考 |
|---|---|---|---|
| **配额余量** | 通常额度较高，更易分配高 TPM | 受单个区域数据中心容量约束 | 长上下文、高吞吐业务优先关注 Global Standard |
| **数据驻留** | 推理路由可在全球节点调度 | 固定在所选 Azure 区域内处理 | 有明确数据驻留要求时优先选择 Standard |
| **限流与核算** | 独立配额池，按部署与 Token 计费 | 独立区域配额池 | 核验时同时确认模型版本与部署类型 |

## 二、Microsoft Foundry 核心规则

1. **配额按「订阅 + 模型 + 部署类型」绑定**：不同模型和部署类型在 Microsoft Foundry 的 Quota 页面各自计算可用额度，使用前需逐项核对。
2. **调用使用 `Deployment Name`**：请求接口时传入的是在 Deployments 中创建的自定义部署名称（非通用模型名），并需匹配正确的 `api-version`。
3. **默认内容安全过滤**：Azure AI 默认启用 Content Filter，触发安全策略的请求会返回 `400 content_filter`。

## 三、工程配置与安全最佳实践

1. **核验配额后按需分配**：在 **Microsoft Foundry → Management / Quota** 核对目标模型与部署类型可用额度；多业务共用订阅时，拆分为多个 Deployment 分别限额，防止单一测试脚本挤占全部吞吐。
2. **做好重试与成本告警**：客户端遵循响应头 `Retry-After` 执行退避重试，并在 **Azure Cost Management** 配置预算阈值告警。
3. **密钥托管与网关鉴权**：API Key 统一通过环境变量管理；接入 LiteLLM、One-API 等中转服务时启用访问密码与单 Key 限额，防止泄露后被异常消耗。
4. **业务数据外置与合规使用**：提示词、调用日志与配置均保存在自有后端；严格遵守微软服务条款与可接受使用政策，避免高频触发滥用监测（Abuse Monitoring）。

## 四、常见报错与排查处理

| 报错信息 | 常见原因 | 处理建议 |
|---|---|---|
| `429 TooManyRequests` | 单分钟 Token 或请求数超过当前 Deployment 上限 | 检查对应 Deployment 的 TPM 分配是否过低，控制突发长上下文并发，并按响应头 `Retry-After` 实现退避重试 |
| `404 DeploymentNotFound` | 传入了通用模型名，或 Endpoint 区域与 `api-version` 不一致 | 核对 Deployments 中的自定义 `Deployment Name`、Endpoint 地址与接口版本号 |
| `400 content_filter` | 输入或输出触发 Azure 默认内容安全过滤 | 检查 Prompt 是否包含违规或触发安全策略的内容 |

---

**相关商品页：** [Azure AI 1M TPM 大模型接口账号](https://buyaws.xyz/products/azure-ai-1m-tpm)
