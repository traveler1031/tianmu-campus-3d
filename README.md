# 天目高级中学 · 3D 校园漫游

基于原有校园项目拆分文件结构，保留原页面结构、3D 渲染与交互逻辑。

## 项目结构

```text
.
├── index.html              # 页面入口
├── campus.webmanifest      # PWA 配置
├── css/
│   └── style.css           # 页面样式与响应式布局
├── js/
│   └── main.js             # 3D 场景、漫游、交互及控制逻辑
└── README.md
```

## 本地预览

建议使用 VS Code 的 Live Server，或任意静态 HTTP 服务器打开项目根目录。不要直接双击 HTML 文件，以避免浏览器对模块、资源或本地请求的限制。

## 部署

项目可部署到 Cloudflare Pages 等静态托管服务，构建命令留空，输出目录设为仓库根目录。

## 说明

本次拆分保留原有功能代码，主要将原先内嵌在 HTML 中的 CSS 和 JavaScript 独立成文件；不包含访客统计后台或访客数据。
