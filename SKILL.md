---
name: read-unsupported-input
description: Read files (PDF / images) safely when the model API rejects non-text content blocks with 400 errors. Routes by error type — `invalid value: 'document'` means PDF; `Model only support text input` means image on a text-only model. Bypasses both by converting the input to UTF-8 text (via Python PyMuPDF for PDF, Windows.Media.Ocr for images) or to PNG (for scanned PDFs), then Read-ing the converted file. Use when the user provides a PDF/image path, drags a file into the terminal and gets a 400, or Read on a file fails with a content-type error.
---

# read-unsupported-input: 当模型 API 拒绝非文本输入时,安全读取 PDF / 图片

## 背景 / 问题(统一的根因)

Claude Code 处理 PDF 和图片时,会把内容打包成 **非 text 类型**的消息块发给模型 API:

- PDF → `document` 类型
- 图片 → `image` 类型

但**很多第三方/国产模型 API(如 glm-5.2 等)不接受这些类型**,于是在入口直接 400:

| 报错关键词 | 含义 | 触发场景 |
|---|---|---|
| `invalid value: 'document'` | 模型不支持 `document` 类型 | 拖/Read 了 PDF |
| `Model only support text input` | 该模型**只吃纯文本**,连图片都不要 | 拖了图片,且模型是多模态缺失的纯文本模型 |

**本质是同一个问题:拖进去的文件被转成模型不支持的 `content.type`,然后报 400。** 重试、换路径、换文件都没用——必须绕开非 text 类型。

## 解决思路(统一)

**绕开 Claude Code 对 PDF/图片的原生解析**,把输入转成模型能接受的形式,再 Read 转换后的文件:

- **文本型 PDF** → Python(fitz)提取成 `.txt` → Read 读 txt(`text` 类型,安全)
- **扫描件 PDF** → Python(fitz)渲染成 PNG → Read 读 png(`image` 类型,**前提:模型支持 image**)
- **图片(文字型)** → OCR 引擎转成 `.txt` → Read 读 txt(`text` 类型,任何模型都安全)。OCR 引擎优先级:PaddleOCR > easyocr > Windows.Media.Ocr > Tesseract
- **图片(看图型,需要"看"颜色/UI/实物)** → 当前模型若不支持 image,**无解,只能换多模态模型**

## 适用环境

- Windows 10/11 + PowerShell
- Python 3.x(`python` 可用)+ `PyMuPDF`(import 名 `fitz`)——处理 PDF 用
- OCR 引擎(图片用,四选一,缺了按"依赖检测与安装策略"先问再装):
  - **PaddleOCR**(推荐,中文最准):`pip install --user paddleocr paddlepaddle`
  - **easyocr**(次选):`pip install --user easyocr`
  - **Windows.Media.Ocr**(Win10/11 自带组件,但**需装对应语言 OCR 包**,很多机器没装)
  - **pytesseract + Tesseract exe**(兜底,引擎要单独装)
- 模型若支持 `image` 类型,扫描件 PDF 才能走"渲染成 PNG"这条路;纯文本模型只能走 OCR→txt

## 依赖检测与安装策略(重要)

**默认行为:不自动安装,先检测、再询问、用户同意后才执行。** 安装 Python / pip 包属于会改动系统环境的操作,默认必须先征得用户同意,绝不擅自 `pip install`。

### Step 0a:检测 Python

```powershell
$py = Get-Command python -ErrorAction SilentlyContinue
if (-not $py) { $py = Get-Command py -ErrorAction SilentlyContinue }
if ($py) { "PYTHON: $($py.Source)"; python --version } else { "PYTHON: NOT FOUND" }
```

- **检测到** → 进 Step 0b。
- **未检测到** → **不要自动安装**。告知用户并给出手动方式,让用户自己选:
  - 推荐:`winget install Python.Python.3.13`(Win10/11 通常自带 winget)
  - 或 https://www.python.org/downloads/ 下载安装(**安装时勾选 "Add python.exe to PATH"**)
  - 装好后重开终端,重新跑 Step 0a 确认

### Step 0b:检测 PyMuPDF(fitz)及备选库

```powershell
python -c "import importlib.util as u; print('fitz:', u.find_spec('fitz') is not None); print('pdfplumber:', u.find_spec('pdfplumber') is not None); print('pypdf:', u.find_spec('pypdf') is not None)"
```

- **`fitz: True`** → PDF 处理就绪。
- **`fitz: False` 但 `pdfplumber: True` / `pypdf: True`** → 告知用户:可临时顶替**文本型** PDF 提取,但**扫描件渲染必须 fitz**,问是否装 fitz。
- **全都没有** → **先询问,同意后才装**。给选项:
  - **A. 装到用户环境(推荐)**:`pip install --user PyMuPDF`
  - **B. 装到全局**:`pip install PyMuPDF`
  - **C. venv(最干净,多一步)**:
    ```powershell
    python -m venv "$env:USERPROFILE\.pdfenv"
    & "$env:USERPROFILE\.pdfenv\Scripts\Activate.ps1"
    pip install PyMuPDF
    # 之后调用用 $env:USERPROFILE\.pdfenv\Scripts\python.exe
    ```
  - 默认推荐 A(`--user`,不污染全局、无需管理员)。
  - 用户同意后执行安装,**装完重新跑 Step 0b 验证成功**,再继续。

### Step 0c:检测 OCR 引擎(图片用,四选一)

```powershell
# Python OCR 库
python -c "import importlib.util as u; print('paddleocr:', u.find_spec('paddleocr') is not None); print('easyocr:', u.find_spec('easyocr') is not None); print('pytesseract:', u.find_spec('pytesseract') is not None)"
# Tesseract exe
$t = Get-Command tesseract -ErrorAction SilentlyContinue; if ($t) { "tesseract: $($t.Source)" } else { "tesseract: NOT FOUND" }
# Windows OCR 语言包(看 winmd 是否存在)
"WinOCR winmd exists: $(Test-Path "$env:windir\System32\WinMetadata\Windows.Media.Ocr.winmd")"
```

判断:
- `paddleocr: True` → 首选,进 B2
- `easyocr: True` → 进 B3
- `WinOCR winmd exists: True` → 进 B4(运行时再确认引擎能创建,有些机器 winmd 在但没语言包,引擎为 null,届时回退 B2/B3)
- `tesseract: <路径>` 且 `pytesseract: True` → 进 B5
- **全都没有** → **先问用户装哪个**,推荐顺序:**PaddleOCR > easyocr > Windows OCR 语言包 > Tesseract**。给安装命令:
  - PaddleOCR:`pip install --user paddleocr paddlepaddle`(纯 pip,中文最准,首选)
  - easyocr:`pip install --user easyocr`(纯 pip,更轻,中文尚可)
  - Windows OCR 语言包:设置 → 语言 → 添加语言 → 勾"光学字符识别"(免装 Python 库)
  - Tesseract:装 exe(https://github.com/UB-Mannheim/tesseract/wiki)+ `pip install --user pytesseract`
- 用户同意后装,**装完重新跑 Step 0c 验证**,再继续。

### 安装策略小结

| 场景 | 默认行为 |
|---|---|
| Python 没装 | 停下,告知用户手动装,给 winget / 官网两种方式 |
| PyMuPDF 没装 | 先问,给 `--user` / 全局 / venv 三选项,推荐 `--user`,同意后装并验证 |
| 有 pdfplumber/pypdf 顶替 | 告知可顶替文本提取,但扫描件仍需 fitz,让用户决定 |
| OCR 引擎全都没有 | 先问装哪个,推荐 PaddleOCR > easyocr > Win OCR 语言包 > Tesseract,同意后装并验证 |
| 用户拒绝安装 | 改走其他路径(PDF 阅读器另存为 txt / 图片手动转文字 / 换多模态模型) |

## 执行流程 A:PDF

### A1. 探测 PDF 类型(加密?文本?扫描?)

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
- `TOTAL_TEXT_CHARS` > 100 → **文本型 PDF**,走 A2
- `TOTAL_TEXT_CHARS` 很少(几乎为 0)且 `TOTAL_IMAGES` > 0 → **扫描件**,走 A3

### A2. 文本型 PDF → 提取为 `.txt`

⚠️ **关键坑**:Windows 控制台默认 GBK,`print` 含 `\xa0`、emoji、生僻字的中文会触发 `UnicodeEncodeError`。**不要 print 中文,直接写 UTF-8 文件**。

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

然后用 Read 工具读 `out_path`(此时是 `text` 类型,任何模型都安全)。

### A3. 扫描件 PDF → 渲染为 PNG

⚠️ **前提:当前模型必须支持 `image` 类型**。若模型报 `Model only support text input`(纯文本模型),扫描件 PDF 无法走这条路——只能逐页渲染成 PNG 后**再 OCR 成 txt**(见执行流程 B),或换多模态模型。

```powershell
$code = @'
import fitz, os
p = r"<PDF绝对路径>"
doc = fitz.open(p)
out_dir = r"<输出目录绝对路径>"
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

然后用 Read 工具逐张读 PNG(`image` 类型)。页数多时分批,避免一次性图过大。
若模型不支持 image,把每张 PNG 走流程 B 的 OCR 转成 txt 再读。

## 执行流程 B:图片

### B0. 先判断:这张图需要"读字"还是"看图"?

- **读字**(截图、文档照片、表格、代码图)→ 走 OCR(B1),任何模型都安全
- **看图**(UI 样式、照片、配色、实物识别、布局)→ 当前模型若不支持 `image`,**无解,只能换多模态模型**

### B1. 选 OCR 引擎(按优先级检测,哪个可用走哪个)

图片里的"文字"是像素,Python 自己看不懂,必须靠 OCR 引擎把像素→文字。**先检测本机有哪些 OCR 能力,再选路:** 没装的就按"依赖检测与安装策略"先问再装。

**OCR 引擎优先级**(识别质量从高到低,中文场景):

1. **PaddleOCR**(Python 库,纯 pip,中文最准)—— 首选
2. **easyocr**(Python 库,纯 pip,中文尚可)—— 次选,装得更轻
3. **Windows.Media.Ocr**(Win10/11 系统自带,**需装 OCR 语言包**)—— 免装 Python 库,但很多机器缺语言包
4. **pytesseract + Tesseract exe**(引擎要单独装 exe)—— 最后兜底

**检测脚本(一次性查全部):**

```powershell
# 1) Python OCR 库
python -c "import importlib.util as u; print('paddleocr:', u.find_spec('paddleocr') is not None); print('easyocr:', u.find_spec('easyocr') is not None); print('pytesseract:', u.find_spec('pytesseract') is not None)"

# 2) Tesseract 引擎 exe
$t = Get-Command tesseract -ErrorAction SilentlyContinue; if ($t) { "tesseract: $($t.Source)" } else { "tesseract: NOT FOUND" }

# 3) Windows OCR 语言包是否装了(看 winmd 是否存在 + 注册表)
$winmd = "$env:windir\System32\WinMetadata\Windows.Media.Ocr.winmd"
"WinOCR winmd exists: $(Test-Path $winmd)"
```

判断:
- `paddleocr: True` → 直接走 **B2**(PaddleOCR)
- `easyocr: True` → 走 **B3**(easyocr)
- `WinOCR winmd exists: True` 且引擎能创建 → 走 **B4**(Windows OCR)
- `tesseract: <路径>` 且 `pytesseract: True` → 走 **B5**(Tesseract)
- **全都没有** → 按"依赖检测与安装策略"问用户装哪个,推荐顺序:**PaddleOCR > easyocr > Windows OCR 语言包 > Tesseract**

### B2. PaddleOCR(推荐,中文最准)

**装(先问用户):**
```powershell
pip install --user paddleocr paddlepaddle
```

**OCR 脚本**(写 UTF-8 文件,别 print 中文):
```powershell
$code = @'
from paddleocr import PaddleOCR
import sys
img = r"<图片绝对路径>"
out_path = r"<输出txt绝对路径>"
ocr = PaddleOCR(use_angle_cls=True, lang="ch", show_log=False)
result = ocr.ocr(img, cls=True)
lines = []
if result and result[0]:
    for box, (txt, conf) in result[0]:
        lines.append(txt)
text = "\n".join(lines)
with open(out_path, "w", encoding="utf-8") as f:
    f.write(text)
print("WROTE:", out_path)
print("CHARS:", len(text))
print("LINES:", len(lines))
'@
$tmp = "$env:TEMP\ocr_paddle.py"
Set-Content -LiteralPath $tmp -Value $code -Encoding utf8
python $tmp
```

首次运行会自动下载模型(约几十 MB,联网),之后离线可用。

### B3. easyocr(次选,装得更轻)

**装(先问用户):**
```powershell
pip install --user easyocr
```

**OCR 脚本:**
```powershell
$code = @'
import easyocr
img = r"<图片绝对路径>"
out_path = r"<输出txt绝对路径>"
reader = easyocr.Reader(["ch_sim", "en"], gpu=False)  # 无 GPU 用 cpu
result = reader.readtext(img, detail=0)
text = "\n".join(result)
with open(out_path, "w", encoding="utf-8") as f:
    f.write(text)
print("WROTE:", out_path)
print("CHARS:", len(text))
'@
$tmp = "$env:TEMP\ocr_easy.py"
Set-Content -LiteralPath $tmp -Value $code -Encoding utf8
python $tmp
```

首次运行下载模型(中文 `ch_sim` 模型较大,约 100MB+)。

### B4. Windows.Media.Ocr(系统自带,需语言包)

⚠️ **前提:`Windows.Media.Ocr.winmd` 存在 + 系统装了对应语言 OCR 包**。很多精简版 Win / 未装语言包的机器此路不通,检测不到就回退到 B2/B3。

**装 OCR 语言包(手动,用户自己操作):**
- 设置 → 时间和语言 → 语言和区域 → 添加语言 → 勾选"光学字符识别"下载
- 或管理员 PowerShell:`Install-Language zh-CN -CopyToSettings`(再进设置勾 OCR)

**OCR 脚本**(注意:PowerShell 5.1 加载 WinRT 的语法和 PS7 不同,5.1 用 `[Ns, Assembly, ContentType=Ns]` 形式;若报 `Unable to find type`,说明 WinRT 未加载或缺语言包,回退 B2/B3):

```powershell
$imgPath = "C:\Users\hhn\Desktop\xxx.png"
$outPath = "C:\Users\hhn\Desktop\xxx_ocr.txt"

Add-Type -AssemblyName System.Runtime.WindowsRuntime
$asTaskGeneric = ([System.WindowsRuntimeSystemExtensions].GetMethods() | Where-Object {
    $_.Name -eq 'AsTask' -and $_.GetParameters().Count -eq 1 -and
    $_.GetParameters()[0].ParameterType.Name -eq 'IAsyncOperation`1'
})[0]
function Await($Op, $T) {
    $m = $asTaskGeneric.MakeGenericMethod($T)
    $t = $m.Invoke($null, @($Op))
    $t.Wait(-1) | Out-Null
    $t.Result
}

[Windows.Storage.StorageFile, Windows.Storage, ContentType=Windows.Storage] | Out-Null
[Windows.Media.Ocr.OcrEngine, Windows.Media.Ocr, ContentType=Windows.Media.Ocr] | Out-Null

$dir  = Split-Path $imgPath -Parent
$name = Split-Path $imgPath -Leaf
$folder = Await ([Windows.Storage.StorageFolder]::GetFolderFromPathAsync($dir)) ([Windows.Storage.StorageFolder])
$file   = Await ($folder.GetFileAsync($name)) ([Windows.Storage.StorageFile])
$stream = Await ($file.OpenAsync([Windows.Storage.FileAccessMode]::Read)) ([Windows.Storage.Streams.IRandomAccessStream])

$engine = [Windows.Media.Ocr.OcrEngine]::TryCreateFromUserProfileLanguages()
if ($null -eq $engine) {
    $avail = ([Windows.Media.Ocr.OcrEngine]::AvailableRecognizerLanguages | ForEach-Object { $_.LanguageTag }) -join ', '
    Write-Output "NO_ENGINE. Available langs: $avail"
    Write-Output ">> Windows OCR 语言包未装,回退到 B2(PaddleOCR)或 B3(easyocr)"
    exit 1
}
$result = Await ($engine.RecognizeAsync($stream)) ([Windows.Media.Ocr.OcrResult])
$result.Text | Out-File -FilePath $outPath -Encoding utf8
Write-Output "WROTE: $outPath"
Write-Output "CHARS: $($result.Text.Length)"
```

### B5. pytesseract + Tesseract(最后兜底)

**装(先问用户):**
- 引擎:https://github.com/UB-Mannheim/tesseract/wiki 下载安装(装时勾中文语言包 chi_sim)
- 库:`pip install --user pytesseract`

**OCR 脚本:**
```powershell
$code = @'
import pytesseract
from PIL import Image
img = r"<图片绝对路径>"
out_path = r"<输出txt绝对路径>"
text = pytesseract.image_to_string(Image.open(img), lang="chi_sim+eng")
with open(out_path, "w", encoding="utf-8") as f:
    f.write(text)
print("WROTE:", out_path)
print("CHARS:", len(text))
'@
$tmp = "$env:TEMP\ocr_tess.py"
Set-Content -LiteralPath $tmp -Value $code -Encoding utf8
python $tmp
```

### B6. 读 OCR 结果

任一 B2~B5 跑完,得到 `<...>_ocr.txt`,用 Read 工具读它(`text` 类型,任何模型都安全)。

> OCR 识别质量取决于图片清晰度、文字语言、字号。手写、艺术字、低分辨率、倾斜图效果都差。若识别质量不够,换更准的引擎(PaddleOCR > easyocr > Win OCR > Tesseract,大致如此)。

### B7. 看图型需求 + 纯文本模型 → 换模型

若用户需要"看"图(UI 样式、照片、配色、实物识别、布局),而当前模型报 `Model only support text input`(纯文本模型):
- OCR 无用(图里没字或字不是重点)
- **当前模型无解**,明确告知用户
- 建议:换成支持多模态的模型(Claude Sonnet/Opus 官方、GPT-4o、Gemini 等),就能直接拖图

## 输出路径建议

- PDF 文本:`<同目录>\<原文件名>_extracted.txt`
- PDF 图片:`<同目录>\<原文件名>_pages\page_NNN.png`
- 图片 OCR:`<同目录>\<原文件名>_ocr.txt`
- 临时脚本:写到 `$env:TEMP\`,不必保留

## 注意事项

1. **路径含中文/空格**:PowerShell 用 `-LiteralPath`,Python 用 `r"..."` 原始字符串。
2. **GBK 编码坑**:Windows 控制台 print 中文必崩,统一"写 UTF-8 文件 + Read 读取",不要 print 正文。
3. **大文件**:`Read` 对超过 10 页的 PDF 要 `pages` 参数——但本 skill 走 Python 提取成 txt,不受此限制。
4. **加密 PDF**:先探测,解不开就告知用户,别硬试。
5. **依赖缺失**:按"依赖检测与安装策略"执行,默认不自动安装,先问。PDF 缺 PyMuPDF、图片缺 OCR 引擎,都走这个流程。
6. **OCR 引擎选择**:图片走 OCR 时,优先级 PaddleOCR > easyocr > Windows.Media.Ocr > Tesseract。Windows OCR 看似免装,但很多机器缺语言包(`Windows.Media.Ocr.winmd` 不存在或引擎为 null),检测不到就别硬试,直接回退到 Python OCR 库。
7. **模型能力差异**:同样一张图/PDF,在支持多模态的模型上可直接读;在纯文本模型上必须先转 txt。**先判断当前模型支不支持 image/document,再选路径**。判断依据:看报错信息——`invalid value: 'document'` 说明只是不支持 document(image 可能 OK);`Model only support text input` 说明只吃 text(image 也不行)。
8. **清理临时文件**:转换出的 `.txt` / 图片目录,询问用户是否保留;不需要可删。

## 一句话总结

> 拖文件进 Claude Code 报 400,本质都是**内容被转成了模型不支持的 `content.type`**。
> 解法统一:**把输入转成 `text`(PDF 提取 / 图片 OCR)或 `image`(扫描件渲染),再 Read 转换后的文件**。
> 关键先看报错:document 不支持→PDF 走 Python;only text input→图片走 OCR 或换多模态模型。
