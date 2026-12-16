# Codex / ChatGPT 高频报错分步排查清单

---

## 1. 结账提示 `Payment not approved` / `Your card has been declined`

**常见原因**：
- 国内发行的双币/全币种卡（卡 BIN 归属中国大陆）在 Stripe 结账页通过率极低；
- 账单地址与发卡地不一致，或代理 IP 属于高风险共享节点；
- Pro 档位（$100 / $200）超出卡片默认单笔外币限额，或 3DS 验证弹窗被拦截；
- 短时间内连续点“重试”触发 Stripe 临时锁定。

**建议排查顺序**：
1. 连续失败 3 次以上先停手冷却 12–24 小时；
2. 确认银行 App 已开境外无卡支付及足够单笔额度；
3. 若无海外实体卡，优先评估 Apple App Store 内购或合规的本人原账号订阅方案（切忌购买来路不明的共享号/成品号）。

详细对比：[ChatGPT 付款被拒原因与解决路径](https://china-models.com/tutorials/gpt-payment-not-approved)。

---

## 2. 登录或结账提示 `Device limit reached` / 「此支付卡或设备关联的订阅过多」

**核心边界**：
- 这是 OpenAI 的**支付卡与设备安全限制**，**不是**银行拒付，也**不是**套餐用量用完；
- 购买 Credits、等待用量重置、或单纯退出当前账号，都**无法**解除该限制；
- 适用于 Go、Plus、Pro 100 / 200 / 500 个人付费档位。

**处理建议**：
1. 优先切回该设备原本获准使用的个人主号；
2. 仅在确认不再保留订阅时再选择「取消订阅并退款」（网页/Google Play 渠道会立即终止付费权限；Apple 渠道需在 Apple 端操作）；
3. 若确属误判，准备完整报错截图、账号邮箱、订阅 ID（如有）及扣款收据联系官方支持（切勿提交密码、验证码或完整卡号）。

详细步骤：[ChatGPT 已达到设备使用上限怎么处理](https://china-models.com/tutorials/chatgpt-device-limit-reached)。

---

## 3. Plus 用 Codex 经常撞 5 小时上限

**先做两件事，再决定要不要升 Pro**：
1. 在 CLI 中运行 `/status` 或在网页端 `Settings` → 用量面板确认耗尽项与重置时间；
2. 连续记录一周每次撞上限的场景：
   - 如果是“返工重跑 / 超长单会话”导致的，先按 [任务 Prompt 模板](./task-prompt-checklist.md) 拆小任务；
   - 如果工作流已稳定且每天连续编码都会被 5 小时窗口打断，再考虑无 5 小时窗口限制的 Pro 档位（详见 [用 Codex 该开 Plus 还是 Pro](https://china-models.com/tutorials/codex-plus-or-pro)）。
