---
name: read-pdf
description: Read PDF files safely on Windows when the model API rejects `document` content blocks. Extracts PDF to UTF-8 text (or PNG pages for scanned PDFs) via Python, then reads the converted file — bypassing the `document` type entirely. Use when the user provides a PDF path, or when Read on a PDF fails with "messages.content.type ... invalid value: `document`".
---

# read-pdf: 在不支持 `document` 类型的 API 下安全读取 PDF

## 背景 / 问题

某些模型 API(如 glm-5.2)的 `messages.content.type` 只支持 `text` / `thinking` / `image` / `tool_use` / `tool_result`,**不支持 `document` 类型**。

而 Claude Code 的 `Read` 工具读取 PDF 时,返回的内容块就是 `document` 类型 → 直接 400 报错:

```
API Error: 400 The parameter `messages.content.type` specified in the request
are not valid: invalid value: `document`, supported values are: `text`,
`thinking`, `image`, `tool_use` and `tool_result`.
```

只要走 `Read` 原生读 PDF,这个错误必然出现,与路径、文件本身无关。

## 解决思路

**绕开 Read 对 PDF 的原生解析**:用 Python 把 PDF 转成纯文本(或图片),再 Read 转换后的文件 —— 此时内容是 `text` 或 `image` 类型,API 支持,不会报错。

依赖:Python + `PyMuPDF`(import 名 `fitz`)。其他可选库:`pdfplumber` / `pypdf`。本 skill 默认用 fitz(质量最好、速度最快、还能渲染图片)。

## 适用环境

- Windows + PowerShell(脚本用 PowerShell 调 Python)
- Python 3.x 已装,且 `python` 命令可用
- 至少安装了 `PyMuPDF`:`pip install PyMuPDF`
  - 若没有,可退回 `pdfplumber` 或 `pypdf`,但扫描件渲染必须用 fitz

## 依赖检测与安装策略(重要)

**默认行为:不自动安装,先检测、再询问、用户同意后才执行。** 安装 Python / pip 包属于会改动系统环境的操作,默认必须先征得用户同意,绝不擅自 `pip install`。

### Step 0a:检测 Python

```powershell
$py = Get-Command python -ErrorAction SilentlyContinue
if (-not $py) { $py = Get-Command py -ErrorAction SilentlyContinue }
if ($py) { "PYTHON: $($py.Source)"; python --version } else { "PYTHON: NOT FOUND" }
```

- **检测到** → 进 Step 0b 检查 PyMuPDF。
- **未检测到** → **不要自动安装**。告知用户并给出手动安装方式,让用户自己选:
  - 推荐:`winget install Python.Python.3.13`(需 winget,通常 Win10/11 自带)
  - 或从 https://www.python.org/downloads/ 下载安装(**安装时勾选 "Add python.exe to PATH"**)
  - 装好后重开终端,重新跑 Step 0a 确认
  - 原因:装 Python 涉及管理员权限、PATH 配置、版本选择,用户可能对安装位置/版本有偏好,不应替其决定。

### Step 0b:检测 PyMuPDF(fitz)

```powershell
python -c "import importlib.util as u; print('fitz:', u.find_spec('fitz') is not None); print('pdfplumber:', u.find_spec('pdfplumber') is not None); print('pypdf:', u.find_spec('pypdf') is not None)"
```

- **`fitz: True`** → 直接进执行流程。
- **`fitz: False` 但 `pdfplumber: True` 或 `pypdf: True`** → 告知用户:可临时退回 pdfplumber/pypdf 处理**文本型** PDF,但**扫描件渲染图片必须用 fitz**,问是否装 fitz。
- **全都没有** → **先询问,同意后才装**。给出选项让用户选:
  - **A. 装到用户环境(推荐,不污染全局)**:`pip install --user PyMuPDF`
  - **B. 装到全局**:`pip install PyMuPDF`
  - **C. 用虚拟环境(最干净,但多一步)**:
    ```powershell
    python -m venv "$env:USERPROFILE\.pdfenv"
    & "$env:USERPROFILE\.pdfenv\Scripts\Activate.ps1"
    pip install PyMuPDF
    # 之后调用要用这个 venv 的 python:$env:USERPROFILE\.pdfenv\Scripts\python.exe
    ```
  - 默认推荐 A(`--user`),开销小、不污染全局、不需要管理员权限。
  - 用户同意后,执行安装命令,**装完再重新跑 Step 0b 确认成功**,再进执行流程。

### 安装策略小结

| 场景 | 默认行为 |
|---|---|
| Python 没装 | 停下来,告知用户手动装,给 winget/官网两种方式 |
| PyMuPDF 没装 | 先问,给 `--user` / 全局 / venv 三选项,推荐 `--user`,同意后装并验证 |
| 临时可用 pdfplumber/pypdf 顶替 | 告知用户可顶替文本提取,但扫描件仍需 fitz,让用户决定 |
| 用户拒绝安装 | 改用其他路径(如让用户自己用 PDF 阅读器另存为 txt,或截图发图) |

## 执行流程

### Step 1:验证文件 & 探测 PDF 类型

```powershell
$code = @'
import fitz, sys
p = r"<PDF绝对路径>"
try:
    doc = fitz.open(p)
except Exception as e:
    print("OPEN_ERROR:", e); sys.exit(0)
print("encrypted:", doc.is_encrypted)
print("needs_pass:", doc.needs_pass)
print("page_count:", doc.page_count)
total_text = 0
for pg in doc:
    total_text += len(pg.get_text().strip())
print("TOTAL_TEXT_CHARS:", total_text)
img_cnt = sum(len(pg.get_images()) for pg in doc)
print("TOTAL_IMAGES:", img_cnt)
'@
$tmp = "$env:TEMP\pdf_probe.py"
Set-Content -LiteralPath $tmp -Value $code -Encoding utf8
python $tmp
```

判断分支:
- `encrypted: True` 且 `needs_pass: 1` → PDF 有密码,先问用户密码或放弃
- `TOTAL_TEXT_CHARS` > 100 → **文本型 PDF**,走 Step 2
- `TOTAL_TEXT_CHARS` 很少(几乎为 0)且 `TOTAL_IMAGES` > 0 → **扫描件/图片型 PDF**,走 Step 3

### Step 2:文本型 PDF → 提取为 `.txt`

⚠️ **关键坑**:Windows 控制台默认 GBK 编码,直接 `print` 含 `\xa0`、emoji、生僻字的中文会触发 `UnicodeEncodeError`。**不要 print 中文内容,直接写 UTF-8 文件**。

```powershell
$code = @'
import fitz
p = r"<PDF绝对路径>"
doc = fitz.open(p)
out = []
for i, pg in enumerate(doc):
    out.append(f"\n===== PAGE {i+1} =====\n")
    out.append(pg.get_text())
text = "".join(out)
out_path = r"<输出txt绝对路径>"
with open(out_path, "w", encoding="utf-8") as f:
    f.write(text)
print("WROTE:", out_path)
print("CHARS:", len(text))
'@
$tmp = "$env:TEMP\pdf_extract.py"
Set-Content -LiteralPath $tmp -Value $code -Encoding utf8
python $tmp
```

然后用 Read 工具读 `out_path`(此时是 `text` 类型,安全)。

### Step 3:扫描件 PDF → 渲染为 PNG 图片

```powershell
$code = @'
import fitz
p = r"<PDF绝对路径>"
doc = fitz.open(p)
out_dir = r"<输出目录绝对路径>"
import os
os.makedirs(out_dir, exist_ok=True)
for i, pg in enumerate(doc):
    pix = pg.get_pixmap(dpi=150)  # 150dpi 够清晰且不会太大;扫描件可提到 200
    out_path = os.path.join(out_dir, f"page_{i+1:03d}.png")
    pix.save(out_path)
    print(f"saved {out_path}")
'@
$tmp = "$env:TEMP\pdf_render.py"
Set-Content -LiteralPath $tmp -Value $code -Encoding utf8
python $tmp
```

然后用 Read 工具逐张读 PNG(此时是 `image` 类型,安全)。页数多时分批读,避免一次性图过大。

## 输出路径建议

- 文本:`<同目录>\<原文件名>_extracted.txt`
- 图片:`<同目录>\<原文件名>_pages\page_NNN.png`
- 探测/提取脚本:写到 `$env:TEMP\` 即可,不必保留

## 注意事项

1. **路径含中文/空格**:PowerShell 用 `Set-Content -LiteralPath`,Python 字符串用 `r"..."` 原始字符串。
2. **GBK 编码坑**:Windows 控制台 print 中文必崩,统一"写 UTF-8 文件 + Read 读取",不要 print 正文。
3. **大文件**:`Read` 对超过 10 页的 PDF 需要 `pages` 参数 —— 但本 skill 走 Python 提取,不受此限制,可以一次性提取全量文本。
4. **加密 PDF**:先探测,解不开就告知用户,不要硬试。
5. **Python / 库缺失**:按上方"依赖检测与安装策略"执行 —— 默认不自动安装,先检测、询问、用户同意后再装,推荐 `pip install --user PyMuPDF`。退回方案用 `pdfplumber` 提取文本(但无法渲染图片,扫描件处理不了)。
6. **清理临时文件**:提取出的 `.txt` / 图片目录,询问用户是否需要保留;不需要可删。

## 一句话总结

> Read 读 PDF = `document` 类型 = 当前 API 必报 400。
> 解法:Python(fitz)把 PDF → `.txt`(文本型)或 `.png`(扫描型),再 Read 转换后的文件,内容变成 `text`/`image`,绕开限制。
