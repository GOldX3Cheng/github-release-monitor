# 文档截图与脱敏

`docs/assets/` 中的截图用于 README 和部署指南。它们**不是任何真实部署的截屏**，而是用当前版本的页面模板加演示数据在本地渲染得到，目的有两个：

1. 让文档中的界面与当前代码一致；
2. 保证公开仓库不出现真实监控项目、部署域名、账号 ID、令牌、IP 或通知端点。

## 脱敏规则

- 项目列表只使用公开的开源仓库（如 `vuejs/core`、`playwright/playwright`）和 `example.com` 示例地址。
- 配额数字、时间、通知内容均为编造的演示值，不复制生产数据。
- 不截取 Cloudflare 后台的变量与机密页、浏览器地址栏、真实 Worker 域名或带 `?key=` 的链接。
- 不在截图里展示任何个人项目、私有下载链接、服务器信息或账号标识。

## 更新截图

需要重新生成时，建议采用与本次相同的方式：

1. 从当前 `index.js` 中取出 `HTML_TEMPLATE`，在本地起一个临时 HTTP 服务返回该页面。
2. 用 Playwright 拦截 `/api/*`，返回演示数据；`quotaConfigured: false` 用于验证未配置时配额卡片隐藏，`true` 用于配额区块截图。
3. 分别用 `colorScheme: 'light' | 'dark'` 和 1440px / 480px 视口截图；抽屉截图使用视口截图而非整页截图，避免遮罩在整页截图中出现断层。
4. 逐张人工核对无敏感信息后，再覆盖 `docs/assets/` 中的同名文件。

不需要为了更新文档而登录或截屏自己的生产面板。

`social-preview.jpg` 是用于 GitHub 仓库社交预览的 1280×640 品牌图，右侧界面来自上述演示截图，不包含真实部署信息。

## 界面图库

### 移动端

![480px 视口下的移动端控制台](https://cdn.jsdelivr.net/gh/GOldX3Cheng/github-release-monitor@main/docs/assets/dashboard-mobile.png)

### 通知中心与设置

![包含演示更新记录的通知中心](https://cdn.jsdelivr.net/gh/GOldX3Cheng/github-release-monitor@main/docs/assets/drawer-notifications.png)

![检测节奏、通知与外观设置抽屉](https://cdn.jsdelivr.net/gh/GOldX3Cheng/github-release-monitor@main/docs/assets/drawer-settings.png)

### 可选配额面板

![使用编造用量数据展示的 Cloudflare 配额面板](https://cdn.jsdelivr.net/gh/GOldX3Cheng/github-release-monitor@main/docs/assets/quota-panel.png)

## 图片链接

README 与部署指南使用 jsDelivr 的 `https://cdn.jsdelivr.net/gh/<owner>/<repo>@main/docs/assets/<file>` 链接，避免 GitHub 的 `raw.githubusercontent.com` 在部分网络环境下返回 503 或加载失败。图片本身仍随仓库一起提交；更换图片时保持文件名不变即可。
