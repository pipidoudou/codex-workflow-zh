# ChatGPT 官方桌面端（Chat / Work / Codex）中文排错、省额度与选档速查

面向中文桌面办公用户与创作者/开发者的 **OpenAI 统一 ChatGPT 官方桌面客户端（Chat · Work · Codex 三合一）** 实战避坑清单：覆盖桌面端安装与重连排错、共享额度池省流习惯、高频报错速查与个人订阅选档对比。

> **首屏速查导航（持续更新）**  
> - 🧰 **[在线免费工具箱：ChatGPT 桌面端本地离线额度体检、日志瘦身与 `AGENTS.md` / `config.toml` 生成器（GitHub Pages）](https://pipidoudou.github.io/codex-workflow-zh/)**
> - 🖥️ [ChatGPT 官方桌面端下载安装、重连卡死与 Work/Codex 模式排错](https://china-models.com/tutorials/chatgpt-desktop-app?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_readme_top_desktop_v2)
> - 📊 [Chat / Work / Codex 共享额度池省流技巧与 5 小时上限自检](https://china-models.com/tutorials/chatgpt-plus-usage-limit?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_readme_top_usage_v2)
> - ⚖️ [Plus vs Pro100 / Pro200 额度实测对比与按周选档指南](https://china-models.com/tutorials/codex-plus-or-pro?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_readme_top_tier_v2)
> - 🛡️ [国内本人原账号升级 / 续费服务说明（不拼车、免密码、可开发票）](https://china-models.com/services/subscription-recharge?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_readme_top_service_v2)
> - 💳 [ChatGPT Plus / Pro 实时套餐价格表与自助开通入口（Steadflow）](https://china-models.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_readme_top_pricing_v2)

---

## 目录

- [一、统一桌面端快速自检：入口与共享额度池](#一统一桌面端快速自检入口与共享额度池)
- [二、桌面端与订阅高频报错速查表](#二桌面端与订阅高频报错速查表)
- [三、减少返工、省额度的 4 个图形界面习惯](#三减少返工省额度的-4-个图形界面习惯)
- [四、仓库文档导航](#四仓库文档导航)
- [五、延伸中文排错与开通指南](#五延伸中文排错与开通指南)

---

## 一、统一桌面端快速自检：入口与共享额度池

1. **ChatGPT 和 Codex 现在是什么关系？需要单独买吗？**
   - 不需要单独购买。OpenAI 已将日常对话与原 Codex 工作流合并进统一的 **ChatGPT 官方桌面客户端**，同一窗口内提供 **Chat（日常问答）**、**Work（文档与桌面应用协作）**、**Codex（多文件自动化与项目任务）** 模式。
   - Codex 包含在同一个 ChatGPT 账号订阅内（Plus / Pro100 / Pro200 均直接可用）。
2. **为什么平时没怎么写代码，额度也很快见底？**
   - **Chat、Work 与 Codex 共用同一份订阅额度池**（5 小时滚动窗口 + 周额度上限）。
   - 在 Work 模式持续关联长文档，或在单个超长对话里连续追问几十轮，都会加速消耗共享额度池。
3. **怎么看真实剩余额度与重置时间（别靠猜条数）？**
   - **桌面客户端 / 网页端（推荐）**：点击左下角头像 → `Settings（设置）` → `Usage（用量）`，直接查看当前进度条与精确重置时间；
   - **开发者 IDE / CLI（可选）**：在活跃会话中输入 `/status` 查看当前配额状态。

---

## 二、桌面端与订阅高频报错速查表

| 常见现象 / 报错提示 | 核心根因 | 第一步正确做法 |
|---|---|---|
| 桌面端一直转圈 `Reconnecting...` 或打开白屏 | 系统代理规则冲突、旧版缓存卡死，或同时装了新版与 `ChatGPT Classic` 混用 | 先用浏览器无痕窗口验证网页端是否正常；正常则完全退出客户端重开并核对代理绕行，注意**卸载应用不会取消订阅** |
| `Work` / `Codex` 发送按钮灰显、选不中本地窗口 | 未授予辅助功能/屏幕录制或文件夹权限，或本机残留旧 `OPENAI_API_KEY` 环境变量覆盖了订阅登录态 | 在系统设置补齐桌面端权限；若曾配置过第三方 API 环境变量，清理后重启桌面客户端并用本人账号重登 |
| 回答突然变短变水 / 提示达到 5 小时用量上限 | 5 小时滚动窗口耗尽被自动切至轻量档，或单会话历史过长导致每轮重复计费 | 先看 `Settings → Usage` 进度条确认重置时间；按「一任务一会话」拆分，无返工仍天天卡壳再评估升 Pro |
| 提示「上下文窗口已满」或「对话记忆已满」 | **当前单轮对话**空间已满（与账号长期「已保存记忆」不是同一件事） | **不要去删已保存记忆（无效）**；让当前对话生成 10 行交接摘要，免费新建独立对话继续 |
| `Payment not approved` / `Your card has been declined` | 发卡行卡段（BIN）限制、账单地址与支付 IP 不匹配触发 Stripe 风控 | 连续失败后立即停手冷却 12–24 小时；无海外卡优先走本人原账号合规代充，避免买成品共享号 |
| `Device limit reached` / 「此支付卡或设备关联的订阅过多」 | 同一张卡或同一台设备关联了过多个人付费账号（常见于拼车合租、共享代刷卡） | 切回本人独享主号使用；**买 Credits、等重置或退出重登均无法解除**该风控限制 |

完整分步排查说明见：[docs/error-troubleshooting.md](./docs/error-troubleshooting.md)。

---

## 三、减少返工、省额度的 4 个图形界面习惯

1. **先列大纲/方案再执行**：处理长报告、改表格或多文件任务前，先让桌面端用 5 行列出修改计划，确认方向无误再正式生成，省去整轮推翻重来。
2. **一件事一个新窗口**：每完成一篇文档或一个独立子任务就点 `New chat` 开新对话，避免带着几万字历史上下文反复刷额度。
3. **只贴关键片段，不塞整包废料**：上传资料或报错日志时只截最核心的一页或最后 20 行关键提示，回复更准且额度消耗直降。
4. **长任务用「10 行交接卡」无损续聊**：当单次对话变慢或提示空间将满时，先生成阶段小结复制到新对话，既不断思路也不必删账号记忆。

可直接复制的交接与任务指令模板见：[docs/task-prompt-checklist.md](./docs/task-prompt-checklist.md)。

---

## 四、仓库文档导航

- [docs/error-troubleshooting.md](./docs/error-troubleshooting.md) — 桌面端重连/灰显、支付拒付、设备上限、上下文已满与 5 小时限额分步排查
- [docs/task-prompt-checklist.md](./docs/task-prompt-checklist.md) — 省额度任务拆解与跨会话无损交接指令模板

---

## 五、延伸中文排错与开通指南

如需查看完整图文排查步骤、套餐档位对比或办理本人账号开通/续费，可访问以下持续维护的中文指南：

- [ChatGPT 官方桌面端安装与新版 / Classic 区别说明](https://china-models.com/tutorials/chatgpt-desktop-app?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_readme_bot_desktop_v2)
- [ChatGPT 回答质量突然下降？3 步排查真降级与额度切换](https://china-models.com/tutorials/gpt-degradation-detection?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_readme_bot_degrade_v2)
- [ChatGPT 提示「上下文窗口已满」免删记忆 3 步无损续聊](https://china-models.com/tutorials/chatgpt-context-window-full?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_readme_bot_context_v2)
- [ChatGPT 付款被拒（Payment not approved）原因与稳定解决路径](https://china-models.com/tutorials/gpt-payment-not-approved?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_readme_bot_pay_v2)
- [ChatGPT 提示「已达到设备使用上限」怎么处理](https://china-models.com/tutorials/chatgpt-device-limit-reached?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_readme_bot_device_v2)
- [用 ChatGPT / Codex 该开 Plus 还是 Pro（按用量面板选档）](https://china-models.com/tutorials/codex-plus-or-pro?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_readme_bot_tier_v2)
- [ChatGPT Plus / Pro 本人账号代充服务与报销发票说明](https://china-models.com/services/subscription-recharge?utm_source=github&utm_medium=referral&utm_campaign=p1_evergreen_202612&utm_content=github_readme_bot_service_v2)
