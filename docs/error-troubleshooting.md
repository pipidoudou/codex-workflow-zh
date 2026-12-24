# ChatGPT 官方桌面端（Chat / Work / Codex）高频报错分步排查清单

---

## 1. 桌面客户端卡 `Reconnecting...`、白屏或 `Work / Codex` 发送键灰显

**常见根因**：
- 系统代理开启了全局/TUN 模式但未对桌面客户端进程正确分流，导致长连接反复握手失败；
- 电脑同时安装了新版 `ChatGPT` 与旧版 `ChatGPT Classic`，快捷栏唤起了未登录或缓存过期的旧窗口；
- `Work` 模式未在 macOS / Windows 系统设置中开启辅助功能或目标目录读写权限；
- 本机曾配置过 `OPENAI_API_KEY` / `OPENAI_BASE_URL` 环境变量，干扰了客户端默认个人订阅登录态。

**建议排查顺序**：
1. 先用浏览器无痕窗口登录 `chatgpt.com` 发送一条短消息，确认账号本身与网络节点正常；
2. 完全退出桌面客户端（macOS 顶部菜单栏一并退出），检查并移除冲突的 `OPENAI_API_KEY` 环境变量后重启应用；
3. 如需重装，请到官方下载页覆盖安装，注意**卸载桌面应用不会自动取消已有 Plus / Pro 订阅**。

详细图文步骤：[ChatGPT 官方桌面端安装与排错指南](https://china-models.com/tutorials/chatgpt-desktop-app?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_doc_desktop_v2)。

---

## 2. 结账提示 `Payment not approved` / `Your card has been declined`

**常见根因**：
- 国内发行的双币/全币种卡（卡 BIN 归属中国大陆）在 Stripe 结账页通过率极低；
- 账单地址与发卡地不一致，或代理 IP 属于高风险共享节点；
- Pro 档位超出卡片默认单笔外币限额，或 3DS 验证弹窗被浏览器拦截；
- 短时间内连续点“重试”触发 Stripe 临时风控锁定。

**建议排查顺序**：
1. 连续失败 3 次以上先停手冷却 12–24 小时，切勿换卡连刷；
2. 确认银行 App 已开启境外无卡支付及足够单笔限额；
3. 若无海外实体卡，优先评估 Apple App Store 内购或合规的**本人原账号升级方案**（切忌购买来路不明的共享号/拼车成品号，极易触发设备风控）。

详细对比与开通路径：[ChatGPT 付款被拒原因与解决路径](https://china-models.com/tutorials/gpt-payment-not-approved?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_doc_pay_v2) ｜ [本人原账号升级与发票服务说明](https://china-models.com/services/subscription-recharge?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_doc_service_v2)。

---

## 3. 登录或使用提示 `Device limit reached` / 「此支付卡或设备关联的订阅过多」

**核心边界**：
- 这是 OpenAI 的**支付卡与设备安全限制**，**不是**银行拒付，也**不是**套餐用量耗尽；
- 购买 Credits、等待 5 小时额度重置、或单纯退出重登，都**无法**解除该限制；
- 常见于多人共用拼车号、代刷黑卡或同一设备频繁切换多个付费个人账号。

**处理建议**：
1. 优先切回该设备原本获准使用的本人独享主号；
2. 仅在确认不再保留订阅时再选择「取消订阅并退款」（网页渠道会立即终止付费权限；Apple 渠道需在 Apple ID 订阅管理中操作）；
3. 若确属本人独享账号误判，准备完整报错截图、账号邮箱、订阅 ID（如有）及扣款凭证联系官方支持（切勿提交密码或完整卡号）。

详细步骤：[ChatGPT 已达到设备使用上限怎么处理](https://china-models.com/tutorials/chatgpt-device-limit-reached?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_doc_device_v2)。

---

## 4. 频繁撞 5 小时用量上限 vs 提示「上下文窗口已满 / 对话记忆已满」

这两类提示极易混淆，处理方式完全不同：

- **情况 A：提示「上下文窗口已满」或「对话记忆已满」（`Context window full` / `Chat memory full`）**
  - 代表**当前这一个对话窗口**塞满了，**删除账号里的「已保存记忆」不会腾出任何空间**；
  - 直接按 [任务与交接模板](./task-prompt-checklist.md) 生成摘要后**免费新建独立对话**即可继续（详见 [上下文窗口已满免删记忆 3 步续聊](https://china-models.com/tutorials/chatgpt-context-window-full?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_doc_context_v2)）。
- **情况 B：Chat / Work / Codex 共享额度池撞 5 小时上限（或回答突然变水降级）**
  - 先打开桌面端 `Settings → Usage` 查看进度条和精确重置时间（详见 [Plus 提示用量上限怎么办](https://china-models.com/tutorials/chatgpt-plus-usage-limit?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_doc_usage_v2)）；
  - 若拆分单任务会话后仍每天在关键工作时段被 5 小时窗口打断，再评估升级更高额度的 Pro100 / Pro200（详见 [Plus 与 Pro 选档实测对比](https://china-models.com/tutorials/codex-plus-or-pro?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_doc_tier_v2) 与 [套餐实时价格页](https://china-models.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_doc_pricing_v2)）。
