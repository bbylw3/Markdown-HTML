# Converter Pro - Markdown & HTML 双向转换器

一个极简、安全、功能强大的 Markdown 与 HTML 双向转换工具。它采用现代化的 Web 技术构建，提供优雅的 UI 交互和实时的转换体验。

## 🌟 核心特性

-   **双向转换**: 支持 Markdown 到 HTML 以及 HTML 到 Markdown 的无缝互转。
-   **双模式编辑器**:
    -   **代码模式**: 专为开发者设计，支持实时双栏预览。
    -   **富文本模式**: 基于 Quill.js，提供所见即所得的编辑体验。
-   **安全性 (Security First)**:
    -   内置强大的 HTML 清洗（Sanitize）逻辑，防止 XSS 攻击。
    -   严格的 内容安全策略 (CSP) 配置。
-   **现代 UI 设计**: 采用 Glassmorphism（毛玻璃）设计风格，提供极致的视觉体验。
-   **实时响应**: 300ms 智能防抖实时预览。
-   **便捷操作**: 支持一键复制 HTML/Markdown 内容，智能同步不同编辑模式。

## 🛠️ 技术栈

-   **核心逻辑**: 原生 JavaScript (ES6+)
-   **Markdown 解析**: [Marked.js](https://marked.js.org/)
-   **HTML 转 MD**: [Turndown](https://github.com/mixmark-io/turndown)
-   **富文本编辑**: [Quill.js](https://quilljs.com/)
-   **样式**: 现代 CSS (Custom Properties, Backdrop-filter, Flexbox/Grid)

## 🚀 快速开始

该项目是一个纯前端应用，无需安装复杂的依赖环境。

### 直接运行
1. 克隆或下载本仓库。
2. 在浏览器中打开 `index.html` 即可开始使用。

### 本地开发预览
推荐使用简单的静态服务器运行，例如 Python：

```bash
python -m http.server 8000
```
然后访问 `http://localhost:8000`。

## 🛡️ 安全特性说明

本工具在设计时高度重视安全性：
1.  **输入清洗**: 所有输入的 HTML 内容在渲染前都会通过 `sanitizeHtml` 函数处理，移除 `script`, `iframe`, `on*` 事件属性等潜在危险标签和属性。
2.  **CSP 策略**: 页面配置了严格的 `Content-Security-Policy`，仅允许受信任的 CDN 资源加载。
3.  **Nonce 机制**: 内部脚本执行受 Nonce 保护，防止内联脚本注入。

## 📄 许可证

MIT License
