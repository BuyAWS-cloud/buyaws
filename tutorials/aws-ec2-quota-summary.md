# AWS EC2 配额核对与隐性计费排查指南

> 来源：[https://buyaws.xyz/blog/aws-quota-and-api-guide](https://buyaws.xyz/blog/aws-quota-and-api-guide)（原始发布日期：2026-11-30）
> 说明：本文件聚焦 EC2 配额机制、实例族差异与常见计费核对要点；具体配额与价格以 AWS 控制台及官方文档为准。

## 一、如何正确核对 EC2 配额

1. **查看路径**：在 AWS 控制台进入目标区域 → **Service Quotas → AWS services → Amazon Elastic Compute Cloud (Amazon EC2)**。
2. **区分 On-Demand 与 Spot**：`Running On-Demand Standard (A, C, D, H, I, M, R, T, Z) instances` 与 Spot 实例配额分开计算，且**按区域独立核算**。
3. **配额 ≠ 可用区现货**：拥有 vCPU 配额不代表每个可用区（AZ）在所有时刻都有目标机型库存；遇 `InsufficientInstanceCapacity` 时可尝试切换同区域其他可用区或相近实例族。
4. **EC2 与 Lightsail 独立**：Amazon Lightsail 使用独立配额体系，不占用 EC2 vCPU 配额。
5. **GPU 配额单独管理**：`G` / `VT`、`P` 等 GPU 实例族需单独查看对应配额项，常规 Standard 配额不包含 GPU。

## 二、常见隐性计费项核对清单

| 资源项 | 常见计费触发点 | 清理 / 控制建议 |
|---|---|---|
| **公网 IPv4 地址** | 所有使用公网 IPv4 的资源通常按小时计费（含部分运行中或关联资源） | 不再需要公网访问的实例改用私网或及时释放闲置 IP |
| **弹性 IP（Elastic IP）** | 未绑定到运行中实例的闲置 EIP 仍会计费 | 定期在 EC2 → Elastic IPs 检查并释放未关联地址 |
| **EBS 卷与快照** | 停止（Stop）实例后，挂载的 EBS 卷与历史快照**仍继续计费** | 确认无数据保留需求后再终结实例并清理孤儿卷/快照 |
| **NAT Gateway** | 按小时 + 处理流量双项计费 | 测试环境避免常驻多可用区 NAT Gateway |
| **跨可用区（AZ）流量** | 同一区域内跨 AZ 内网数据传输可能产生双向流量费 | 尽量将紧密耦合服务部署在同一 AZ 或核算流量成本 |

## 三、预算告警与资源清理习惯

- 启动资源前先在 **AWS Budgets** 设置月度成本预算与 80% / 100% 邮件告警。
- 按项目给实例、卷、快照统一打 Tag，便于按月复盘成本与批量清理。
- 严格遵守 AWS 服务条款与可接受使用政策（AUP），仅用于合法合规的开发与业务部署。

---

**相关商品页：** [AWS EC2 8 vCPU](https://buyaws.xyz/products/aws-ec2-8v) · [AWS EC2 32 vCPU](https://buyaws.xyz/products/aws-ec2-32v)
