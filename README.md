# CHD-Latex

## 长安大学博士学位论文 LaTeX 模板

[![LaTeX](https://img.shields.io/badge/LaTeX-Thesis%20Template-008080?logo=latex)](https://www.latex-project.org/)
[![Compiler](https://img.shields.io/badge/Compiler-XeLaTeX-2C6EBB)](https://tug.org/xetex/)
[![University](https://img.shields.io/badge/Chang'an%20University-Doctoral%20Thesis-8C1D40)](https://www.chd.edu.cn/)

CHD-Latex 是面向长安大学中文博士学位论文的 LaTeX 模板，支持在 Overleaf 和本地编译。模板包含中英文封面、声明、中英文摘要、目录、图表清单、主要符号表、正文、参考文献、附录、研究成果、致谢及独立书脊。

[下载模板 ZIP](https://github.com/chdliuyue/CHD-Latex/archive/refs/heads/main.zip) · [快速开始](#快速开始) · [字体说明](#字体说明) · [常见问题](#常见问题)

> [!IMPORTANT]
> 本项目由个人维护，依据长安大学公开的[《长安大学研究生学位论文撰写规范》](https://xxgk.chd.edu.cn/_mediafile/zerui87/2014/10/20/2opzjtyy3y.pdf)编写。学校和学院的要求可能调整，送审、答辩和归档前请以当年有效文件及学院通知为准。

## 模板特点

- 使用 **XeLaTeX** 排版，使用 **BibTeX** 处理参考文献。
- 在 `config/metadata.tex` 中集中填写封面信息，自动生成中英文封面、论文独创性声明和论文知识产权权属声明。
- 从中文摘要开始使用小写罗马数字编页码，正文从第 1 页开始，采用双面版式和奇偶页眉。
- 支持四级标题自动编号，目录默认显示至三级标题。
- 图、表和公式按章编号，提供三线表、脚注、交叉引用和附录示例。
- 参考文献采用 GB/T 7714 数字顺序制，正文使用上标引用，文后题名保留 BibTeX 条目中的大小写。
- 支持为封面“博士学位论文”六字单独指定华文中宋。缺少指定字体时，模板自动选择备用字体。
- 书脊由 `spine.tex` 单独生成，不并入论文主文档。

## 快速开始

### 使用 Overleaf

1. [下载本仓库 ZIP 文件](https://github.com/chdliuyue/CHD-Latex/archive/refs/heads/main.zip)，在 Overleaf 中上传 ZIP 创建项目。
2. 在项目设置中选择 **XeLaTeX** 编译器，将主文档设为 `main.tex`。
3. 点击 **Recompile**，确认示例论文可以生成 PDF。
4. 修改 `config/metadata.tex` 中的封面信息，替换摘要、正文、参考文献、研究成果和致谢等示例内容。
5. 按需调整 `main.tex` 中的章节顺序和可选模块，重新编译并检查 PDF。

> [!TIP]
> 仓库未附带华文中宋字体文件。若需在 Overleaf 中为封面“博士学位论文”六字指定华文中宋，请参阅[字体说明](#字体说明)。

### 本地编译

安装 TeX Live 或 MiKTeX，确保可以使用 XeLaTeX、BibTeX、`latexmk` 以及 `ctex`、`gbt7714` 等宏包。

```bash
git clone https://github.com/chdliuyue/CHD-Latex.git
cd CHD-Latex
latexmk main.tex
```

如果已下载并解压 ZIP，可直接在包含 `main.tex` 的目录中运行 `latexmk main.tex`。仓库中的 `latexmkrc` 已将 XeLaTeX 设为默认编译引擎。

未安装 `latexmk` 时，可依次运行以下命令。

```bash
xelatex main.tex
bibtex main
xelatex main.tex
xelatex main.tex
```

编译结果为 `main.pdf`。如需清理辅助文件，可运行 `latexmk -c`。

### 单独生成书脊

在 `spine.tex` 中修改 `\spinetitle` 和 `\spineauthor`，然后运行以下命令。

```bash
xelatex spine.tex
```

书脊文件独立维护，不会自动读取 `config/metadata.tex`。生成的 `spine.pdf` 仅用于装订，请勿将其合并到电子版论文中。

## 文件结构

```text
CHD-Latex/
├── main.tex                         # 论文主入口与装订顺序
├── chduthesis.cls                   # 页面、字体、标题、页眉页脚等排版设置
├── latexmkrc                        # latexmk 编译配置
├── spine.tex                        # 独立书脊
├── config/
│   └── metadata.tex                 # 中英文封面信息
├── frontmatter/
│   ├── abstract-cn.tex              # 中文摘要
│   ├── abstract-en.tex              # 英文摘要
│   └── symbols.tex                  # 主要符号表
├── chapters/
│   ├── chapter01.tex                # 正文章节、文献引用和脚注示例
│   ├── chapter02.tex                # 公式、插图和三线表示例
│   └── conclusion.tex               # 结论与展望（不编章号）
├── appendices/
│   └── appendix-a.tex               # 附录示例
├── backmatter/
│   ├── achievements.tex             # 攻读学位期间取得的研究成果
│   └── acknowledgements.tex         # 致谢
├── references/
│   ├── chdu-numerical.bst           # GB/T 7714 数字顺序制参考文献样式
│   └── references.bib               # BibTeX 文献数据库
└── images/
    ├── logo1.jpg                    # 校徽图像
    └── logo2.png                    # 校名字样
```

如需使用自备的华文中宋字体，可在与 `main.tex` 同级的位置新建 `fonts/` 目录。

## 填写论文信息

打开 `config/metadata.tex`，将示例内容替换为自己的信息。

```latex
% 中文封面
\chdclassification{U491}
\chdstudentid{2023000000}
\chdtitlecn{论文中文题目}
\chdauthorcn{张\quad 三}
\chdsupervisorcn{李\quad 教授}
\chddegreecategory{工学博士}
\chdmajor{交通运输工程}
\chdsubmitdate{2026 年 4 月 10 日}
\chddefensedate{2026 年 5 月 20 日}

% 英文封面
\chdtitleen{English Dissertation Title}
\chdauthoren{Zhang San}
\chdsupervisoren{Prof. Li}
```

- `\chdclassification` 填写中图分类号。
- `\chdstudentid` 只填写学号，模板会自动添加学校代码 `10710-`。
- `\chddegreecategory` 和 `\chdmajor` 分别填写申请学位类别和学科专业名称。
- 请按学院要求核对中英文姓名、导师职称、论文提交日期和答辩日期。

## 组织论文内容

### 摘要与关键词

中文摘要和英文摘要分别写在 `frontmatter/abstract-cn.tex` 和 `frontmatter/abstract-en.tex` 中。保留文件中的 `chdabstractbody` 环境，在各自摘要末尾填写关键词。

```latex
% 中文摘要文件
\chdkeywords{关键词一，关键词二，关键词三}

% 英文摘要文件
\chdkeywordsEN{keyword one, keyword two, keyword three}
```

中英文摘要的研究目的、方法、结果和结论应一致，关键词应相互对应。

### 正文章节与四级标题

在 `chapters/` 下新建章节文件，并在 `main.tex` 中按顺序引入。例如，新建 `chapters/chapter03.tex` 后，在结论与展望之前加入第三章。

```latex
\include{chapters/chapter01}
\include{chapters/chapter02}
\include{chapters/chapter03}
\include{chapters/conclusion}
```

章、节、条和四级标题分别使用以下命令。

```latex
\chapter{研究方法}
\section{模型构建}
\subsection{模型设计}
\subsubsection{输入变量}
\subsubsection{模型结构}
\subsection{模型训练}
\subsubsection{参数设置}
```

四级标题在每个三级标题下从 `1.` 开始编号。上例中的三个四级标题依次显示为“1. 输入变量”“2. 模型结构”和“1. 参数设置”。无需手动添加序号，四级标题默认不进入目录。

### 结论与展望

`chapters/conclusion.tex` 使用以下命令生成独立的无编号章，并将章名写入目录。

```latex
\chdchapterstar{结论与展望}
```

### 图、表、公式与脚注

| 示例文件 | 内容 |
|---|---|
| `chapters/chapter01.tex` | 文献引用、页下注 |
| `chapters/chapter02.tex` | 数学公式、插图、三线表及交叉引用 |
| `appendices/appendix-a.tex` | 附录及独立编号示例 |

### 参考文献

将 BibTeX 条目保存在 `references/references.bib` 中。正文通过 `\cite` 引用文献，多个引用键之间用英文逗号分隔。

```latex
已有研究提出了相应方法\cite{gipps1981}。
多篇文献可以合并引用\cite{gipps1981,treiber2000,bishop2006}。
```

模板使用仓库内的 `references/chdu-numerical.bst`。正文引用序号自动排序和压缩，参考文献表保留 `title` 字段中的原始大小写。导入文献后，请核对英文题名中的专有名词、模型名称和缩写。

## 调整可选模块

以下设置均在 `main.tex` 中修改。行首加 `%` 可停用对应模块，删除 `%` 即可恢复。

### 图表清单

图清单和表清单可以分别启用或停用。

```latex
% \chdlistoffigures
% \chdlistoftables
```

### 主要符号表

```latex
% \include{frontmatter/symbols}
```

### 附录

没有附录时，请同时注释附录切换命令和所有附录文件的引入命令。

```latex
% \chdappendices
% \include{appendices/appendix-a}
```

## 主要排版设置

| 项目 | 模板默认设置 |
|---|---|
| 纸张与页边距 | A4，上下各 25 mm，左 30 mm，右 20 mm |
| 正文 | 小四号宋体，1.5 倍行距，段间距为 0，首行缩进 2 个汉字 |
| 章、节、条标题 | 分别为三号、四号、小四号黑体，单倍行距，段前段后各 0.5 行 |
| 四级标题 | 小四号黑体，在每个三级标题下独立编号，默认不进入目录 |
| 页码 | 中文摘要起使用小写罗马数字，第一章起使用阿拉伯数字重新编号 |
| 正文页眉 | 奇数页显示章号与章题，偶数页显示“长安大学博士学位论文” |
| 图、表和公式 | 按章编号，图题在下，表题在上 |
| 参考文献 | GB/T 7714 数字顺序制，上标引用，保留文献题名的原始大小写 |
| 附录 | 图、表和公式采用 A1、A2 等编号 |
| 章节起始页 | 普通章节另起一页，使用 `openany`，不强制从奇数页开始 |
| 单双面印刷 | 封面与声明按单面材料处理，从中文摘要开始双面排版 |
| 目录范围 | 从第一章开始，收录结论与展望、参考文献、附录、研究成果和致谢 |

## 字体说明

| 使用位置 | 优先使用 | 缺少时回退 |
|---|---|---|
| 中文正文 | 宋体（SimSun） | `ctex` 默认中文字体，Overleaf 环境通常为 Fandol 宋体 |
| 中文章节标题 | 黑体（SimHei） | `ctex` 默认黑体，Overleaf 环境通常为 Fandol 黑体 |
| 封面“博士学位论文”六字 | `fonts/STZHONGS.TTF` | 先尝试系统华文中宋（STZhongsong），再回退到黑体 |
| 英文、数字和拉丁字母 | Times New Roman | TeX Gyre Termes |

### 指定封面华文中宋

1. 在项目根目录下新建 `fonts/` 文件夹，与 `main.tex` 同级。
2. 将可用的华文中宋字体文件放入该文件夹，确保路径为 `fonts/STZHONGS.TTF`。在 Overleaf 中请注意文件名大小写。
3. 重新编译 `main.tex`，检查中文封面。

该设置只影响封面上的“博士学位论文”六字，论文中文题名仍使用二号宋体加粗。没有提供字体文件时，模板会自动回退，无需修改类文件。

## 提交前检查清单

- [ ] 已核对当年研究生院和所在学院的论文格式及提交要求。
- [ ] 已删除或替换所有示例文字、占位内容和示例参考文献。
- [ ] 中英文题名、作者、专业、导师、学号和日期准确无误。
- [ ] 独创性声明和知识产权权属声明已按要求签名并填写日期。
- [ ] 中英文摘要内容一致，关键词相互对应。
- [ ] 摘要字数、论文篇幅和参考文献构成符合当前要求。
- [ ] 图表及公式编号连续，正文引用正确，图题和表题位置正确。
- [ ] 图中文字清晰，符号、坐标和计量单位前后一致。
- [ ] 正文引用与文后参考文献一一对应，英文题名大小写准确。
- [ ] 已按论文内容保留或移除图表清单、主要符号表和附录。
- [ ] 已逐页检查终稿字体、页边距、分页、页眉页脚和空白页。
- [ ] 已单独核对书脊上的题目和姓名，电子版论文未合并书脊。

学校公开的[《长安大学研究生学位论文撰写规范》](https://xxgk.chd.edu.cn/_mediafile/zerui87/2014/10/20/2opzjtyy3y.pdf)第 1、6、8 页列出了博士论文的篇幅、摘要和参考文献要求。下表仅供对照该版本，提交时请核对当年有效要求。

| 项目 | 所链接规范中的参考值 |
|---|---|
| 论文篇幅 | 一般不少于 6 万字 |
| 中文摘要 | 一般约 800–1200 字 |
| 关键词 | 一般为 3–8 个 |
| 参考文献 | 一般不少于 80 篇，期刊文献占比不少于 80%，国外文献不少于 20 篇，以近 5 年的文献为主 |

## 常见问题

### 为什么必须使用 XeLaTeX？

`chduthesis.cls` 使用 `fontspec` 和 `xeCJK` 管理中英文字体，并在加载时检查编译引擎。请在 Overleaf 中选择 XeLaTeX，或在本地运行 `latexmk main.tex`。

### 为什么修改了参考文献，PDF 中却没有更新？

先确认正文中的引用键与 `references/references.bib` 一致，并保留 `references/chdu-numerical.bst`。重新运行 `latexmk main.tex`，或按 XeLaTeX、BibTeX、XeLaTeX、XeLaTeX 的顺序手动编译。

### 为什么目录、引用或图表编号显示异常？

交叉引用和目录需要多轮编译。先检查标签是否重复或拼写有误。本地编译时，可运行 `latexmk -c` 清理辅助文件，再运行 `latexmk main.tex`。

### 为什么四级标题有编号，却没有出现在目录中？

模板将正文编号和目录显示分别设置为四级和三级。使用 `\subsubsection{标题}` 会自动编号，使用 `\subsubsection*{标题}` 可取消该标题的编号。

### 为什么 Overleaf 和本地生成的 PDF 字体或分页不同？

两种环境可用的字体可能不同。备用字体的字宽和字形会影响换行与分页。请按[字体说明](#字体说明)检查编译环境，并在生成终稿的环境中逐页核对 PDF。

### 可以用于硕士学位论文吗？

本模板按博士学位论文设计。用于硕士论文前，请根据对应规范调整封面、页眉、学位类别和论文结构。

## 问题反馈与贡献

欢迎通过 [Issue](https://github.com/chdliuyue/CHD-Latex/issues) 反馈问题。为便于复现，请尽量提供以下信息。

1. 相关学校或学院文件的标题、发布日期和链接。
2. 能复现问题的最小 LaTeX 示例，请先移除个人信息。
3. 编译环境、TeX 发行版、编译器和相关日志。
4. 预期效果与实际效果的截图。

也欢迎提交 Pull Request。涉及全局排版调整时，请说明修改依据并附上前后对比。

## 许可证

本仓库目前未附带 `LICENSE` 文件。有关使用、修改或再发布的授权问题，请联系维护者。校徽、校名字样及字体文件的使用请遵循各自的授权条款。

## 致谢

感谢长安大学公开学位论文撰写规范，感谢 LaTeX、CTeX 和 `gbt7714` 等开源项目的开发者与维护者。

如果这个模板对你的论文写作有帮助，欢迎 Star 本仓库。
