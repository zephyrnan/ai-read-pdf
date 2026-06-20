# read-pdf

一个 Claude Code skill，用于在不支持 `document` 类型的模型 API 下安全读取 PDF 文件。

## 问题背景

某些模型 API（如 glm-5.2）的 `messages.content.type` 只支持 `text` / `thinking` / `image` / `tool_use` / `tool_result`，**不支持 `document` 类型**。

Claude Code 的 `Read` 工具读取 PDF 时返回的内容块是 `document` 类型，直接导致 400 报错：

```
API Error: 400 The parameter `messages.content.type` specified in the request
are not valid: invalid value: `document`, supported values are: `text`,
`thinking`, `image`, `tool_use` and `tool_result`.
```

## 解决方案

**绕开 Read 对 PDF 的原生解析**：用 Python（PyMuPDF/fitz）把 PDF 转成纯文本或图片，再读取转换后的文件。

- **文本型 PDF** → 提取为 `.txt`（`text` 类型，API 支持）
- **扫描件 PDF** → 渲染为 `.png`（`image` 类型，API 支持）

## 适用环境

- Windows + PowerShell
- Python 3.x
- PyMuPDF（`pip install PyMuPDF`）

## 功能特性

- 自动检测 Python 和 PyMuPDF 是否已安装
- 自动探测 PDF 类型（文本型/扫描件/加密）
- 不自动安装依赖，先询问用户同意
- 支持中文路径和文件名
- UTF-8 编码输出，避免 Windows GBK 编码问题

## 安装依赖

```powershell
pip install PyMuPDF
```

## 使用方法

将 `SKILL.md` 文件放到 Claude Code 的 skills 目录下：

```
~/.claude/skills/read-pdf/SKILL.md
```

当 Claude Code 遇到 PDF 文件时，会自动使用此 skill 进行处理。

## 工作流程

1. **检测环境**：验证 Python 和 PyMuPDF 是否可用
2. **探测 PDF**：分析 PDF 类型（文本型/扫描件/加密）
3. **转换文件**：
   - 文本型 → 提取为 UTF-8 `.txt` 文件
   - 扫描件 → 渲染为 150 DPI PNG 图片
4. **读取内容**：使用 `Read` 工具读取转换后的文件

## 许可证

MIT
