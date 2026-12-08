# 部署说明

本仓库（lizhanjun/edgetunnel）部署于 Cloudflare Pages。

- Pages 项目：vpn-use
- 自定义域：lzj0372.ccwu.cc（同时保留 vpn-use.pages.dev）
- 生产分支：main，push 到 main 自动触发构建
- 环境变量：ADMIN（后台管理密码），在 Cloudflare 控制台配置
- KV 绑定：KV → vpn-use 命名空间
- 上游仓库：cmliu/edgetunnel，本 fork 用 .github/workflows/sync.yml 每日自动同步上游

维护备注：本机 git 访问 GitHub 需关闭证书吊销检查（git config --global http.schannelCheckRevoke false）。

- Cloudflare GitHub App 已于 2026-12-08 重装，恢复 push 自动部署
- 当前版本：edgetunnel 2.1（main 跟随 cmliu/edgetunnel 上游）
- 自动构建：Cloudflare Pages 监听 main，push 即触发构建
