<div align="center">

# GitHub Release Monitor

**在 Cloudflare Workers 上监控版本更新，把通知送到你常用的平台。**

适合需要自托管、集中管理多个项目，并希望按自己的节奏接收更新提醒的用户。

[一键部署](https://deploy.workers.cloudflare.com/?url=https://github.com/GOldX3Cheng/github-release-monitor) · [快速开始](#快速开始) · [部署指南](docs/deployment-guide.md) · [通知配置](docs/notification-channels.md)

[![Release](https://img.shields.io/github/v/release/GOldX3Cheng/github-release-monitor?sort=semver&style=flat)](https://github.com/GOldX3Cheng/github-release-monitor/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat)](LICENSE)
[![Cloudflare Workers](https://img.shields.io/badge/runtime-Cloudflare%20Workers-F38020.svg?style=flat)](https://developers.cloudflare.com/workers/)
[![Material Design 3](https://img.shields.io/badge/UI-Material%20Design%203-6750A4?style=flat)](docs/MD3_DESIGN.md)

</div>

## 项目简介

一个 Worker 文件即可完成页面、API、定时检测与通知分发，运行时零依赖；监控项目、设置、检查进度和站内通知保存在 Cloudflare D1。

- **三类监控来源**：GitHub Release、HTTP(S) 网页和下载直链。
- **可靠调度**：D1 持久化进度，批量 CAS 防止重复领取，批内最多 3 路并发。
- **减少无效请求**：支持 ETag 条件请求、有界重试和失败后的通知补发。
- **灵活通知**：默认 Webhook、自定义 HTTP 请求、模板、免打扰和站内通知。
- **便于管理**：搜索、筛选、备注、TXT 批量导入与项目列表导出。
- **Material 3 面板**：明暗主题、7 组配色、移动端适配与键盘操作。
- **可选配额巡检**：配置 Cloudflare 凭据后展示 17 项用量，超过 85% 时告警；未配置时自动隐藏。

## 界面预览

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/GOldX3Cheng/github-release-monitor@main/docs/assets/dashboard-dark.png">
  <img alt="GitHub Release Monitor 的浅色控制台，展示更新通知、检测状态、监控项目与可选配额面板" src="https://cdn.jsdelivr.net/gh/GOldX3Cheng/github-release-monitor@main/docs/assets/dashboard-screenshot.png">
</picture>

移动端、通知中心和设置抽屉等更多演示图见[截图说明](docs/screenshots.md)。所有截图均使用公开项目、`example.com` 和编造数据，不包含真实部署信息。

## 快速开始

### 1. 部署 Worker

准备 GitHub 账号、Cloudflare 账号和可接收 HTTP 请求的通知地址，然后点击 **[Deploy to Cloudflare](https://deploy.workers.cloudflare.com/?url=https://github.com/GOldX3Cheng/github-release-monitor)**。

按向导创建或选择 D1 数据库，绑定名必须保持为 `DB`，并填写以下变量：

| 变量 | 必填 | 用途 |
| --- | --- | --- |
| `API_KEY` | 是 | 面板与 API 的访问密钥，使用足够长的随机字符串 |
| `WEBHOOK_URL` | 是 | 默认通知地址，接收 POST JSON |
| `WEBHOOK_AUTH_TOKEN` | 否 | 默认通知请求携带的 `Authorization` 头 |
| `GITHUB_TOKEN` | 否 | 提高 GitHub API 限额；监控私有仓库时需要 |
| `CF_API_TOKEN` | 否 | 可选配额面板，需 Account Analytics 读取权限 |
| `CF_ACCOUNT_ID` | 否 | 可选配额面板对应的 Cloudflare 账号 ID |

默认 Webhook 正文只有 `title` 和 `content`。Telegram、钉钉等需要其他报文结构时，在部署后配置自定义 HTTP 通道。

> 不要把真实密钥写入仓库。公开 cron 默认为 `*/5 * * * *`，它只负责唤醒 Worker；实际检查节奏由面板设置决定。

### 2. 添加第一个项目

访问面板：

```text
https://<你的Worker域名>/?key=<API_KEY>
```

首次访问会自动创建或补齐数据表。添加 `vuejs/core`，或输入完整的网页、下载直链地址。首次监控会发送当前版本通知，用于建立基线并验证通知链路。

### 3. 验证检测与通知

打开「设置 → 手动操作」，点击「立即测试（随机仓库）」：

- `success` 表示来源检测是否成功。
- `push_ok` 表示通知端点是否返回成功 HTTP 状态。
- 仍应到目标平台确认消息实际到达；该操作有 10 秒限频。

命令行部署、现有 D1 复用、更新与排错见 **[部署指南](docs/deployment-guide.md)**；各平台报文示例见 **[通知渠道指南](docs/notification-channels.md)**。

## 工作原理

```mermaid
flowchart TD
    A[定时触发或面板操作] --> B[Worker 调度与检测]
    B --> C[GitHub / 网页 / 下载直链]
    C --> B
    B <--> D[(Cloudflare D1<br/>项目 · 设置 · 进度 · 通知)]
    B --> E{版本变化或异常}
    E -->|是| F[Webhook / 站内通知]
    E -->|否| G[保存检查状态]
    G --> D
```

cron 只负责唤醒。Worker 根据仓库间隔、周期间隔和每轮检查数领取任务；批内并发只重叠网络等待，不增加项目请求总数。

## 面板使用

- **项目管理**：添加、搜索、筛选、备注、导入、导出或删除项目。
- **检测状态**：查看当前阶段、本轮进度和下一批检查时间。
- **通知中心**：铃铛展示未关闭通知；关闭会删除服务端记录并同步到其他设备。
- **检测节奏**：仓库间隔 1–60 分钟，周期间隔 1–1440 分钟，每轮检查数 1–24。
- **免打扰**：按北京时间（UTC+8）设置，期间更新保留，结束后补发。
- **外观**：7 组配色保存在当前浏览器，明暗主题分别生效。

### 状态含义

| 徽章 | 含义 |
| --- | --- |
| 正常 | 最近一次检查成功 |
| 无发布 | 仓库存在，但没有正式 Release，不视为故障 |
| 观察中 | 曾经失败，复查已恢复，仍在观察 |
| 异常 | 连续失败，但尚未达到失效阈值 |
| 失效 | 兼容历史数据；当前版本不会仅因连续 404 自动将新项目置为失效 |

将鼠标悬停在徽章上可查看失败原因和判定依据。

## HTTP API

所有 `/api/*` 请求都需要 `X-API-Key: <API_KEY>`，也可使用 `?key=<API_KEY>`。自动化调用优先使用请求头，避免密钥进入浏览历史和链接。

<details>
<summary>查看 API 路由</summary>

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/api/bootstrap` | 聚合读取首屏设置、进度、项目、通知与配额状态 |
| GET | `/api/get-settings` | 读取参数与公开调度进度 |
| POST | `/api/save-settings` | 保存检测节奏与免打扰设置 |
| GET | `/api/get-repos` | 读取项目列表与健康状态 |
| POST | `/api/add-repo` | 添加 GitHub 项目、网页或直链 |
| POST | `/api/delete-repo` | 删除项目 |
| POST | `/api/update-note` | 修改备注 |
| POST | `/api/import-repos` | 批量导入，请求体使用 `content` 字段 |
| GET | `/api/export-repos` | 导出项目列表 TXT |
| GET | `/api/get-updates` | 读取未关闭的站内通知 |
| POST | `/api/dismiss-update` | 关闭并删除一条通知，例如 `{"id":123}` |
| POST | `/api/clear-updates` | 清空站内通知 |
| GET / POST | `/api/get-notify-channel` / `/api/save-notify-channel` | 读取或保存自定义 HTTP 通道 |
| GET / POST | `/api/get-inapp-channel` / `/api/save-inapp-channel` | 读取或保存站内通知开关 |
| GET / POST | `/api/get-notification-config` / `/api/save-notification-config` | 读取或保存普通通知模板 |
| GET | `/api/quota` | 读取缓存配额与 `quotaConfigured`；未配置凭据时 `quota` 为 `null` |
| POST | `/api/quota/check` | 立即检查一次配额 |
| GET | `/api/test` | 随机测试一个项目并发送通知，10 秒限频 |
| POST | `/api/trigger-cycle` | 手动开始新一轮检测，重复触发不会重置游标 |

</details>

## 常见问题

**为什么 cron 每 5 分钟运行，项目却没有每 5 分钟都检查？**

cron 只负责唤醒 Worker。是否领取下一批项目由仓库间隔、周期间隔、每轮检查数和当前进度共同决定。

**为什么面板里没有 Cloudflare 配额区块？**

未同时配置 `CF_API_TOKEN` 和 `CF_ACCOUNT_ID` 时会自动隐藏，这是预期行为。配置后重新部署即可；配额巡检覆盖 17 项指标，任一指标超过 85% 才通过现有通知渠道告警。

**批量并发会增加 GitHub 请求量吗？**

不会。每批仍只检查领取的项目，最多 3 路并发仅缩短同批网络等待时间。

**更新代码会清空已有项目吗？**

不会主动清空 D1 数据。重新部署时复用原 Worker、D1 数据库和 `API_KEY`；TXT 导出只包含项目列表，不是完整数据库备份。

## 更新与 fork

公开 `main` 当前整理为单提交历史。历史重写前建立的 fork 或本地克隆不要直接拉取、合并或执行 **Sync fork**；请重新 fork 或重新克隆。

fork 中的 **Sync upstream** 工作流只允许 fast-forward 更新，不会强制推送，也不会自动修复已经分叉的历史。首次使用前，请在 fork 的 Actions 页面启用工作流。

## 文档导航

| 文档 | 内容 |
| --- | --- |
| [部署指南](docs/deployment-guide.md) | 一键部署、Wrangler、数据复用、更新与排错 |
| [通知渠道指南](docs/notification-channels.md) | 模板规则、平台示例与通知测试 |
| [Material Design 3 设计说明](docs/MD3_DESIGN.md) | 设计决策、响应式与无障碍约束 |
| [截图与脱敏](docs/screenshots.md) | 演示数据规范、更多界面图与更新方法 |
| [更新日志](CHANGELOG.md) | 各版本功能与修复记录 |

## 致谢

默认推送格式参考 [frankiejun/wxpush](https://github.com/frankiejun/wxpush)（MIT）。

感谢 [Linux.do 社区](https://linux.do/)。

## License

[MIT](LICENSE)
