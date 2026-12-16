<div align="center">

# GitHub Release Monitor

**部署在 Cloudflare Workers 上的 GitHub Release 监控与通知服务**

监控仓库、网页或下载直链的版本变化，并通过微信、钉钉、Telegram 或自定义 Webhook 通知你。

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/GOldX3Cheng/github-release-monitor)

[![Version](https://img.shields.io/github/v/release/GOldX3Cheng/github-release-monitor?sort=semver)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Runtime: Cloudflare Workers](https://img.shields.io/badge/runtime-Cloudflare%20Workers-F38020.svg)](https://developers.cloudflare.com/workers/)
[![UI: Material Design 3](https://img.shields.io/badge/UI-Material%20Design%203-6750A4.svg)](docs/MD3_DESIGN.md)

</div>

## 项目概览

GitHub Release Monitor 1.7.0 是一个单文件 Cloudflare Worker：运行时代码、页面、样式和客户端脚本都在 `index.js` 中，运行时零依赖，监控数据保存在 Cloudflare D1。

### 核心能力

- **多种来源**：监控 `作者/仓库名` 的最新 Release，也可监控 HTTP(S) 网页和下载直链。
- **可靠调度**：D1 持久化检查进度；批量 CAS 一次预留整批项目，避免重复领取；批内最多 3 路并发，只重叠网络等待，不增加请求总数。
- **失败可恢复**：GitHub 与网页来源支持 ETag 条件请求；限流和临时错误有界重试；更新通知与异常告警发送失败后可在后续检查中补发。
- **受限读取**：网页正文最多读取 1 MB；下载直链只读取 URL 与响应头元数据，不下载完整二进制文件。
- **灵活通知**：支持默认 Webhook、自定义 HTTP 请求、通知模板、免打扰时段和服务端站内通知。
- **便于管理**：支持搜索、筛选、备注、TXT 批量导入和项目列表导出，并区分「无发布」「异常」「失效」等状态。
- **可选配额面板**：配置 Cloudflare 凭据后展示账号用量，指标超过 85% 时告警；不配置不影响版本监控。
- **Material 3 界面**：明暗主题、7 组配色、键盘操作和减弱动效；紧凑屏及粗指针设备的主要触控目标至少 48px。
- **聚合首屏**：`/api/bootstrap` 一次返回首屏数据，高级通知配置按需加载，后台标签页暂停通知轮询。

## 界面

设计采用 Material Design 3 的语义色、形状刻度与空间动效；实现取舍见 [UI 设计说明](docs/MD3_DESIGN.md)。

| 浅色 | 深色 |
| --- | --- |
| ![面板浅色](docs/assets/dashboard-screenshot.png) | ![面板深色](docs/assets/dashboard-dark.png) |

移动端（480px）：

![移动端](docs/assets/dashboard-mobile.png)

可选的 Cloudflare 配额区块：

![配额区块](docs/assets/quota-panel.png)

## 快速开始

### 1. 准备账号与配置

你需要一个 GitHub 账号、一个 Cloudflare 账号，以及一个能接收 HTTP 请求的通知地址。部署时 `API_KEY` 和 `WEBHOOK_URL` 必填；其余变量可稍后配置。

默认 Webhook 使用 POST JSON，正文只有 `title` 和 `content` 两个字段。其他报文格式可在部署后通过面板的「通知渠道（Webhook）」配置。

### 2. 一键部署

点击页面顶部的 **Deploy to Cloudflare**，授权 GitHub，创建或选择 D1 数据库，然后填写配置。D1 绑定名必须保持为 `DB`。

| 变量 | 必填 | 用途 |
| --- | --- | --- |
| `API_KEY` | 是 | 面板与 API 的访问密钥；使用足够长的随机字符串 |
| `WEBHOOK_URL` | 是 | 默认通知地址；使用 POST JSON |
| `WEBHOOK_AUTH_TOKEN` | 否 | 默认通知请求携带的 `Authorization` 头 |
| `GITHUB_TOKEN` | 否 | 提高 GitHub API 限额；访问私有仓库时需要 |
| `CF_API_TOKEN` | 否 | 配额面板专用，需 Account Analytics 读取权限 |
| `CF_ACCOUNT_ID` | 否 | 配额面板专用的 Cloudflare 账号 ID |

不要把真实密钥写入仓库。公开的 `wrangler.toml` 默认 cron 为 `*/5 * * * *`，即每 5 分钟唤醒一次；实际检查节奏由面板设置决定。

### 3. 打开面板并添加项目

访问：

```text
https://<你的Worker域名>/?key=<API_KEY>
```

首次访问会自动创建或补齐数据表，无需手动执行 SQL。若使用非默认通知格式，先在「设置 → 通知渠道（Webhook）」完成自定义通道配置，再添加项目。

GitHub 项目输入 `作者/仓库名`，例如 `vuejs/core`；网页或直链项目输入完整 HTTP(S) 地址。首次监控会发送当前版本通知，用于建立基线并验证通知链路。

### 4. 验证

在「设置 → 手动操作」点击「立即测试（随机仓库）」。结果中的 `success` 表示检测是否成功，`push_ok` 表示通知端点是否返回成功 HTTP 状态；仍应到目标渠道确认实际收到消息。该操作有 10 秒限频。

完整的图形化步骤、命令行部署和排错见 **[部署指南](docs/deployment-guide.md)**；各平台报文示例见 **[通知渠道指南](docs/notification-channels.md)**。

### 历史与 fork 更新

公开 `main` 已整理为单提交历史。历史重写前建立的 fork 或本地克隆不要直接拉取、合并或执行 **Sync fork**；请重新 fork 或重新克隆。fork 中的 `Sync upstream` 工作流只允许 fast-forward 更新，不会强制推送，也不会自动修复已经分叉的历史。首次使用工作流前，请在 fork 的 Actions 页面启用工作流。

## 面板使用

- **监控项目**：添加、搜索、筛选、备注或删除项目；备注失焦后自动保存。
- **检测状态**：查看当前阶段、本轮进度和下一批检查时间。
- **通知中心**：右上角铃铛展示未关闭通知；关闭操作会删除服务端记录，并在其他设备同步。
- **检测节奏**：仓库间隔为 1–60 分钟，周期间隔为 1–1440 分钟，每轮检查数为 1–24。
- **免打扰**：按北京时间（UTC+8）设置；期间更新保留，结束后补发。
- **外观**：7 组配色保存在当前浏览器，明暗主题分别生效。

通知中心与设置抽屉：

![通知中心](docs/assets/drawer-notifications.png)

![设置抽屉](docs/assets/drawer-settings.png)

### 状态含义

| 徽章 | 含义 |
| --- | --- |
| 正常 | 最近一次检查成功 |
| 无发布 | 仓库存在，但没有正式 Release；不视为故障 |
| 观察中 | 曾经失败，复查已恢复，仍在观察 |
| 异常 | 连续失败，但尚未达到失效阈值 |
| 失效 | 兼容历史数据中的失效标记；当前版本不会仅因连续 404 自动将新项目置为失效 |

将鼠标悬停在徽章上可查看失败原因和判定依据。

## HTTP API

所有 `/api/*` 请求都需要 `X-API-Key: <API_KEY>`，也可使用 URL 参数 `?key=<API_KEY>`。自动化调用优先使用请求头，避免密钥出现在浏览历史和链接中。

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/api/bootstrap` | 首屏聚合读取设置、调度进度、项目、通知、站内开关和配额快照 |
| GET | `/api/get-settings` | 读取参数与公开调度进度 |
| POST | `/api/save-settings` | 保存检测节奏与免打扰设置 |
| GET | `/api/get-repos` | 读取项目列表与健康状态 |
| POST | `/api/add-repo` | 添加 GitHub 项目、网页或直链 |
| POST | `/api/delete-repo` | 删除项目 |
| POST | `/api/update-note` | 修改备注 |
| POST | `/api/import-repos` | 批量导入；请求体使用 `content` 字段 |
| GET | `/api/export-repos` | 导出项目列表 TXT |
| GET | `/api/get-updates` | 读取未关闭的站内通知 |
| POST | `/api/dismiss-update` | 关闭并删除一条通知，例如 `{"id":123}` |
| POST | `/api/clear-updates` | 清空站内通知 |
| GET / POST | `/api/get-notify-channel` / `/api/save-notify-channel` | 读取或保存自定义 HTTP 通道 |
| GET / POST | `/api/get-inapp-channel` / `/api/save-inapp-channel` | 读取或保存站内通知开关 |
| GET / POST | `/api/get-notification-config` / `/api/save-notification-config` | 读取或保存普通通知模板 |
| GET | `/api/quota` | 读取缓存的配额数据 |
| POST | `/api/quota/check` | 立即检查一次配额 |
| GET | `/api/test` | 随机测试一个项目并发送通知；10 秒限频 |
| POST | `/api/trigger-cycle` | 手动开始新一轮检测；检测中重复触发不会重置游标 |

## 常见问题

**为什么 cron 每 5 分钟运行，项目却没有每 5 分钟都检查？**

cron 只负责唤醒 Worker。是否领取下一批项目由仓库间隔、周期间隔、每轮检查数和当前进度共同决定。

**批量并发会增加 GitHub 请求量吗？**

不会。每批仍只检查领取的项目，最多 3 路并发仅缩短同批网络等待时间。

**在一台设备关闭通知后，其他设备会同步吗？**

会。关闭通知会删除 D1 中的记录，其他设备在下一次刷新通知时同步。

**配额面板显示「未启用」怎么办？**

同时配置 `CF_API_TOKEN` 和 `CF_ACCOUNT_ID` 后重新部署。该功能完全可选，不影响版本监控。

## 文档索引

- [部署指南](docs/deployment-guide.md)：一键部署、命令行部署、更新与排错
- [通知渠道指南](docs/notification-channels.md)：模板规则、平台示例与通知测试
- [Material Design 3 设计说明](docs/MD3_DESIGN.md)：设计决策、响应式与无障碍约束
- [更新日志](CHANGELOG.md)：版本变化

## 致谢

默认推送格式参考 [frankiejun/wxpush](https://github.com/frankiejun/wxpush)（MIT）。

## License

[MIT](LICENSE)

<p align="right"><sub>感谢 <a href="https://linux.do/">Linux.do 社区</a></sub></p>
