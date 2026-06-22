# read-unsupported-input

一个 Claude Code skill,用于**当模型 API 拒绝非文本输入(PDF / 图片)报 400 时**,安全读取这些文件。

## 问题背景(统一根因)

Claude Code 处理 PDF 和图片时,会把内容打包成**非 text 类型**的消息块发给模型 API:

- PDF → `document` 类型
- 图片 → `image` 类型

很多第三方/国产模型 API(如 glm-5.2 等)不接受这些类型,直接 400:

| 报错 | 含义 | 触发 |
|---|---|---|
| `invalid value: 'document'` | 不支持 document 类型 | 拖/Read 了 PDF |
| `Model only support text input` | 模型只吃纯文本,连图片都不要 | 拖了图片,且模型是多模态缺失的纯文本模型 |

本质都是:**拖进去的文件被转成模型不支持的 `content.type`,然后报 400。**

## 解决方案(统一)

绕开 Claude Code 对 PDF/图片的原生解析,把输入转成模型能接受的形式,再 Read 转换后的文件:

- **文本型 PDF** → Python(fitz)提取成 `.txt` → `text` 类型,安全
- **扫描件 PDF** → Python(fitz)渲染成 PNG → `image` 类型(前提:模型支持 image)
- **图片(文字型)** → OCR 引擎转成 `.txt` → `text` 类型,任何模型都安全。OCR 引擎四选一(按优先级):PaddleOCR > easyocr > Windows.Media.Ocr > Tesseract
- **图片(看图型)** → 纯文本模型无解,只能换多模态模型

## 适用环境

- Windows 10/11 + PowerShell
- Python 3.x + PyMuPDF(`pip install PyMuPDF`)——处理 PDF
- OCR 引擎(图片用,四选一,缺了 skill 会引导检测和安装):
  - **PaddleOCR**(推荐,中文最准):`pip install --user paddleocr paddlepaddle`
  - **easyocr**(次选):`pip install --user easyocr`
  - **Windows.Media.Ocr**(Win10/11 自带,但**需装对应语言 OCR 包**,很多机器没装)
  - **pytesseract + Tesseract exe**(兜底,引擎要单独装)

## 功能特性

- **按报错自动路由**:看报错关键词决定走 PDF 流程还是图片流程
- 自动检测 Python / PyMuPDF / 备选库(pdfplumber、pypdf)是否已安装
- 自动探测 PDF 类型(文本型 / 扫描件 / 加密)
- 图片先判断"读字"还是"看图",读字走 OCR(四引擎按优先级选),看图提示换模型
- **OCR 四引擎回退**:PaddleOCR → easyocr → Windows.Media.Ocr → Tesseract,哪个装了走哪个,全都没有就引导安装
- **不自动安装依赖,先询问用户同意**(推荐 `pip install --user`,不污染全局)
- 支持中文路径和文件名
- UTF-8 编码输出,避免 Windows GBK 编码问题

## 安装

把整个 `read-unsupported-input/` 文件夹放到 Claude Code 的 skills 目录:

```
~/.claude/skills/read-unsupported-input/SKILL.md
```

重启 Claude Code 即生效。

## 安装依赖(可选,缺了 skill 会引导)

```powershell
pip install --user PyMuPDF              # 处理 PDF 用
pip install --user paddleocr paddlepaddle  # 图片 OCR 用(推荐,中文最准)
```

> 图片 OCR 也可用 easyocr、Windows.Media.Ocr(需语言包)、或 Tesseract,skill 会按优先级自动检测并回退。

## 使用方法

直接把 PDF / 图片路径发给 Claude,或拖文件进终端。Claude 会:

1. 看报错类型(`document` / `only text input`)判断走哪条流程
2. 检测依赖,缺失时先问再装
3. PDF:探测类型 → 提取 txt 或渲染 PNG → Read
4. 图片:判断读字/看图 → OCR 转 txt(四引擎回退)→ Read;看图型提示换多模态模型

### 首次使用建议(避免被打断)

如果机器没装 PyMuPDF / OCR 库,skill 会**停下来问你装不装**,选同意就行(默认 `--user` 不污染全局)。不想中途被打断的话,第一次用建议先手动跑一遍把依赖装好:

```powershell
pip install --user PyMuPDF                  # PDF 必装
pip install --user paddleocr paddlepaddle   # 图片 OCR 推荐(中文最准);不装的话也会引导
```

装完就不会在处理文件时被打断了。

> ⚠️ **拖文件进终端会触发 400 报错**(Claude Code 在 skill 接管前就把文件塞进消息了)。**正确用法是把文件路径用文字发给 Claude**,例如 `C:\Users\xxx\Desktop\file.pdf`,而不是拖拽。

## 工作流程

### PDF
1. 检测 Python + PyMuPDF
2. 探测 PDF(加密 / 文本型 / 扫描件)
3. 文本型 → UTF-8 `.txt`;扫描件 → 150 DPI PNG(若模型支持 image)
4. Read 转换后的文件

### 图片
1. 判断"读字"还是"看图"
2. 读字 → 检测 OCR 引擎(PaddleOCR > easyocr > Win OCR > Tesseract)→ 转 UTF-8 `.txt` → Read
3. 看图 + 纯文本模型 → 提示换多模态模型

## 许可证

MIT
