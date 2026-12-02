# 森 Mori — 手工香水

单页品牌官网，纯静态 HTML。所有样式、脚本与图形（含 SVG 噪点纹理）均内联在 `index.html` 中，无外部依赖、无构建步骤、无后端。

## 本地预览

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 部署

托管于 GitHub Pages，直接从 `main` 分支根目录发布。

- 入口文件：`index.html`
- `.nojekyll`：跳过 Jekyll 处理，加快构建并避免下划线目录被忽略
- 页面内容为王牌示例文案（ICP 备案号、邮箱均为 `.example` 占位）
