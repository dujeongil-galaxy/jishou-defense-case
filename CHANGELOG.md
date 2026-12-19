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

## 2026-12-19 · 统一内容列（导航与正文对齐）

- 新增统一内容列变量 `--shell-w:1140px` 与 `--shell-p:clamp(20px,3vw,40px)`：宽屏下正文有效宽度
  1060px（1140 − 左右各 40px），随视口收缩自动收窄，窄屏回落到两侧 20px / 16px。
- 顶部导航容器 `.nav-inner` 由全宽布局改回 `max-width:var(--shell-w);margin:0 auto`，与正文
  `.wrap` 共用同一居中列，不再通栏铺满；左右内边距同步改用 `var(--shell-p)`，边界像素级一致。
- 修正此前通栏改造遗留的容器不统一问题：`#faq`、`#about` 两个区块此前无宽度约束（宽屏下文字铺满视口），
  现补上 `.wrap` 包裹；`#friend-links` 由 `max-width:800px` 调整为 `var(--shell-w)` 并对齐同一边距。
- 语言区策略不变：宽屏为「中文 / English / 日本語 / 한국어」四个行内文字链接、当前语言下划线高亮，
  「源码」按钮 `margin-left:auto` 贴右且不裁切；≤900px 折叠为 `.lang-btn` 下拉，`≤600px` 导航与正文两侧内边距同为 16px。
- 无头浏览器自检：1674 / 1440 / 1280 / 1100 / 1024 / 960 / 901 / 900 / 760 / 720 / 640 / 390px 全区间
  导航与正文左右边界偏差 0px，无横向溢出，导航单行不折行；四个语言页面同步。

## 2026-12-19 · 封面图尺寸上限（图文比例修正）

- 统一内容列上线后，`.game-cover` 仍是 `width:100%`，封面图随 1060px 内容列被拉到 1060×608，
  视觉压过正文。现为封面图加尺寸上限：`max-width:600px`、`max-height:300px`、`width:calc(100% - 44px)`、
  `object-fit:cover`、`aspect-ratio:616/353`、`border-radius:12px`、`margin:24px auto 0`。
- 效果：宽屏固定在 600×300 并居中，容器再变宽也不再放大；窄屏（含 390px）按比例自适应收缩
  （390px 视口下 312×178.8），不溢出、不变形；左右内边距取 44px（= 卡片正文 22px×2），与正文边距一致。
- 排查同类媒体元素：四页各自仅一处媒体元素（该封面 `<img>`），无 iframe / video / picture 等块级媒体，
  原视频区块是链接卡片（`.video-card`）不含嵌入播放器，友链区块无配图，无需额外限高。
- 无头浏览器自检：1674 / 1280 / 390px 三档，四页封面尺寸分别为 600×300 / 600×300 / 312×178.8，
  居中不贴边，无横向溢出，标题与正文边界仍与导航对齐；`verify-friendlinks` / `verify-friend-cards` /
  `verify-readme-i18n` 三个脚本全部通过。四个语言页面同步修改。
