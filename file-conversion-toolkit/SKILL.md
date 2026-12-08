---
name: file-conversion-toolkit
description: 在 Windows / Linux 本机按已安装工具转换文档和文件，覆盖 Office、PDF、Markdown、HTML、EPUB、LaTeX 及图片、音视频。适用于「转格式」「导出 PDF/Word/Markdown」「批量转换」「合并/拆分 PDF」「图片转格式」「视频转码」等本地转换任务；不处理纯云端 / API 转换。Local file conversion routed through installed tools.
---

# 文档与文件转换（File Conversion）

先看这台机器装了什么，再选最稳的路线，给最短的正确命令。

回复用用户的语言，命令保持英文。**绝不为本机没装的工具硬写命令**；缺工具时直接明说，并给已安装工具的替代路线。**绝不覆盖源文件**，批量转换统一输出到新建目录（如 `./out/`）。

---

## 0. 先探测本机

```bash
for t in pandoc soffice markitdown typst magick ffmpeg pdftotext pdftoppm gs tesseract qpdf python3 python; do
  command -v "$t" >/dev/null 2>&1 && echo "OK   $t" || echo "MISS $t"
done
```

```powershell
'pandoc','soffice','markitdown','typst','magick','ffmpeg','pdftotext','pdftoppm','gs','tesseract','qpdf','python' | ForEach-Object {
  $p = Get-Command $_ -ErrorAction SilentlyContinue
  if ($p) { "OK   $_ -> $($p.Source)" } else { "MISS $_" }
}
```

检查 Python PDF / Office 库（Windows 上先确认 `Get-Command python` 不是 Microsoft Store 占位程序；如果启用了 `host-memory`，顺手查对应主机的记录看固定路径与已装清单）：

```bash
# Linux / macOS 用 python3，Windows 用探测到的真实 python
python3 -c "import importlib.util as u; print([m for m in ('fitz','pdfplumber','pypdf','docx') if u.find_spec(m)])"
```

---

## 1. 路由：按任务选已安装工具

| 任务 | 首选 | 本机没有时的备选 |
| --- | --- | --- |
| 通用文档互转（md / docx / html / epub / tex / odt） | **Pandoc** | LibreOffice（Office 互转、Office → PDF / html / csv） |
| Office 保真转 PDF，或批量转 Office | **LibreOffice**（`soffice`） | — |
| 任意文档 → Markdown（给阅读或喂给 LLM） | **MarkItDown** | `pandoc -t gfm`；Office 先 `soffice --convert-to html` 再转 |
| Markdown → 排版 PDF | **Pandoc + Typst**（或 XeLaTeX） | 先 `pandoc -o out.docx`，再 `soffice --convert-to pdf` |
| PDF → 文本 | `pdftotext`（poppler） | Python PyMuPDF（`pymupdf`）；`markitdown`；`gs -sDEVICE=txtwrite` |
| PDF → 表格 | Python `pdfplumber` | `markitdown`（简单表） |
| PDF → 逐页图片 | `pdftoppm`（poppler） | Python PyMuPDF；`gs -sDEVICE=png16m` |
| PDF 合并 / 拆分 / 线性化 | `qpdf` 或 Python `pypdf` | `gs` |
| 图片转格式 / 缩放 / 拼图 / 多图合 PDF | **ImageMagick**（`magick`） | — |
| 音视频转码 / 换容器 / 抽音轨 | **FFmpeg** | — |

---

## 2. Pandoc —— 文档格式互转

```bash
pandoc in.md   -o out.docx                              # md → docx
pandoc in.md   -o out.docx --reference-doc=template.docx # 套用样式模板
pandoc in.md   -o out.pptx                              # md → 幻灯片
pandoc in.md   -o out.epub
pandoc in.md   -o out.pdf  --pdf-engine=typst           # 输出 PDF 需指定可用引擎
pandoc in.docx -o out.md   -t gfm --extract-media=./media
pandoc in.docx -o out.html -s                           # -s = 独立文件
pandoc in.html -o out.md   -t gfm
pandoc in.tex  -o out.docx
```

- 常用参数：`-s`、`--toc`、`--number-sections`、`--metadata title="…"`、`-f gfm` / `-t gfm`。查看全量支持：`pandoc --list-input-formats` / `--list-output-formats`。
- **输出 PDF 必须确认有引擎**：有 Typst 就用 `--pdf-engine=typst`；既没 Typst 也没 LaTeX，别硬跑，直接先转 `docx` 再交给 `soffice` 转 PDF。
- **Markdown 方言**：默认的 `markdown` 不是 GitHub 风格；要给 GitHub 或现代编辑器看，显式写 `-t gfm`。`markdown_strict` 会丢掉脚注、表格等扩展。

---

## 3. LibreOffice（`soffice`）—— Office 保真与批量

```bash
soffice --headless --convert-to pdf --outdir . in.docx
soffice --headless --convert-to pdf --outdir . *.docx    # 批量：一次调用全转
soffice --headless --convert-to csv --outdir . in.xlsx
soffice --headless --convert-to docx --outdir . in.odt
```

- **批量一定一次调用，绝不写循环**：`soffice` 单次冷启动约 5~6 秒且用户配置是单实例，一次传多个文件比循环快 5~10 倍。
- **表格转 CSV 只导第一个工作表**，其余静默丢弃。多工作表优先用 `markitdown`（见下），或先转 `html` / `pdf`。
- **会静默覆盖同名输出文件**，批量跑前注意 `--outdir`。
- 重版面保真（表单、复杂样式、修订、脚注）用 LibreOffice；要干净 Markdown 或结构化文本用 Pandoc。

---

## 4. MarkItDown —— 万物 → Markdown

```bash
markitdown in.docx -o out.md     # DOCX / PDF / PPTX / XLSX / HTML → Markdown
markitdown in.xlsx -o out.md     # 每个工作表 → ## SheetName + GFM 表格
markitdown in.pdf                # 输出到 stdout
```

- 最适合把干净文档转成 Markdown 喂给 LLM；**XLSX 多工作表导出效果最好**，不会丢 sheet。
- 带文本层的复杂表格 PDF，抽表优先 `pdfplumber`；**扫描版 PDF** 没有文本层，两者都抽不出文字（需 OCR）。
- 本地通常没有直接保真 `PDF → DOCX`：权宜路线是 `markitdown in.pdf -o tmp.md` 再 `pandoc tmp.md -o out.docx`（会丢复杂版面，动手前提醒用户）。

---

## 5. PDF 提取与处理

**poppler / Ghostscript（Linux 常见）**：
```bash
pdftotext -layout in.pdf -                     # 保留版面输出文本
pdftoppm -r 200 -png in.pdf page               # 每页一张 PNG
gs -sDEVICE=txtwrite -o out.txt in.pdf
```

**Python（`pymupdf` / `pdfplumber` / `pypdf`，把 `python` 替换为探测到的解释器）**：
```python
# PDF → 文本
python -c "import pymupdf; d=pymupdf.open('in.pdf'); print('\n'.join(p.get_text() for p in d))"
# PDF → 每页 PNG
python -c "import pymupdf; d=pymupdf.open('in.pdf'); [p.get_pixmap(dpi=200).save(f'p{i+1}.png') for i,p in enumerate(d)]"
# PDF → 表格
python -c "import pdfplumber; pdf=pdfplumber.open('in.pdf'); print(pdf.pages[0].extract_table())"
# 合并 PDF
python -c "from pypdf import PdfWriter; w=PdfWriter(); w.append('a.pdf'); w.append('b.pdf'); w.write('merged.pdf')"
```

---

## 6. 图片（ImageMagick）与音视频（FFmpeg）

```bash
magick in.heic out.jpg                                  # 格式转换（跨平台一律用 magick）
magick in.png -resize "1920x1080>" out.jpg              # > 必须加引号
magick in.png -quality 85 -strip out.jpg
magick scan1.png scan2.png -page A4 scans.pdf           # 多图合多页 PDF（写可以，读 PDF 别用它）
magick montage *.jpg -tile 4x -geometry +5+5 sheet.jpg
```

```bash
ffmpeg -y -i in.mkv -c copy out.mp4                                   # 换容器不重编码
ffmpeg -y -i in.mkv -c:v libx264 -crf 23 -c:a aac -b:a 192k out.mp4   # 重编码
ffmpeg -y -i in.mp4 -vn -c:a libmp3lame -q:a 2 out.mp3                # 抽音轨
ffprobe -hide_banner -show_format -show_streams in.mkv
```

---

## 7. 跨平台高频坑点

1. **永远用 `magick`，别用 `convert`**：Windows 自带的 `system32\convert.exe` 是磁盘格式转换工具。
2. **别用 ImageMagick 读 PDF**：它依赖 Ghostscript 且常被 Linux 的 `policy.xml` 拦截；读 PDF 一律走 `poppler` 或 `pymupdf`。
3. **HEIC / RAW 格式常只读不写**：跑 `magick -list format` 确认读写权限（通常 `HEIC → JPG` 行，反向不行）。
4. **脚本里给 FFmpeg 加 `-y`**：否则遇到同名文件会卡在交互确认上。
5. **WSL 里看不到 Windows 的裸 `.exe` 工具**：别把宿主 Windows 的安装清单当成 WSL 里可用的命令。
6. **扫描版 PDF 缺本地 OCR**：确认本机是否装了 `tesseract`；没装就直接告知无法本地 OCR，不要空转提取空文本。
