# jichangtizi.pro — 机场梯子指南（手册版 · 纯 HTML + 原生 CSS）

采用全新 **左栏深墨固定导航 + 右侧暖米白纸感工作区 + 朱红强调色** 的文档手册架构，**零构建工具、零外部框架**。所有 CSS、JS、图片与站内页面跳转**严格使用相对路径**，双击 `index.html`（`file://` 协议）或上传至任意静态托管服务均可正常加载与跳转。

## 架构特点

- **左栏固定导航**：桌面端为 `260px` 深墨色固定侧栏（含内嵌搜索框、分组导航 `HOME` / `01`–`06` / 索引与说明、维护日期）；移动端切换为顶部深色窄条 + 纯 CSS `<details>` 抽屉菜单（零 JS）。
- **首页 Bento 布局**：宽幅导览主卡 + 右侧深色站点数据概览与「新手阅读路径」卡；近期更新改为**横向编辑部信息流**（缩略图 + 标题摘要 + 等宽日期列）。
- **文章阅读体验**：宽幅纸感正文卡片 + 顶部**横向快速跳转目录条**（`toc-strip`）+ 重点摘要框 + FAQ 手风琴。
- **视觉配色**：暖米白纸感底色 `#F5F2EB`、深墨侧栏/页脚 `#1B1E24`、朱红主强调 `#C8431A`、松烟绿辅助 `#255E4B`；全站 7 张 SVG 配图与 `images/og-default.png`（1200×630 PNG）已同步换色。

## 本地预览与上线

- **本地预览**：直接双击根目录 [index.html](index.html) 即可通过 `file://` 协议浏览。
- **线上部署**：无需构建，直接将整个目录上传至 Cloudflare Pages / Vercel / Netlify / GitHub Pages / Nginx 静态目录并绑定 `jichangtizi.pro`。
- **新增文章**：复制 [templates/article-template.html](templates/article-template.html) 至对应栏目目录，严格使用相对路径引用资源与内链，并同步更新栏目 `index.html`、`sitemap.xml` 与 `js/site.js`。
