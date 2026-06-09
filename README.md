# Industry and Innovation LaTeX Template

[![GitHub release](https://img.shields.io/github/release/iftaken/industry-innovation-template/all.svg)](https://github.com/iftaken/industry-innovation-template/releases)
[![Compile](https://github.com/iftaken/industry-innovation-template/actions/workflows/compile.yml/badge.svg)](https://github.com/iftaken/industry-innovation-template/actions/workflows/compile.yml)

泰勒弗朗西斯出版集团 (Taylor & Francis) 旗下 **Industry and Innovation** 期刊 LaTeX 投稿模板。基于 `article` 文档类 + `natbib` 引用管理 + APA 参考文献样式。

## 关于期刊

Industry and Innovation 是创新管理与产业动态领域的国际权威期刊，由 Taylor & Francis / Routledge 出版。该期刊发表关于制造业创新、数字化转型、产业动态、创新系统、创业与技术管理等方向的高质量研究。

- **出版商**: Taylor & Francis / Routledge
- **ISSN**: 1366-2716 (Print), 1469-8390 (Online)
- **官网**: https://www.tandfonline.com/toc/ciai20/current
- **范围**: 制造业创新、数字化转型、产业动态、创新系统、技术管理、创业、知识经济

## 快速开始

### 在线编译（推荐）

点击 [Use this template](https://github.com/iftaken/industry-innovation-template/generate) 创建自己的论文仓库，GitHub Actions 会自动编译并在 Releases 中发布 PDF。

### 本地编译

#### 使用 Tectonic

```bash
tectonic -X compile main.tex
```

#### 使用 latexmk

```bash
latexmk -pdf main.tex
```

#### 使用 Make

```bash
make          # 编译生成 main.pdf
make clean    # 清理中间文件
```

### Docker 编译

```bash
docker run --rm --platform linux/amd64 \
  -v $(pwd):/app \
  -v ~/.cache/paper-tectonic:/root/.cache/Tectonic \
  crpi-b75iph3qtzyryyvz.cn-hangzhou.personal.cr.aliyuncs.com/paper-prod/paper-sandbox-cli:latest \
  tectonic -X compile main.tex
```

## 文件结构

```
.
├── main.tex              # 论文主文件
├── main.pdf              # 编译输出
├── references.bib        # 参考文献数据库
├── Makefile              # 编译快捷命令
├── latexmkrc             # latexmk 配置
├── init.sh               # 初始化脚本
├── .gitignore            # 排除编译产物
└── AGENTS.md             # Agent 配置
```

## 模板说明

本模板采用 Taylor & Francis Industry and Innovation 期刊标准格式：`article` 文档类 + `natbib` (author-year) + `apa.bst`。

### 格式特点

| 设置 | 值 |
|------|-----|
| 文档类 | article（标准 LaTeX） |
| 字号 | 12pt |
| 纸张 | A4 |
| 字体 | Times New Roman（mathptmx） |
| 行距 | 1.5 倍行距 |
| 参考文献样式 | APA（natbib + apa.bst） |
| 页边距 | 2.5 cm 四周 |

### 核心包

| 包 | 选项 | 说明 |
|----|------|------|
| `natbib` | `authoryear,round,comma,sort&compress` | 作者-年引用 |
| `geometry` | `margin=2.5cm` | 页边距 |
| `booktabs` | — | 专业三线表 |
| `amsmath` | — | 数学公式 |
| `graphicx` | — | 插图支持 |
| `setspace` | — | 行距控制（onehalfspacing） |

### 引用命令

| 命令 | 效果 |
|------|------|
| `\citet{key}` | 文本引用：Author (Year) |
| `\citep{key}` | 括号引用：(Author, Year) |

### 参考文献样式

```latex
\bibliographystyle{apa}
\bibliography{references}
```

## 示例内容

模板包含一篇关于「数字化转型与制造业创新：基于能力的 SME 工业 4.0 采纳视角」的示例论文，涉及：

- 工业 4.0 与数字化制造
- 动态能力理论
- SME 创新与技术采纳
- 数据驱动的运营智能
- 平台生态系统整合
- 自适应组织学习
- 跨国制度比较（中国、德国、英国）

## 许可

本仓库文件采用 MIT License。
