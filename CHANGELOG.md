# 变更记录

## 2026-12-19 · 建站

- 单页上线：案件概要、事件经过、原视频、相关游戏、常见问题、关于本站。
- 补齐 SEO：canonical、Open Graph、Twitter Card、JSON-LD（Article / FAQPage / BreadcrumbList）、
  `robots.txt`、`sitemap.xml`、`favicon.svg`、`.nojekyll`。
- 四语 README（中文默认，英/日/韩为独立页面，互相超链接）。
- 接入站点统一友链卡片区块，纳入 `dujeongil-galaxy.github.io` 的 `friendlinks.json` 真源。

## 2026-12-19 · 去重与多语页面

- 顶部导航 CTA 由「Steam 推荐」改为「源码」，指向 GitHub 仓库，去掉与「相关游戏」板块重复的入口；
  Steam 商店入口仅保留在「相关游戏」卡片内。
- 新增英/日/韩三个独立页面 `index.en.html`、`index.ja.html`、`index.ko.html`，与中文页同结构，
  顶部语言切换互链，并补齐 `hreflang`（含 `x-default`）、canonical、`og:url`、`og:locale` 与 JSON-LD `inLanguage`。
- `sitemap.xml` 收录四语页面并附 `xhtml:link` 语言对照。
- 四语 README 同步补充四语页面入口与文件结构说明。
