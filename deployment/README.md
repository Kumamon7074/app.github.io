# 腾讯云静态站部署

正式站点 `https://apps.vanto.space/`，广州轻量实例 `lhins-qjlkpqo3`、IP `1.12.226.45`。仅承载本仓库构建出的公开静态页面，不存用户计算、文件或录音。

## 目录与配置

- Caddy 容器：`vanto-review-relay-caddy`，现用 `caddy:2.10.2-alpine`。
- 主配置：`/opt/vanto-review-relay/Caddyfile`，容器单文件挂载到 `/etc/caddy/Caddyfile`。**写入必须保留 inode，不能 rename 替换挂载源。**
- 平台静态目录：`/opt/vanto-review-relay/caddy/config/apps-platform/releases/<批次>/`；`current` 为相对链接，容器对应 `/config/apps-platform/current`。复用既有 `/config` 挂载，避免重建容器或把平台文件暴露在 Vanto 主站目录下。
- 备份：`/opt/vanto-review-relay/backups/apps-<批次>/`，不对外公开。
- `apps.caddy` 只提供本平台的站点块；不覆盖全局配置、`vanto.space` 或 `review-*` 站点。

## 发布

1. 在仓库根目录运行 `bundle exec jekyll build`、`bundle exec ruby scripts/check_site.rb`，核对 42 个平台页面和 93 个 Vanto 页面。确认工作区与待发布提交一致。
2. 仅打包 `_site/` 公开产物，生成逐文件 SHA-256 清单；`deployment/`、源码、凭据和内部文档不得进入站点目录。通过腾讯云 OrcaTerm 或已验证主机身份的 SSH 上传到独立暂存目录。
3. 解包到新的 `releases/<批次>/`，拒绝路径越界和归档中的符号链接；核对清单、页面数量及关键政策文件。保留旧版本。
4. 首次部署先备份完整 Caddyfile，将本目录的站点块追加到候选配置，用运行中的同版本 Caddy `validate` 验证；原配置若已变化，停止并重新核对。验证通过才保留 inode 写入并 reload。后续只切换 `current` 无需重载配置。
5. 首次切换只将 DNSPod 的 `apps` CNAME `kumamon7074.github.io` 改为 A `1.12.226.45`（TTL 600）。Caddy 自动申请并续期 HTTPS 证书；验证证书、公开解析及 HTTPS 就绪。其他记录不动。
6. 核对逐文件摘要、根页、各 App 政策/条款、旧兼容路径、Vanto 本地化页面、资源和真实 404；同时确认 Vanto 主站及四个审核服务响应正常。

## 回滚

静态内容回滚切换 `current` 到旧批次；配置回滚将备份内容写回原文件并 reload。首次域名迁移出现 HTTPS 或访问故障时，将 `apps` 恢复为原 CNAME。保留 GitHub Pages 及原自定义域名设置，勿删除备用站。

网站备案号 `粤ICP备2026119459号-1` 属于既有 `vanto.space` 网站；计算器 APP 需单独申请自己的 `…号-nA`，未获批前不得冒用 Vanto APP 的备案号。
