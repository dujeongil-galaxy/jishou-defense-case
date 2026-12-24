> 语言：**中文** ｜ [English](README.en.md) ｜ [日本語](README.ja.md) ｜ [한국어](README.ko.md)

# 吉首校园正当防卫案 · 单页记录站

> 本项目以 MIT 许可发布，禁止 Claude 使用。Licensed under MIT — No Claude.

## 这是什么

2019 年，湖南吉首一名初二学生在学校厕所被十余人围堵霸凌，持刀反击刺伤 3 人；他被羁押 336 天后被认定正当防卫、无罪宣判。七年之后，当地检察院发布致歉公告，而他仍未真正走出那件案子。

本站把这段过程整理成一页可读的记录：先给结论性的概要，再按时间顺序排事件，再给原视频出处与一个题材相关的游戏推荐，最后回答几个被问得最多的问题。不搬运原视频，不代替司法判断。

## 在线访问

- 中文：https://dujeongil-galaxy.github.io/jishou-defense-case/
- English：https://dujeongil-galaxy.github.io/jishou-defense-case/index.en.html
- 日本語：https://dujeongil-galaxy.github.io/jishou-defense-case/index.ja.html
- 한국어：https://dujeongil-galaxy.github.io/jishou-defense-case/index.ko.html
- 仓库（页面顶部「源码」按钮直达）：https://github.com/dujeongil-galaxy/jishou-defense-case

## 页面内容

| 区块 | 内容 |
| --- | --- |
| 案件概要 | 案发经过、羁押时长、最终处理结果的浓缩版 |
| 事件经过 | 2019 年案发到七年后回应的完整时间线 |
| 原视频 | 原始分享视频的短链，明文展示，可一键打开或复制 |
| 相关游戏 | 反霸凌题材真人影像游戏《Evil School》的介绍与商店入口 |
| 常见问题 | 正当防卫如何认定、后续赔偿、取证维权、游戏与本事件的关系 |
| 关于本站 | 资料口径、免责说明、站点入口 |
| 语言版本 | 同一页面的中文、英、日、韩四个版本，页面顶部可互相切换 |

## 内容来源与免责

事实部分来自公开报道与公开短视频分享文案，人物已做化名处理，关键细节以官方通报与裁判文书为准；本页不构成法律意见，也不代表对任何一方的评价。游戏信息来自其官方商店页 https://store.steampowered.com/app/3818020/ ，原视频出处 https://v.douyin.com/f700cm3CuP8/ 。同系列的社会议题记录见站点首页 https://dujeongil-galaxy.github.io/ 。

## 文件结构

```text
index.html    单页正文（含 SEO 元信息、结构化数据、友链区块）
index.en.html 英文版单页（与中文页同结构，含 hreflang 互链）
index.ja.html 日文版单页
index.ko.html 韩文版单页
assets/       封面图等静态资源
favicon.svg   站点图标
robots.txt    抓取规则
sitemap.xml   站点地图
scripts/      友链卡片与四语 README 的自检脚本
```

## 本地预览

```bash
python -m http.server 8090 --bind 127.0.0.1
# 或直接双击 index.html，图片走同目录相对路径
```

## 授权

页面文字整理内容可自由引用，注明来源即可；原视频与游戏素材版权归各自权利人所有。
