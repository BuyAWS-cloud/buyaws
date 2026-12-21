# AWS Bedrock 选型、IAM 权限与报错排查指南

> 来源：[https://buyaws.xyz/guides/aws-bedrock-guide](https://buyaws.xyz/guides/aws-bedrock-guide)（原始发布日期：2026-11-30）
> 说明：本文件为纯技术参考与排查版，聚焦配额概念、权限配置、预算告警与常见报错处理；具体规则以 AWS 官方最新文档为准。

## 一、核心规格区分（RPM 与 TPM）

Amazon Bedrock 的调用限流按 **区域 + 单个模型** 独立计算，核心关注两个指标：**RPM（每分钟请求数）** 与 **TPM（每分钟 Token 数）**。

| 常见档位 | 适用场景 | 选型提示 |
|---|---|---|
| **10 RPM** | 个人脚本、Demo 联调、低频对话 | 并发超过 10 次/分钟会返回 `ThrottlingException` |
| **50 RPM** | 小团队日常、Agent 工作流、中频 API 后端 | 常规中频业务均衡选择 |
| **10,000 RPM** | 高并发商业化 SaaS、批量推理流水线 | 建议配套完善的预算告警与限流熔断策略 |

## 二、访问权限与模型开通机制

1. **无服务器模型自动订阅**：AWS Bedrock 中多数无服务器模型支持在首次通过控制台或 SDK 调用时自动完成 AWS Marketplace 订阅，生效通常需要约 2–15 分钟。最初几分钟内出现短暂 `AccessDeniedException` 属于正常初始化过程。
2. **自定义 IAM 必备权限**：若使用自定义 IAM Role/User 发起首次调用，除 `bedrock:InvokeModel` 外，通常还需要附带以下权限，否则自动订阅会失败：
   - `aws-marketplace:Subscribe`
   - `aws-marketplace:Unsubscribe`
   - `aws-marketplace:ViewSubscriptions`
3. **Anthropic Claude 用途表（FTU Form）**：调用 Claude 模型前仍需在 Bedrock 控制台或通过 `PutUseCaseForModelAccess` API 提交一次首次使用用途说明。审批期间可先用当前区域已开放的其他模型验证业务链路。
4. **多会话登录选择提示**：若通过 Builder ID 登录控制台时出现多个会话卡片，请核对并选择具备完整管理权限的会话（`Team Management Account` / `AccountFullAccessRole`），避免误入受限子会话导致权限报错。

## 三、工程部署与安全最佳实践

1. **使用最小权限凭证**：日常业务调用优先创建 Bedrock 专用 API Key 或最小权限 IAM Access Key，避免直接使用 Root 凭证。
2. **密钥托管与网关鉴权**：所有 API Key / Access Key 统一存入环境变量或密钥管理服务，严禁提交到公开代码仓库；若使用 LiteLLM、One-API 等中转网关，必须开启强鉴权并限制访问来源。
3. **集中单区调用**：将 SDK 的 `region_name` 固定在目标可用区域，关闭客户端中不必要的全球多区域轮询探测。
4. **配置 AWS Budgets 告警**：在上线调用前为账单设置预算阈值与异常成本通知，防止 Agent 循环或异常并发带来高额费用。
5. **配置与日志外置**：提示词模板、网关配置及调用日志统一保存在自有系统中，以便灵活切换备份方案与审计排查。
6. **遵守使用政策**：遵循 AWS 服务条款及各模型提供商的可接受使用政策（AUP），避免触发内容安全护栏或滥用封禁。

## 四、常见报错与排查方法

| 报错信息 | 常见原因 | 排查与处理建议 |
|---|---|---|
| `UnauthorizedOperation` / 权限不足 | 误选受限子会话或使用权限不足的 Key | 确认进入 `Team Management Account (AccountFullAccessRole)` 后，重新核对或创建具备最小必要权限的 IAM Key / Bedrock API Key |
| `AccessDeniedException` | 缺少 Marketplace 权限、刚触发自动订阅或未提交 FTU 表 | 检查 IAM 策略是否含 `aws-marketplace:Subscribe` 相关三项；等待 2–15 分钟后重试；调用 Claude 时确认已提交用途表 |
| `ThrottlingException`（HTTP 429） | 触发当前区域/模型的 RPM 或 TPM 限流 | 在代码中实现带抖动的指数退避重试（Exponential Backoff），或评估升级至更高配额档位 |
| `ValidationException` | 区域不匹配或模型 ID 格式不正确 | 检查 SDK `region_name` 是否正确，并确认目标模型是否需要填写跨区推理配置文件 ID（如 `us.anthropic...` / `eu.anthropic...`） |

---

**相关商品页：** [AWS Bedrock 10/50 RPM](https://buyaws.xyz/products/aws-bedrock-api) · [AWS 高配额企业版](https://buyaws.xyz/products/aws-enterprise-bedrock)
