---
name: pandoc
description: Universal document converter. Convert between Markdown, Word, PDF, HTML, LaTeX, and 50+ formats. Use for Markdown to Word, Word to Markdown, document format conversion, academic paper conversion, and any document transformation task.
---

# Pandoc - Universal Document Converter

Pandoc is the universal document converter. If you need to convert documents between formats, this is the tool.

**CRITICAL WORKFLOW - Follow these steps in order:**

1. **Verify installation** — Always check `pandoc` is available before use
2. **Install if missing** — Use the platform-appropriate install method below
3. **Choose the right command** — Match input/output formats and options to your task
4. **Validate output** — Check the converted document

---

## Installation

### Verify Installation

```bash
pandoc --version
```

### macOS

```bash
brew install pandoc

# For PDF output, also install LaTeX
brew install --cask mactex-no-gui
# Or smaller alternative
brew install basictex
```

### Linux

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install pandoc

# For PDF output
sudo apt install texlive-xetex texlive-latex-extra texlive-fonts-recommended
```

**Fedora:**
```bash
sudo dnf install pandoc

# For PDF output
sudo dnf install texlive-xetex texlive-latex
```

**Arch:**
```bash
sudo pacman -S pandoc

# For PDF output
sudo pacman -S texlive-xetex texlive-latexextra
```

**openSUSE:**
```bash
sudo zypper install pandoc

# For PDF output
sudo zypper install texlive-xetex
```

**Alpine:**
```bash
apk add pandoc

# For PDF output
apk add texlive-xetex
```

### Windows

**Scoop:**
```powershell
scoop install pandoc
# For PDF output
scoop install miktex
```

**Chocolatey:**
```powershell
choco install pandoc
# For PDF output
choco install miktex
```

**WSL:**
```bash
sudo apt update
sudo apt install pandoc texlive-xetex
```

---

## Supported Formats

### Input Formats

Markdown, Word (docx), OpenDocument (odt), HTML, LaTeX, PDF, EPUB, reStructuredText, Textile, Org-mode, DocBook, JATS, TEI, OPML, CSV, TSV, man page, Muse, MediaWiki, DokuWiki, Textile, TWiki, Vimwiki, Jira, Creole, roff man, Haddock markup, CommonMark, etc.

### Output Formats

Markdown, Word (docx), OpenDocument (odt), PDF, HTML, LaTeX, EPUB, PowerPoint (pptx), reveal.js slides, Beamer slides, groff man, reStructuredText, Textile, Org-mode, DocBook, JATS, TEI, OPML, AsciiDoc, plain text, etc.

---

## Common Conversions

### Markdown ↔ Word

```bash
# Markdown → Word
pandoc input.md -o output.docx

# Word → Markdown
pandoc input.docx -o output.md

# With custom Word template
pandoc input.md -o output.docx --reference-doc=template.docx
```

### Markdown → PDF

```bash
# Basic PDF
pandoc input.md -o output.pdf

# With XeLaTeX (better Unicode/CJK support)
pandoc input.md -o output.pdf --pdf-engine=xelatex

# With custom LaTeX template
pandoc input.md -o output.pdf --template=template.tex

# With table of contents
pandoc input.md -o output.pdf --toc --toc-depth=3

# With numbered sections
pandoc input.md -o output.pdf --number-sections
```

### Word ↔ PDF

```bash
# Word → PDF
pandoc input.docx -o output.pdf

# Word → PDF with XeLaTeX
pandoc input.docx -o output.pdf --pdf-engine=xelatex
```

### Markdown → HTML

```bash
# Basic HTML
pandoc input.md -o output.html

# Standalone HTML (with header/body)
pandoc input.md -o output.html -s

# With custom CSS
pandoc input.md -o output.html -s --css=style.css

# Self-contained (embed images/CSS)
pandoc input.md -o output.html -s --self-contained
```

### Markdown → LaTeX

```bash
# Basic LaTeX
pandoc input.md -o output.tex

# Standalone LaTeX document
pandoc input.md -o output.tex -s
```

### Markdown → EPUB

```bash
# Basic EPUB
pandoc input.md -o output.epub

# With cover image
pandoc input.md -o output.epub --epub-cover-image=cover.png

# With metadata
pandoc input.md -o output.epub --metadata title="My Book" --metadata author="Author Name"
```

### Markdown → Slides

```bash
# reveal.js slides (HTML)
pandoc input.md -o slides.html -t revealjs -s

# Beamer slides (PDF)
pandoc input.md -o slides.pdf -t beamer

# PowerPoint
pandoc input.md -o slides.pptx
```

---

## Advanced Features

### Custom Templates

**Word Template:**

Create a reference Word document with your desired styles, then:

```bash
pandoc input.md -o output.docx --reference-doc=template.docx
```

**LaTeX Template:**

```bash
pandoc input.md -o output.pdf --template=template.tex
```

### Citations and Bibliography

```bash
# With citations (requires .bib file)
pandoc input.md -o output.pdf --bibliography=refs.bib --csl=style.csl

# Common CSL styles (download from https://www.zotero.org/styles)
# - apa.csl (APA)
# - ieee.csl (IEEE)
# - chicago-author-date.csl (Chicago)
# - mla.csl (MLA)
```

In your Markdown, use:
```markdown
See @author2023 for details.

References
----------
```

### Metadata and Frontmatter

```bash
# Set title, author, date
pandoc input.md -o output.pdf \
  --metadata title="My Document" \
  --metadata author="Author Name" \
  --metadata date="2024-01-15"

# Use YAML frontmatter in Markdown
```

Example frontmatter:
```markdown
---
title: "My Document"
author: "Author Name"
date: 2024-01-15
geometry: margin=1in
fontsize: 12pt
---

# Introduction

Content here...
```

### Table of Contents

```bash
# Add TOC
pandoc input.md -o output.pdf --toc

# Set TOC depth
pandoc input.md -o output.pdf --toc --toc-depth=2

# Number sections
pandoc input.md -o output.pdf --number-sections
```

### Filters

Pandoc filters transform the document during conversion.

```bash
# Use a filter
pandoc input.md -o output.pdf --filter=filter.lua

# Multiple filters
pandoc input.md -o output.pdf --filter=filter1.lua --filter=filter2.lua
```

Common filters:
- `pandoc-crossref` - Cross-references for figures, tables, equations
- `pandoc-citeproc` - Citation processing (built-in)

### Extract Media

```bash
# Extract images from Word document
pandoc input.docx -o output.md --extract-media=./media
```

---

## Options Reference

### General Options

| Option | Description |
|--------|-------------|
| `-o FILE` | Output file |
| `-s, --standalone` | Produce standalone document (with header/body) |
| `-t FORMAT` | Output format |
| `-f FORMAT` | Input format |
| `--list-input-formats` | List supported input formats |
| `--list-output-formats` | List supported output formats |

### Metadata Options

| Option | Description |
|--------|-------------|
| `--metadata KEY=VALUE` | Set metadata field |
| `--metadata-file FILE` | Read metadata from YAML file |
| `-M KEY=VALUE` | Alias for --metadata |

### Document Structure

| Option | Description |
|--------|-------------|
| `--toc` | Add table of contents |
| `--toc-depth=N` | TOC depth (default: 3) |
| `--number-sections` | Number sections |
| `--section-divs` | Wrap sections in divs (HTML) |

### Output Options

| Option | Description |
|--------|-------------|
| `--template=FILE` | Use custom template |
| `--reference-doc=FILE` | Use reference doc (Word/ODT) |
| `--css=URL` | Link to CSS (HTML) |
| `--self-contained` | Embed all resources (HTML) |
| `--pdf-engine=ENGINE` | PDF engine (pdflatex, xelatex, lualatex, wkhtmltopdf) |

### Citation Options

| Option | Description |
|--------|-------------|
| `--bibliography=FILE` | Bibliography file |
| `--csl=FILE` | CSL style file |
| `--citation-abbreviations=FILE` | Citation abbreviations |

---

## Common Patterns

### Pattern 1: Academic Paper (Markdown → PDF)

```bash
pandoc paper.md -o paper.pdf \
  --pdf-engine=xelatex \
  --bibliography=refs.bib \
  --csl=apa.csl \
  --toc \
  --number-sections \
  -V geometry:margin=1in \
  -V fontsize=12pt
```

### Pattern 2: Word Document with Custom Styles

```bash
# First, create a reference document
pandoc -o template.docx --print-default-data-file reference.docx

# Edit template.docx in Word to customize styles

# Then use it
pandoc input.md -o output.docx --reference-doc=template.docx
```

### Pattern 3: Batch Conversion

```bash
# Convert all .md files to .docx
for f in *.md; do
  pandoc "$f" -o "${f%.md}.docx"
done

# Convert all .docx files to .md
for f in *.docx; do
  pandoc "$f" -o "${f%.docx}.md"
done
```

### Pattern 4: Merge Multiple Files

```bash
# Merge multiple Markdown files into one PDF
pandoc chapter1.md chapter2.md chapter3.md -o book.pdf

# With chapter prefixes
pandoc chapter*.md -o book.pdf --toc --toc-depth=2
```

### Pattern 5: Extract Content from Word

```bash
# Extract text only
pandoc input.docx -t plain -o output.txt

# Extract to Markdown with images
pandoc input.docx -o output.md --extract-media=./images

# Extract to clean Markdown (strip formatting)
pandoc input.docx -o output.md --strip-comments
```

### Pattern 6: HTML to Word

```bash
pandoc input.html -o output.docx

# From webpage
pandoc https://example.com -o output.docx
```

### Pattern 7: Create Reference Template

```bash
# Create default Word reference document
pandoc -o reference.docx --print-default-data-file reference.docx

# Create default LaTeX template
pandoc -o template.tex --print-default-data-file default.latex
```

---

## Chinese/CJK Support

For Chinese, Japanese, Korean text in PDF:

```bash
# Use XeLaTeX with CJK font
pandoc input.md -o output.pdf \
  --pdf-engine=xelatex \
  -V CJKmainfont="Noto Sans CJK SC" \
  -V mainfont="Noto Serif CJK SC"

# Or use LuaLaTeX
pandoc input.md -o output.pdf \
  --pdf-engine=lualatex \
  -V mainfont="Noto Serif CJK SC"
```

For macOS with system fonts:
```bash
pandoc input.md -o output.pdf \
  --pdf-engine=xelatex \
  -V CJKmainfont="PingFang SC"
```

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `pandoc: command not found` | Install pandoc via package manager |
| PDF fails with LaTeX errors | Install LaTeX: `brew install basictex` or `sudo apt install texlive-xetex` |
| Chinese characters missing in PDF | Use `--pdf-engine=xelatex` with `-V CJKmainfont` |
| Images not appearing | Use `--self-contained` for HTML or check paths |
| Citations not rendering | Install `pandoc-crossref` or check .bib file |
| Word styles not matching | Use `--reference-doc` with custom template |
| `pdflatex: not found` | Install LaTeX or use `--pdf-engine=xelatex` |
| Encoding issues | Ensure UTF-8 encoding: `file input.md` |
| Large documents slow | Split into chapters, merge with pandoc |

---

## Pandoc vs Other Tools

| Task | Recommended Tool |
|------|------------------|
| Universal format conversion | `pandoc` |
| Word → Markdown (high fidelity) | `docx2md-cli` |
| Fast text search | `ag` |
| AST-aware code search | `ast-grep` |
| PDF extraction | `pdftotext`, `marker` |

---

## Quick Reference Card

```
# Install
brew install pandoc                    # macOS
sudo apt install pandoc                # Ubuntu/Debian
scoop install pandoc                   # Windows

# Basic conversions
pandoc input.md -o output.docx         # Markdown → Word
pandoc input.docx -o output.md         # Word → Markdown
pandoc input.md -o output.pdf          # Markdown → PDF
pandoc input.html -o output.docx       # HTML → Word

# With options
pandoc input.md -o output.pdf --pdf-engine=xelatex
pandoc input.md -o output.docx --reference-doc=template.docx
pandoc input.md -o output.pdf --toc --number-sections
pandoc input.md -o output.pdf --bibliography=refs.bib

# Extract from Word
pandoc input.docx -o output.md --extract-media=./images

# Batch
for f in *.md; do pandoc "$f" -o "${f%.md}.docx"; done

# Help
pandoc --help
pandoc --list-input-formats
pandoc --list-output-formats
```
