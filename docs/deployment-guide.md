# 部署指南

本文帮助中文自托管用户完成首次部署、复用现有资源、更新和排错。推荐使用 **Deploy to Cloudflare**，不需要本地 Node.js 环境；熟悉 Wrangler 时也可使用命令行。

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/GOldX3Cheng/github-release-monitor)

## 部署前准备

- 一个 GitHub 账号。
- 一个 Cloudflare 账号，并确认可创建 Workers 与 D1。
- 一个足够长的随机 `API_KEY`，例如在本机运行 `openssl rand -hex 16` 生成。
- 一个真实的 `WEBHOOK_URL`。默认通道会发送 `POST` 请求，JSON 正文为 `{"title":"...","content":"..."}`；需要认证时同时准备 `WEBHOOK_AUTH_TOKEN`。

> `API_KEY` 与 `WEBHOOK_URL` 都是部署必填项，不要使用无法接收请求的占位地址。Telegram、企业微信等需要其他 JSON 结构时，可以先填写其真实地址，部署后、添加项目前，在面板中配置自定义 HTTP 通道。具体示例见[通知渠道指南](notification-channels.md)。

## 方式一：一键部署

### 1. 启动部署向导

点击本文顶部的 **Deploy to Cloudflare**。首次使用时按页面提示连接 GitHub 账号，Cloudflare 会在你的账号下创建仓库副本并关联部署。

### 2. 创建或选择 D1 数据库

- **首次部署**：创建一个新的 D1 数据库，名称可保持默认。
- **重新部署或迁移**：选择原有数据库，不要新建空库，否则面板会看不到原项目、设置和通知。

无论使用哪种方式，D1 绑定名都必须是 `DB`。代码通过 `env.DB` 访问数据库，不要改成其他名称。

### 3. 填写变量并部署

| 变量 | 是否必填 | 填写说明 |
| --- | --- | --- |
| `API_KEY` | 是 | 面板与 API 的访问密钥。重新部署时沿用原值，否则旧面板链接中的 `?key=` 会失效 |
| `WEBHOOK_URL` | 是 | 默认通知地址，必须能接收 HTTP 请求 |
| `WEBHOOK_AUTH_TOKEN` | 否 | 默认通道的 `Authorization` 请求头；不需要认证则留空 |
| `GITHUB_TOKEN` | 否 | 用于提高 GitHub API 限额或访问有权限的私有仓库；令牌只授予所需最小权限 |
| `CF_API_TOKEN` | 否 | 仅配额面板需要；权限为 Account → Account Analytics → Read |
| `CF_ACCOUNT_ID` | 否 | 仅配额面板需要；可在 Cloudflare 账号页面查看 |

确认 Worker 名称后启动部署。构建命令使用仓库已有的 `npm run deploy`，不需要增加前端构建步骤。

### 4. 打开面板并验证

部署完成后访问：

```text
https://<你的Worker域名>/?key=<API_KEY>
```

首次访问会自动创建或补齐 D1 表结构。然后按顺序验证：

1. 页面能显示统计卡与「监控项目」列表。
2. 如果通知平台不使用默认 `title` / `content` 报文，先在「设置 → 通知渠道（Webhook）」保存自定义通道。
3. 添加一个公开项目，例如 `vuejs/core`。GitHub 项目使用 `作者/仓库名`，网页或直链使用完整 HTTP(S) 地址。
4. 打开「设置 → 手动操作」，点击「立即测试（随机仓库）」。
5. 确认结果中的 `success: true`、`push_ok: true`，并到目标平台确认实际收到消息。

首次添加项目会发送当前版本通知以建立基线。手动测试随机选择一个项目，且有 10 秒限频；`push_ok` 只表示 HTTP 请求成功，不代表平台一定接受了消息内容。

## 复用已有 Worker 与数据

从手动部署切换到按钮部署，或重新关联仓库时：

1. 保持 Worker 名称不变，避免访问地址或自定义域名发生变化。
2. 选择原来的 D1 数据库，并保持绑定名 `DB`。
3. 沿用原 `API_KEY`，按需补回其他可选变量。
4. 部署后检查项目列表、设置和通知是否仍在。
5. 在测试项目中执行一次手动测试，确认检测与通知均正常。

代码更新不会主动清空 D1 数据，但更新前仍建议导出项目列表，并单独记录通知与调度配置。TXT 导出只包含项目列表，不是完整数据库备份。

## 方式二：使用 Wrangler 命令行

适用于需要本地审查代码或自行管理部署流程的用户。

### 1. 安装并登录

需要 Node.js 22.12.0 或更高版本，与当前锁定的 Wrangler 运行要求一致。在仓库根目录执行：

```bash
npm ci
npx wrangler login
```

### 2. 创建 D1 并填写绑定

```bash
npx wrangler d1 create github-release-monitor
```

命令会输出数据库 ID。将 `wrangler.toml` 中 `database_id` 的占位值替换为该 ID，保持以下字段不变：

```toml
binding = "DB"
database_name = "github-release-monitor"
```

如果复用现有数据库，直接填写现有数据库 ID，不要再次创建。

### 3. 配置必填 Secret

以下命令会交互式读取值，不要把真实密钥直接写进命令历史或仓库：

```bash
npx wrangler secret put API_KEY
npx wrangler secret put WEBHOOK_URL
```

按需再配置 `WEBHOOK_AUTH_TOKEN`、`GITHUB_TOKEN`、`CF_API_TOKEN` 和 `CF_ACCOUNT_ID`。

本地开发可复制 `.dev.vars.example` 为 `.dev.vars` 后填写；`.dev.vars` 不应提交。

### 4. 部署并验证

```bash
npm run deploy
```

部署成功后按「方式一」第 4 步打开面板、添加项目并测试通知。

## 部署后的配置

### 修改变量

在 Cloudflare 的 Worker 设置中找到「变量和机密」，修改后重新部署使其生效。不要把 Secret 写入公开的 `wrangler.toml`、README 或截图。

![变量与机密配置示例](https://cdn.jsdelivr.net/gh/GOldX3Cheng/github-release-monitor@main/docs/assets/env-variables.png)

### 启用可选配额面板

同时配置：

- `CF_ACCOUNT_ID`：Cloudflare 账号 ID。
- `CF_API_TOKEN`：仅授予 Account Analytics 读取权限的令牌。

配置后重新部署，面板才会显示配额区块；任一指标超过 85% 时复用当前通知通道告警，也可以点击「立即检测」手动检查。**未配置这两个变量时，整张配额卡片会自动隐藏**，不会显示「未启用」占位块，也不影响版本监控。

配额接口返回 `quotaConfigured`（是否已配置凭据）与 `quota`（快照，未配置时为 `null`）。巡检覆盖 17 项指标，其中 Workers KV 除读取/写入外还单独统计**列表（list）与删除（delete）的日用量**——这两类操作在免费计划中同样各限每日 1,000 次。

### 理解检查节奏

公开 `wrangler.toml` 的默认 cron 是：

```text
*/5 * * * *
```

它表示每 5 分钟唤醒一次 Worker，并不表示每个项目固定每 5 分钟请求一次。面板中的三个参数独立控制实际调度：

| 参数 | 范围 | 作用 |
| --- | --- | --- |
| 仓库间隔 | 1–60 分钟 | 两次领取检查批次之间的最小间隔 |
| 周期间隔 | 1–1440 分钟 | 两轮完整检查之间的目标等待时间；整轮耗时已达周期时直接衔接 |
| 每轮检查数 | 1–24 | 单次有效唤醒领取的项目数 |

Worker 使用批量 CAS 预留整批项目，防止多个唤醒重复检查同一项；批内最多 3 路并发，只缩短网络等待，不增加项目请求数。若需要改变 cron 本身，应同时评估账号定时触发器配额和上游 API 限额。

## 更新已有部署

### 按钮部署

将上游改动同步到 Cloudflare 已关联的仓库并 push，触发自动部署。fork 可启用仓库内的 **Sync upstream** 工作流：它每天定时并支持手动触发，只执行 fast-forward 合并，随后由原有 Cloudflare 连接部署，不会再通过 Actions 重复部署。

> 公开 `main` 已整理为单提交历史。历史重写前建立的旧 fork 或本地克隆与当前历史不兼容，请重新 fork 或重新克隆，不要直接执行 **Sync fork**。同步工作流不会强制推送，也不会自动合并 unrelated histories。

### 命令行部署

拉取更新、检查配置差异后，在仓库根目录运行：

```bash
npm ci
npm run deploy
```

不要覆盖自己的 D1 `database_id`，也不要把本地真实 Secret 提交到仓库。更新后验证面板、项目列表、手动检测和通知。

## 排错

| 现象 | 优先检查 | 处理方法 |
| --- | --- | --- |
| 部署按钮提示未授权 | GitHub 是否已连接 | 在 Cloudflare 中完成 GitHub 授权后重新启动向导 |
| 构建失败 | 构建日志、`package-lock.json`、`wrangler.toml` | 恢复误删或误改的仓库文件，根据首条有效错误修正后重试 |
| 页面返回 `503` 或提示 D1 错误 | D1 绑定和数据库 ID | 确认绑定名为 `DB`，并确认 Worker 与目标数据库属于同一账号 |
| 页面提示鉴权失败 | 面板 URL 是否带密钥 | 使用 `?key=<API_KEY>`，或检查 `API_KEY` 是否已配置并重新部署 |
| API 返回 `Unauthorized` | `X-API-Key` 或 `key` 参数 | 使用当前 `API_KEY`；修改密钥后同步更新旧链接和调用方 |
| 修改变量后没有变化 | 是否重新部署 | 保存变量后重新部署，再强制刷新页面 |
| 添加项目后没有通知 | 默认或自定义通道是否启用、报文是否匹配 | 执行随机项目测试，核对 `push_ok`、URL、认证头和 `bodyTemplate` |
| `push_ok: true` 但平台无消息 | 平台业务响应或必填字段 | 到平台实际查收；对照[通知渠道指南](notification-channels.md)检查字段、关键词和权限 |
| GitHub 检查失败或频繁限流 | 仓库拼写、令牌权限与 API 限额 | 修正项目名；按需配置最小权限的 `GITHUB_TOKEN`，不要通过提高并发绕过限流 |
| 网页项目读取不完整 | 页面大小与版本提取规则 | 网页正文最多读取 1 MB；尽量使用更小的下载页或直链 |
| 定时部署提示 cron 数量达到上限 | 账号中不再使用的触发器 | 清理无用触发器后重试，并保留本项目所需的 cron |
| 更新后项目列表为空 | 是否误选了新 D1 数据库 | 改回原来的数据库 ID 或绑定后重新部署 |

如果面板结果不足以定位问题，查看 Cloudflare Worker 的运行日志与部署日志。公开 issue 或日志截图前，移除 API 密钥、令牌、私有项目地址和通知端点。

## 数据与清理

- 项目、设置、检查状态和站内通知保存在 D1，删除 Worker 不会自动删除数据库。
- 删除项目会删除其监控状态；关闭站内通知会删除对应服务端记录。
- 如需彻底清理部署，分别确认并删除 Worker、D1 数据库和不再使用的 Secret；删除数据库不可恢复，操作前先备份。
