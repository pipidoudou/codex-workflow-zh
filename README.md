# Codex 中文实战工作流与排错清单（codex-workflow-zh）

面向中文开发者的 OpenAI Codex（Desktop / CLI / IDE 扩展）实用工作流笔记、省额度任务拆分模板与高频报错速查表。

> 仓库定位：整理日常开发中最容易踩坑的真实问题与可复用清单，不堆概念、不搬运整篇官方文档。

> **完整中文排错与订阅指南（持续更新）**  
> - [Codex 选档指南：Plus / Pro100 / Pro200 额度实测对比](https://china-models.com/tutorials/codex-plus-or-pro?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_readme_top_tier_v1)
> - [Codex 额度不够用怎么办？查用量与减少返工清单](https://china-models.com/tutorials/codex-task-budget?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_readme_top_budget_v1)
> - [Codex 订阅与额度开通指南（国内可用路径与报销发票说明）](https://china-models.com/tutorials/codex-subscription-recharge-guide?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_readme_top_sub_v1)
> - [ChatGPT / Codex 套餐价格与自助开通入口（Steadflow）](https://china-models.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_readme_top_pricing_v1)

---

## 目录

- [一、快速自检：先确认入口与额度归属](#一快速自检先确认入口与额度归属)
- [二、减少返工、省额度的 4 个实战习惯](#二减少返工省额度的-4-个实战习惯)
- [三、高频报错速查表](#三高频报错速查表)
- [四、仓库文档导航](#四仓库文档导航)
- [五、延伸中文排错文档](#五延伸中文排错文档)

---

## 一、快速自检：先确认入口与额度归属

1. **Codex 是否需要单独买？**
   不需要。Codex 包含在 ChatGPT 订阅内（Free / Go / Plus / Pro 均包含；Codex Cloud 云端任务面向符合条件的 Plus 及以上档位）。
2. **哪些用量是共用的？**
   - Codex 与 ChatGPT Work 共用同一份订阅额度；
   - 本地 CLI / IDE 扩展消息与云端任务共用同一份用量上限。
3. **怎么看实时余量（别靠猜条数）？**
   - **Web / Desktop**：打开 `Settings` → 用量面板，查看具体耗尽项与重置时间；
   - **Codex CLI**：在当前活跃会话中输入 `/status` 查看实时状态与余量。

---

## 二、减少返工、省额度的 4 个实战习惯

1. **先 Plan 再改代码**：让 Codex 先只读 3–5 个核心文件输出改动计划，确认方向无误再动手，避免大范围返工。
2. **一任务一会话**：每个独立 Bug 或小 Feature 验收通过后立刻开新会话，避免超长历史日志持续吃掉每轮上下文。
3. **只贴关键报错段**：不要整屏粘贴 `npm install` 进度或几百行无关堆栈，只给最后 20 行核心报错 + 文件行号。
4. **给明确的可执行验收命令**：例如指定“改完后执行 `pnpm test src/utils/foo.test.ts` 并确认全部通过”，显著降低来回拉扯轮次。

详细可复制的 Prompt 模板见：[docs/task-prompt-checklist.md](./docs/task-prompt-checklist.md)。

---

## 三、高频报错速查表

| 报错 / 现象 | 常见根因 | 第一步怎么做 |
|---|---|---|
| `Your card has been declined` / `Payment not approved` | 发卡地/卡段限制、账单地址不匹配、或支付 IP 触发 Stripe 风控 | 暂停连续重试（冷却 12–24h），核对发卡地、3DS 开关与单笔限额 |
| `Device limit reached` / `此支付卡或设备关联的订阅过多` | 设备或支付卡关联过多个人付费账号（常见于拼车/共享卡/频繁切号） | 换回该设备获准使用的主号；**买 Credits / 等重置 / 退出登录均无法解除** |
| 频繁撞 5 小时用量上限 | 大任务上下文过长、反复重跑，或重度开发超出 Plus 窗口 | 用 `/status` 查余量、按单任务拆分会话；若无返工仍频繁受阻再评估 Pro |
| 上下文窗口已满 | 单会话积累过多文件内容与终端输出 | 总结当前进度后开启新会话，只带入必要文件路径与约束 |

完整排查步骤见：[docs/error-troubleshooting.md](./docs/error-troubleshooting.md)。

---

## 四、仓库文档导航

- [docs/error-troubleshooting.md](./docs/error-troubleshooting.md) — 支付、设备限制、额度上限与上下文报错分步排查
- [docs/task-prompt-checklist.md](./docs/task-prompt-checklist.md) — 修 Bug / 重构 / 补单测的高效 Prompt 模板

---

## 五、延伸中文排错文档

如需更完整的中文说明与订阅档位对比，可参考以下持续维护的中文指南：

- [用 Codex 该开 Plus 还是 Pro（用量面板选档指南）](https://china-models.com/tutorials/codex-plus-or-pro?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_readme_bot_tier_v1)
- [ChatGPT 付款被拒（Payment not approved）原因与解决路径](https://china-models.com/tutorials/gpt-payment-not-approved?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_readme_bot_pay_v1)
- [ChatGPT 提示「已达到设备使用上限」怎么处理](https://china-models.com/tutorials/chatgpt-device-limit-reached?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_readme_bot_device_v1)
- [ChatGPT Plus / Pro 个人账号订阅与报销发票说明](https://china-models.com/tutorials/chatgpt-invoice-guide?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_readme_bot_invoice_v1)
