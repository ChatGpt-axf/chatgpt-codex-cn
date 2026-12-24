# 小雄AI服务｜独立站维护

正式站：https://gptaixufei.com/。本站提供 ChatGPT、Gemini、Grok 的中文充值、续费与到账排查指南。[查看充值套餐](https://cwxaichong.com/)进入独立服务网站，不是产品官方结账页。

## 当前站点

- 站点 ID：`chatgpt-codex-cn`，状态：active，语言：zh-CN。
- 站点配置：`sites/chatgpt-codex-cn.yaml`。
- 站点内容：`src/content/sites/chatgpt-codex-cn/`。
- 公开已发布内容可抓取；草稿、后台及保护路径不开放。保持现行 robots、canonical、sitemap 和审核规则。

## Cloudflare Pages

```text
Framework preset: Astro
Build command: npm run build
Build output directory: dist
Root directory: /
Production branch: main
Node.js version: 22
```

## 本地验证与发布

先读 AGENTS.md、CONTENT_GUIDE.md 及相关 SEO/GEO 规则。新页面默认 draft/noindex，经人工审核和完整构建检查后方可公开。本地使用实际内容规划和关键词输入：

```sh
npm ci
npm run publish:prepare
```

发布准备流程仅生成待提交 URL 清单，不表示已向搜索引擎提交。生产部署后核对正式页面、canonical、robots 和 sitemap。抓取、提交和收录分别核验，不承诺排名或索引。
