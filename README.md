# 西安电子科技大学研究生学位论文 LaTeX 工程

本工程基于官方 `note286/xduts` 主分支生成，使用 `xdupgthesis` 研究生学位论文文档类，默认配置为“学术硕士”。

本仓库按“公开模板”和“本地真实论文”分离：

- `*.example.tex` / `references.example.bib`：可提交到 GitHub 的模板示例。
- `main.tex`、摘要、致谢、真实参考文献、章节和图片目录：本地写作使用，已在 `.gitignore` 中忽略。
- `xduts-source/`：本地保留的官方源码参考目录，不作为模板仓库内容提交。

首次本地写作时，可以从示例文件复制一份真实写作文件：

```powershell
Copy-Item main.example.tex main.tex
Copy-Item abstract-zh.example.tex abstract-zh.tex
Copy-Item abstract-en.example.tex abstract-en.tex
Copy-Item acknowledgements.example.tex acknowledgements.tex
Copy-Item references.example.bib references.bib
```

## 编译

推荐使用 TeX Live 2026：

```powershell
latexmk -xelatex main.tex
```

如果只想验证公开模板示例，也可以编译：

```powershell
latexmk -xelatex main.example.tex
```

如果参考文献没有刷新，可以执行：

```powershell
biber main
latexmk -xelatex main.tex
```

## 常改位置

- `main.tex`：论文基本信息和正文。
- `abstract-zh.tex`：中文摘要。
- `abstract-en.tex`：英文摘要。
- `acknowledgements.tex`：致谢。
- `references.bib`：参考文献。
- `xduts.pdf`：官方说明文档，重点阅读 `xdupgthesis` 相关章节。

## 专业硕士调整

如果后续改为专业硕士，在 `main.tex` 的 `\xdusetup` 中调整：

```tex
info / degree-type = 专业,
info / degree      = 电子信息硕士,
info / degree*     = Master of Electronic Information,
info / domain      = 软件工程
```
