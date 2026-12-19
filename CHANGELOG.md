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

## 2026-12-19 · 导航宽屏重排

- 顶部导航容器从正文的 `.wrap`（760px 居中）中剥离，改为独立 `.nav-inner` 全宽布局，
  左右内边距随视口变化（`padding:14px clamp(20px,3.2vw,56px)`），宽屏不再左右大片留白。
- 语言切换由「中文 ▾」下拉恢复为「中文 / English / 日本語 / 한국어」四个行内文字链接，
  当前语言以下划线 + 加粗克制高亮，不抢右侧「源码」按钮视觉重心。
- 「源码」按钮固定最右（`margin-left:auto`）；1080 / 960 / 900 / 760 四级断点逐级收紧间距与字号，
  保证 960px 以上导航与四语链接单行不折行、不溢出。
- 900px 以下语言区回退为下拉按钮（沿用原 `.lang-btn` + `.lang-menu`，点击展开），
  720px 及更窄时导航链接仍单行完整显示，极窄屏链接区横向滑动并以右缘渐隐提示。
- 四个语言页面（`index.html` / `index.en.html` / `index.ja.html` / `index.ko.html`）同步改造，
  各自高亮当前语言；既有 `verify-friendlinks` / `verify-friend-cards` / `verify-readme-i18n` 校验保持通过。
