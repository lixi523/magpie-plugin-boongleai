# Changelog

## Unreleased

本节汇总尚未发布的改动。

### Changed

- 站点从 Xingchi（xingchiapi.com）换成 WindFlow（boongle-ai.bond）：默认网关改为 `https://boongle-ai.bond/v1`，供应商 id 改为 `windflow`，状态文件与浏览器 profile 改为 `windflow-*`，环境变量改为 `WINDFLOW_*`。旧账号缓存不继承，需要重新登录。
- 移除转盘抽奖与开盲盒（新站点没有这些接口，`/api/v1/lottery` 返回 404），签到不再触发抽奖。
- 签到改用新面板的 `{ checked_in, amount }` 契约，账号卡片另增「面板余额」（`/user/profile` 的 `balance`）取代原来的专属额度窗口。
- 文档：README 里带日期的实测记录（UA 白名单与拉黑、轮次上限、模型规格）来自原站点，未在新站逐项复测，已在开头标注；issue 链接指向原仓库。
- 图标改为自动读取自带的 `icon.svg`：插件加载时转成 data URI 写进 `auth.icon`（供应商行、用量卡片），`package.json` 的 `magpie.icon` 由指向推测仓库的 raw 地址换成同一份内容的 data URI 快照，不再依赖网络。
- 新增插件选项 `iconSource` 选择图标来源：留空用自带的 `icon.svg`，`"site"` 用站点当前 logo（面板 `/api/v1/settings/public` 的 `site_logo`，空则 `/logo.svg`，连不上时退回自带），也可填 `https://…` 或 `data:image/…`；只影响 `auth.icon`，插件列表的 `magpie.icon` 仍是静态快照。

### Fixed

- 区分直连WindFlow与经 Magpie 转换的 Chat 请求，补充 `chat_completions_disabled` 的排障步骤（#19）。
- 所有 `gpt-*` 与 `codex-*` 模型的 Responses 请求和工具能力探测统一使用当前 Codex CLI 身份，优先保留入站 Codex UA，没有 Codex UA 时回退到 `codex_cli_rs/0.178.0`。JSON 和 SSE 客户端拒绝共用文案识别，明确禁止无头批处理时不冒充其他客户端重试；被包装成 503 的未分组 key、专属余额不足和模型不可用错误不再触发瞬时故障恢复。
- 归档边界的对齐粒度从 5 条改成 15 条（新增 `repackQuantum` 选项，默认 15，上限为预算的 1/4）。真实 Claude Code 每轮约新增 3 个模型条目，5 条粒度下对齐点 1~2 轮就会被跨过，归档仍几乎每轮变化；实测 12 轮（每轮 +3 条）不同归档数从 12 降到 5。
- 归档不再每轮变化：模型预算的归档边界按 5 条对齐，连续 5 轮落在同一位置、归档字节完全相同（220→224 轮实测归档长度固定 17748 字符），只在跨过对齐位置时整体前移；重复的「当前请求」从归档之前移到归档与附件之后，不再让这条每轮必变的文本把上游前缀缓存在第二段就打断（issue #16）。
- 历史打包只在真正达到轮次上限时才做：此前提前 5 个位置就打包，此后每轮都重新打包，`input` 开头每轮变化导致上游前缀缓存永久失效（issue #11 / #16）。打包后保留 95 条原生调用，到下一次触顶前前缀保持不变。
- 默认 UA 从 `opencode/2.4.5` 提到 `opencode/2.5.0`：上游 2026-12-14 起拉黑这条固定 UA，白名单和版本号都满足仍回 403「仅支持最新交互式官方编程客户端」，导致所有走默认 UA 的模型请求失败；同一请求只换 `opencode/2.5.0`、`deepseek-harness/0.4.4` 或 `Cursor/1.0.3` 即返回 200。
- Responses 历史封装只排除已归档顶层 reasoning 的 `encrypted_content`，减少失去协议用途的密文文本输入；可见摘要、其他字段、用户及工具原文保持完整，近期原生推理密文与工具依赖保持不变。
- 两种旧归档格式在预算未知、轮数以内及再次封装时均能清理旧密文，保留重复请求段、附件编号与容器元数据；输入对象及本地会话保持不变。
- API key 自动 provisioning 和真实工具能力探测默认关闭；探测缓存持久化，跳过专属余额和高倍率分组。
- 无桌面浏览器时提供网页令牌登录指引；签到失败只报错，不做额外重试。

### Compatibility

- 历史归档修复无需迁移；`historyPacking: false` 仍保持全部历史原样。新增的 key provisioning 与能力探测选项默认关闭。
- 封装仍受模型上下文容量约束；本修复处理归档密文带来的额外文本占用。

### Tests

- 新增 24 项单元及 loader 回归和 1 项探针离线契约，覆盖 JSON/SSE、字符串/二进制请求、限轮重试、缓存预封装、旧格式清理、附件、幂等及业务字段保护。
- 新增显式启用、有调用预算的合成真实接口探针 `probes/history-reasoning.mjs`，使用方法见 README。
