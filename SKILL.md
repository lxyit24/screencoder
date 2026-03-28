---
name: screencoder
version: 1.0.0
description: ScreenCoder - 用 MiniMax Vision 分析截图并生成 HTML/CSS 代码。触发词：截图转代码、UI截图生成网页、网页截图转html、发送截图生成代码、这个页面用代码写。
metadata:
  openclaw:
    emoji: "🎨"
    category: "coding"
    tags:
      - screenshot
      - html
      - css
      - vision
      - ui
---

# ScreenCoder 🎨

用 MiniMax Vision 分析截图，一键生成对应的 HTML/CSS 代码。

## 工作流程

1. **接收截图** — 用户发送 UI 截图图片
2. **Vision 分析** — 调用 MiniMax VL 模型识别布局、颜色、字体、间距
3. **代码生成** — 输出 HTML + CSS（默认使用 Tailwind CSS）
4. **交付代码** — 完整可运行的代码块

## 使用方式

发送截图时配合以下指令：

| 指令 | 效果 |
|------|------|
| `截图转代码` | 分析截图生成 HTML + Tailwind CSS |
| `用代码写这个页面` | 同上 |
| `生成响应式版本` | 生成支持移动端的代码 |

## 生成的代码规范

- **HTML**: 语义化标签，结构清晰
- **CSS**: 默认 Tailwind CSS CDN，便于快速使用
- **响应式**: 默认包含 `@media (max-width: 768px)` 适配移动端
- **字体**: 使用系统字体栈或 Google Fonts（如截图中有特殊字体）

## Vision Prompt 模板

分析截图时使用以下 prompt：

```
分析这张 UI 截图，输出：
1. 页面布局结构（header/main/sidebar/footer）
2. 主要组件（按钮/卡片/输入框/导航等）
3. 颜色体系（主色/背景/文字/边框）
4. 字体大小和权重
5. 间距和内边距规律
6. 特殊效果（阴影/圆角/渐变）

请生成对应的 HTML + Tailwind CSS 代码。
```

## 示例输入输出

**输入**: 任意 UI 截图

**输出**:
```html
<!DOCTYPE html>
<html>
<head>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 p-8">
  <!-- 根据截图生成的具体代码 -->
</body>
</html>
```

## 依赖

- MiniMax VL 模型（图片理解）
- MiniMax API（代码生成）

## License

MIT License - Copyright (c) 2026 lxyit24
