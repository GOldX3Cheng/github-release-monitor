# 通知渠道指南

本项目支持两种通知发送方式：使用环境变量的**默认 Webhook**，或在面板中配置**自定义 HTTP 通道**。站内通知可独立开关，不依赖外部平台。

> **实测范围**：仅 wxpush 经过真实推送实测。Telegram、Discord、Slack、企业微信、钉钉、Bark、ntfy 及其他自建 Webhook 示例均依据公开接口格式整理，**未经真实推送实测**。部署后必须按本文「测试与排错」验证，不能仅凭保存成功或 HTTP 2xx 判定整个链路可用。

## 1. 选择发送方式

### 默认 Webhook

未启用自定义 HTTP 通道时，Worker 使用：

- `WEBHOOK_URL`：必填的通知地址。
- `WEBHOOK_AUTH_TOKEN`：可选，值原样放入 `Authorization` 请求头。

请求固定为 `POST`，`Content-Type: application/json`，正文只包含：

```json
{
  "title": "通知标题",
  "content": "通知正文"
}
```

普通「通知内容模板」中的其他顶层字段不会被默认 Webhook 转发。因此，目标平台如果要求 `text`、`body`、`msgtype` 或嵌套对象，应使用自定义 HTTP 通道，而不是只修改普通模板字段名。

### 自定义 HTTP 通道

在面板打开「设置 → 通知渠道（Webhook）」，填写：

1. **启用自定义通道**：勾选后，非空请求 URL 会覆盖默认 Webhook。
2. **请求 URL**：完整的 HTTP(S) 绝对地址。
3. **请求方法**：面板支持 POST、GET、PUT、PATCH。GET 不发送请求体，通知示例均使用 POST。
4. **Authorization**：可选；留空则不发送该头。
5. **请求体模板 `bodyTemplate`**：发送的原始文本，默认为 `{"title":"{title}","content":"{content}"}`。

未提供 `Content-Type` 时会默认使用 `application/json`。自定义通道未启用或 URL 留空时，回退到 `WEBHOOK_URL` / `WEBHOOK_AUTH_TOKEN`。

## 2. 两种模板的替换规则

普通通知模板与 `bodyTemplate` 是两层不同机制，不要混用规则。

| 对比项 | 普通「通知内容模板」 | 自定义 HTTP `bodyTemplate` |
| --- | --- | --- |
| 结构 | 必须包含 `update` 和 `alert` 两个对象 | 一段原始请求体文本 |
| 替换范围 | 仅对 `update` / `alert` 下的顶层字符串字段执行 `buildPayload` 变量替换 | 对整段原始文本执行替换，嵌套字符串中的变量也可替换 |
| 字段限制 | 每个对象最多 20 个字段；字段值必须是字符串，单值最多 500 字符；嵌套对象、数字和布尔值会被拒绝 | 不经过普通模板的字段结构校验，但输出必须符合目标接口要求 |
| JSON 转义 | 不负责构造最终渠道 JSON | 若整个模板在替换前是合法 JSON，替换值按 JSON 字符串上下文转义；否则只做原始文本替换 |

### 普通模板变量

| 通知类型 | 可用变量 |
| --- | --- |
| `update` | `{repo}`、`{repo_name}`、`{url}`、`{repo_url}`、`{tag}` |
| `alert` | `{repo}`、`{message}`、`{reason}`、`{judge_reason}` |

未声明的变量会在保存普通模板时被拒绝。默认 Webhook 最终只读取替换后的 `title` 和 `content`。

### `bodyTemplate` 变量与 JSON 上下文

`{title}` 和 `{content}` 在更新与告警中都可使用，值来自普通模板替换结果。更新通知还可直接使用 `{repo}`、`{repo_name}`、`{url}`、`{repo_url}`、`{tag}`；为了让同一通道同时正确处理更新和告警，推荐统一引用 `{title}` / `{content}`，并先在普通模板中组合所需信息。

如果整个 `bodyTemplate` 是合法 JSON，变量应放在 JSON 字符串的引号内：

```json
{
  "msgtype": "text",
  "text": {
    "content": "{title}\n{content}"
  }
}
```

这段模板展示了两个关键点：`{title}` 与 `{content}` 虽位于嵌套字符串中仍会替换；内容里的换行、引号和反斜杠会按 JSON 字符串上下文转义。不要写成 `"content":{content}`，否则替换结果可能不是合法 JSON。

如果整个模板不是合法 JSON，例如纯文本 `{title}\n{content}`，则只进行原始文本替换，不会自动添加 JSON 转义；此时应自行确保输出符合目标接口和 `Content-Type`。

## 3. 推荐的基础普通模板

以下模板只保留两种发送方式都需要的 `title` 与 `content`。后续平台示例均以此为基础：

```json
{
  "update": {
    "title": "GitHub Release 更新",
    "content": "{repo_name} 发布了 {tag}\n{url}"
  },
  "alert": {
    "title": "GitHub Release 异常",
    "content": "{repo}\n{message}\n{reason}\n{judge_reason}"
  }
}
```

网页或直链项目同样通过更新通知变量生成标题和正文。

## 4. wxpush（已实测）

wxpush 是默认通知格式参考实现，可使用环境变量直接对接。项目推送格式参考 [frankiejun/wxpush](https://github.com/frankiejun/wxpush)（MIT）。

### 准备

1. 按 wxpush 项目文档部署服务。
2. 准备其要求的微信模板、接收人和 API Token。
3. 确认 `/wxsend` 接口可访问。

### 配置

| 配置项 | 值 |
| --- | --- |
| `WEBHOOK_URL` | `https://<你的wxpush地址>/wxsend` |
| `WEBHOOK_AUTH_TOKEN` | 你的 wxpush `API_TOKEN` |
| 自定义 HTTP 通道 | 不启用，或留空请求 URL |

`/wxsend` 读取 `title` 与 `content`，可直接使用上面的基础普通模板，无需额外 `bodyTemplate`。

## 5. Telegram Bot（未实测）

### 准备地址

1. 通过 Telegram 的 @BotFather 创建机器人并取得 `BOT_TOKEN`。
2. 让机器人能够访问目标聊天，并取得 `chat_id`。
3. 请求 URL 为 `https://api.telegram.org/bot<BOT_TOKEN>/sendMessage`。

### 自定义通道

- 方法：`POST`
- Authorization：留空
- `bodyTemplate`：

```json
{
  "chat_id": "123456789",
  "text": "{title}\n{content}"
}
```

将示例 `chat_id` 替换为真实值，不要提交真实 Bot Token 或聊天 ID。

## 6. Discord Webhook（未实测）

在目标频道的「设置 → 集成 → Webhooks」中创建并复制 Webhook URL。

自定义通道使用 `POST`，Authorization 留空，`bodyTemplate` 为：

```json
{
  "content": "{title}\n{content}"
}
```

## 7. Slack Incoming Webhook（未实测）

在 Slack App 中启用 Incoming Webhooks，选择目标频道并复制 Webhook URL。

自定义通道使用 `POST`，Authorization 留空，`bodyTemplate` 为：

```json
{
  "text": "{title}\n{content}"
}
```

## 8. 企业微信群机器人（未实测）

在企业微信群中添加群机器人并复制 Webhook URL，通常形如：

```text
https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=<机器人KEY>
```

普通模板不能直接保存嵌套的 `text.content`。应在自定义 HTTP 通道中使用 `POST`，Authorization 留空，并设置：

```json
{
  "msgtype": "text",
  "text": {
    "content": "{title}\n{content}"
  }
}
```

这里的嵌套变量由 `bodyTemplate` 的原始文本替换处理，不是普通模板的 `buildPayload` 处理。

## 9. 钉钉群机器人（未实测）

在钉钉群中添加自定义机器人并复制 Webhook URL，通常形如：

```text
https://oapi.dingtalk.com/robot/send?access_token=<访问令牌>
```

安全设置可使用「自定义关键词」，并确保关键词出现在标题或正文中，例如基础模板里的 `GitHub`。需要每次请求动态计算的加签方式不属于本通道能力，不要按静态配置直接套用。

自定义通道使用 `POST`，Authorization 留空，`bodyTemplate` 为：

```json
{
  "msgtype": "text",
  "text": {
    "content": "{title}\n{content}"
  }
}
```

该示例同样利用 `bodyTemplate` 支持嵌套字符串替换的能力。

## 10. Bark（未实测）

安装并打开 Bark，复制推送地址，通常形如 `https://api.day.app/<你的KEY>`。

自定义通道使用 `POST`，Authorization 留空，`bodyTemplate` 为：

```json
{
  "title": "{title}",
  "body": "{content}"
}
```

## 11. 自建 Webhook 与 ntfy（未实测）

任何能够接收自定义 HTTP 请求的服务都可对接。自建服务应明确验证请求方法、认证、正文大小和 JSON 结构，并避免在日志中记录认证头。

ntfy JSON 发布接口的示例 `bodyTemplate`：

```json
{
  "topic": "github-release-monitor",
  "title": "{title}",
  "message": "{content}"
}
```

请求 URL、认证方式及是否允许该 topic 以你的 ntfy 服务配置为准。示例未经真实推送实测。

## 12. 测试与排错

### 测试步骤

1. 保存普通通知模板，再保存自定义 HTTP 通道；使用默认 Webhook 时只需确认环境变量已配置并重新部署。
2. 确保至少添加了一个监控项目。
3. 打开「设置 → 手动操作」，点击「立即测试（随机仓库）」。系统随机选择一个项目，执行检测和通知；10 秒内重复请求会被限频。
4. 检查结果：`success` 是来源检测状态，`push_ok` 是通知请求是否得到成功 HTTP 状态。
5. 到目标平台确认消息实际到达，并检查标题、正文、换行和链接是否符合预期。

单次发送失败会进行有限重试；更新通知和异常告警不会因一次发送失败直接标记为已完成，可在后续检查中继续补发。免打扰期间的更新会保留到时段结束后发送。

### 常见问题

| 现象 | 原因与处理 |
| --- | --- |
| 普通模板保存提示字段必须是字符串 | 普通模板只接受顶层字符串。嵌套报文改放到自定义通道的 `bodyTemplate` |
| 普通模板保存提示变量不允许 | 按第 2 节核对 `update` / `alert` 的变量范围 |
| `push_ok: false` | 检查 URL、请求方法、网络可达性、Authorization 和目标平台限流；再查看 Worker 日志 |
| `push_ok: true` 但没有消息 | HTTP 成功不等于平台业务校验成功。检查必填字段、机器人权限、关键词、chat_id、topic 和平台响应 |
| 企业微信或钉钉收到固定内容但变量未替换 | 确认变量位于自定义 `bodyTemplate`，而不是普通模板的嵌套对象中 |
| 替换后 JSON 无法解析 | 确保整个模板原本是合法 JSON，并把变量放在 JSON 字符串引号内 |
| 告警中的 `{message}` 等变量留在原文 | 在普通模板的 `content` 中组合告警变量，再让 `bodyTemplate` 引用 `{content}` |
| 使用 GET 后平台没有正文 | 自定义 GET 请求不发送请求体；需要 JSON 正文时改用 POST、PUT 或 PATCH |
| 修改 Secret 后仍使用旧配置 | 重新部署 Worker；若面板启用了自定义通道，它会优先于环境变量 |

## 安全建议

- 使用最小权限 Token，并定期轮换；不要把真实 Token、认证头或私有通知地址写入公开文档。
- 面板 API 使用 `X-API-Key` 时比分享带 `?key=` 的链接更不易泄露密钥。
- 排错截图应遮盖 Worker 日志中的请求头、查询参数和私有项目地址。
- 仅在可信端点之间发送通知；自定义 URL 与请求体会按配置直接使用。

## 相关文档

- [部署指南](./deployment-guide.md)：环境变量、部署验证和运行排错
- [README](../README.md)：项目概览、快速开始与 API 索引
