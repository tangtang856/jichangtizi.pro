# 纯 HTML 文章模板维护说明

本项目为 **纯静态 HTML + 原生 CSS**（无 Astro / Node / 打包工具依赖），双击 `index.html` 即可在本地 `file://` 协议直接浏览。

## 新增一篇文章

1. 复制 [article-template.html](article-template.html) 到目标栏目目录（例如 `blog/new-post.html`、`ceping/new-review.html`、`zhishiku/new-topic.html` 或 `jiaocheng/new-guide.html`）。
2. 修改 `<title>`、`meta description`、`canonical`、正文与发布/更新时间。
3. **路径规范**：所有 CSS、JS、图片及站内链接必须严格使用相对路径：
   - 根目录页面（如 `index.html`、`about.html`）：`css/style.css`、`images/...`、`tuijian/index.html`
   - 一级子目录页面（如 `blog/xxx.html`、`tuijian/index.html`）：`../css/style.css`、`../images/...`、`../index.html`
   - **禁止**使用 `/` 开头的根绝对路径。
4. 在对应栏目的 `index.html` 列表与 `sitemap.xml` 中追加新文章入口；如需纳入站内搜索，在 `js/site.js` 的 `INDEX_DATA` 数组中添加一条记录。
