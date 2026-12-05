# Vanto 软件与隐私中心

公开站点：https://apps.vanto.space/

服务与隐私联系：Vanto 团队 · [support@vanto.space](mailto:support@vanto.space)。全站联系方式由 `_config.yml` 的 `contact_email` 统一提供。

## 内容范围

- Vanto：四端个人媒体库与播放器，App Store ID 6794951510；`/vanto/` 包含 23 种语言的产品页、媒体整理指南、隐私政策和使用条款，并接入中英文软件目录。腾讯云原官网 `https://vanto.space/` 继续保留。
- 超级计算器 / Smart Calculator：独立中英文隐私政策，App Store ID 1322880549。
- 文件匣 / FileNook（旧名文件夹 / Folder）：简体中文、繁体中文、英文、日语、韩语隐私政策与使用条款，App Store ID 1563518405。区分已发布旧版与 3.0.0；3.0.0 正式版默认启用 Firebase 统计与崩溃诊断，免费版使用 Google 广告。
- 声页 / Shengye：中文、英文、日语、韩语、西班牙语隐私政策，App Store ID 1241562587。当前政策 1.4 说明本地录音、设备端转文字、可选 iCloud、广告、购买、删除，以及不依赖广告资格的 Firebase 产品统计；Crashlytics / Performance 继续停用。
- 工迹 / Gongji 使用帮助位于 `/<语言>/app/gongji/`，隐私说明在其下的 `privacy/`。支持 zh、en、ja、ko、de、es-ES、es-MX、pt-BR。每页可切换语言，同语言的帮助与隐私互链。
- 网站隐私：说明本站无主动广告/分析脚本，以及腾讯云托管时的必要网络与安全处理。
- 旧 /en/privacy/、/zh/privacy/ 保留为兼容页，明确适用软件，复用政策正文。
- 旧媒体指南与通用使用条款已移除；新的使用条款只放在本应用路径下，不将旧链接重定向到另一款软件。

## 单一内容源

| 文件 | 职责 |
|---|---|
| _policies/ | 各应用独立政策与条款正文、版本、日期、固定链接 |
| _data/apps.yml | 软件目录和对应语言链接 |
| _data/ui.yml、*_sections.yml | 公共界面翻译、各文档目录 |
| _data/translations.yml | 多语言文档地址、语言菜单与 hreflang 的单一来源 |
| _layouts/、_includes/ | 页面结构；政策与旧兼容页复用同一正文 |
| assets/css/site.css | 响应式、深浅色、键盘焦点与打印样式 |

使用 Jekyll 生成静态站，GitHub 默认分支 gh-pages 为内容源与备用构建；正式域名 apps.vanto.space 由腾讯云广州服务器托管，baseurl 为空。平台目录及其它应用政策用 Markdown，不依赖 JavaScript；Vanto 为独立静态 HTML 产品站，仅使用本地语言切换、商店链接与复制脚本。全站不加载外部字体或统计 SDK。

## Vanto 官网同步

唯一内容源为 CineVault 工程的 `vanto-support/`，不是旧独立仓库。先在源目录运行生成、校验及 `python3 scripts/publish_platform.py /Users/macrzhou/workspace/app.github.io`，再在本仓库运行 Jekyll 构建与 `scripts/check_site.rb`。具体双站发布流程见源目录 README。

本仓库的 `vanto/` 仅保存生成的公开页面和必要资源；不手工修改。`deployment.json` 校验全部生成文件，导出器拒绝覆盖独立修改。平台使用 `/vanto/` 资源和语言路径，canonical、hreflang、分享图片及独立 sitemap 指向本域名，不携带腾讯云备案号、CNAME、私有文档或凭据。`scripts/check_vanto.py` 在构建后检查 93 个页面、23 种语言、资源摘要、链接、RTL 和商店入口。

平台页尾与 Vanto 页尾均可返回软件目录；网站隐私页说明语言本地存储。客户端帮助、隐私与条款采用 `https://apps.vanto.space/vanto/<locale>/<document>/`。网站发布不自动修改商店后台；`vanto.space` 旧网址不重定向、不删除，保留旧客户端入口。

## 修改与发布

1. 以软件实际实现为依据更新 docs/privacy-inventory.md，不把计划中的控制写成已实现。
2. 同时更新文档全部已支持语言的正文、日期、政策版本和 CHANGELOG.md。版本功能变更先核对源码和线上版本，避免混写。
3. 使用现代 Ruby（建议 3.3+）运行 bundle install、bundle exec jekyll build 和 bundle exec ruby scripts/check_site.rb。
4. 只有获得部署授权才提交并推送 gh-pages；按 [腾讯云部署说明](deployment/README.md) 发布同一构建。GitHub Pages 构建成功不代表正式服务器已更新。
5. 验证正式域名的政策及旧链接、语言切换、资源、HTTPS 和 404 状态。默认不生成布局预览或执行布局检查。
6. App Store Connect 的隐私网址使用相应软件的独立地址；未翻译语言回退英文版。App 内入口应指向同一地址。

正式 URL 不包含 /app.github.io。GitHub Pages 的备用产物保留原自定义域名配置以支持回滚，日常发布不修改 DNS。网页政策、App 隐私清单、App Store 隐私标签和实际授权流程是不同事项，需分别核对。

## 域名配置

- 腾讯云 DNSPod：`apps` 的 A 记录指向 `1.12.226.45`，默认线路，TTL 600；不修改根域名、www、邮件或 API 解析。原 CNAME `kumamon7074.github.io` 仅用于回滚。
- 腾讯云 Caddy：仅新增 `apps.vanto.space` 站点块，独立静态目录，自动 HTTPS；公共页脚展示既有网站备案号。GitHub 的 Custom domain、仓库 `CNAME` 与站点正式域名保持一致。
- `_config.yml` 的 `url` 与 CNAME 保持一致；站内链接使用 `relative_url`，canonical / hreflang / sitemap 使用 `absolute_url`，不单独硬编码域名。
- 更换商店地址前，确认正式 HTTPS 地址、语言切换、CSS 和旧地址跳转正常。网页发布不会自动修改商店后台配置。

当前发布不修改计算器 SDK、权限流程或商店隐私数据类型。计算器自身的发布修复仍见 docs/privacy-inventory.md。

## 声页多语言地址

- [中文](https://apps.vanto.space/zh/app/shengye/privacy/)
- [English](https://apps.vanto.space/en/app/shengye/privacy/)
- [日本語](https://apps.vanto.space/ja/app/shengye/privacy/)
- [한국어](https://apps.vanto.space/ko/app/shengye/privacy/)
- [Español](https://apps.vanto.space/es/app/shengye/privacy/)

五种语言相互切换时始终留在声页政策；页面的标题、目录和公共导航同步翻译。日/韩/西页面链接到尚未翻译的总目录和网站隐私时，明确标注“英语”，不伪造本地化入口。

## 文件匣多语言地址

隐私政策与使用条款均有简体中文、繁体中文、英文、日语、韩语版本：

| 语言 | 隐私政策 | 使用条款 |
|---|---|---|
| 简体中文 | [政策](https://apps.vanto.space/zh/app/folder/privacy/) | [条款](https://apps.vanto.space/zh/app/folder/terms/) |
| 繁體中文 | [政策](https://apps.vanto.space/zh-Hant/app/folder/privacy/) | [條款](https://apps.vanto.space/zh-Hant/app/folder/terms/) |
| English | [Policy](https://apps.vanto.space/en/app/folder/privacy/) | [Terms](https://apps.vanto.space/en/app/folder/terms/) |
| 日本語 | [ポリシー](https://apps.vanto.space/ja/app/folder/privacy/) | [利用規約](https://apps.vanto.space/ja/app/folder/terms/) |
| 한국어 | [처리방침](https://apps.vanto.space/ko/app/folder/privacy/) | [이용약관](https://apps.vanto.space/ko/app/folder/terms/) |

文件匣 App 内入口按应用语言跳转，其他语言回退英文；未翻译的站点总目录和网站隐私页明确标注英语。检查脚本覆盖 42 页、目录与内链、语言切换、互引 hreflang 和 sitemap。网页发布不自动修改商店后台或第三方数据设置。
