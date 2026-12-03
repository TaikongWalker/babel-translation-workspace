# Babel Translation Workspace

> **已合并到 [`translation-toolkit`](https://github.com/TaikongWalker/translation-toolkit) v0.9.0。**
> 本仓库归档，不再更新。看板与启动器已并入主仓库；需要完整版或轻量版请从主仓库 Release 下载。
>
> **项目导航**：[翻译工具链](https://taikongwalker.github.io/translation-toolkit/) · [DSH 插件](https://taikongwalker.github.io/dsh-babel-notes/) · [工作区归档](https://github.com/TaikongWalker/babel-translation-workspace)（本站）

面向书籍与长文的英译中工作区：Markdown 管理原文，LaTeX（XeLaTeX）排版，术语表与脚本保证一致性，附带一个本地进度/成本看板。

> **内容边界**：本仓库只包含工具链、文档和空白项目模板，不附带任何书籍原文或译文。使用本工具翻译作品前，请自行确认拥有相应授权。

## 功能

- 项目脚手架与空白 LaTeX 模板
- 术语表、术语候选、禁用变体检查
- 脚注、图、节、TODO、未译英文、标点检查
- 按原文词数加权的进度统计
- 首译成本与复核成本估算
- 本地看板：总览、项目详情、逐单元进度、成本面板
- models.dev 模型价格预设
- Windows 一键启动器 `dashboard.exe`
- 项目结构与命名检查

## 快速开始

```powershell
# 新建项目
.\scripts\new-project.ps1 -Name my-book -Title "书名"

# 进入项目、编辑 chapters/*.tex、glossary/terms.csv、notes/*.md

# 构建 PDF
.\scripts\build.ps1 -Project projects\my-book

# 质量检查
python scripts\check.py --project projects\my-book --summary
```

## 看板

双击根目录的 `dashboard.exe`，或：

```powershell
python scripts\dashboard_server.py --workspace .
```

打开 `http://127.0.0.1:8787/`。

静态导出：

```powershell
python scripts\dashboard_server.py --workspace . --export dashboard\data.json
```

示例数据：`http://127.0.0.1:8787/?demo=1`

模型价格：

```powershell
python scripts\fetch_pricing.py
```

从 models.dev 拉取文本模型价格，生成 `dashboard/pricing.json`（不入库）。看板详情页可按模型或提供商搜索，选中后自动填入首译和复核单价。

`dashboard.exe` 是启动器，依赖本机 Python 3.10+，不是把 Python 一起打包的独立程序。

## 进度与成本

```powershell
python scripts\progress.py --all
python scripts\progress.py --project projects\my-book --detail `
  --price-in 0.27 --price-out 1.10 `
  --review-price-in 0.27 --review-price-out 1.10
```

成本只估算剩余首译和已译部分复核，不含审校、润色、重试与人工时间；单价由使用者输入。

## 目录

```text
.
├─ projects/                 翻译项目（默认空）
├─ templates/project/        新项目模板
├─ scripts/                  脚手架、检查、进度、看板、价格
├─ dashboard/                本地看板前端与示例数据
├─ launcher/                 启动器源码
├─ docs/                     工作流、翻译规范、质检、排版、结构
├─ assets/brand/             品牌素材
├─ inbox/                    原始书档（不入库）
└─ deliverables/             成品副本（不入库）
```

## 依赖

- Python 3.10+
- XeLaTeX + ctexbook
- 可选：`pymupdf` 或 `pypdf`（看板读取 PDF 页数）
- Windows 启动器使用系统 `csc.exe` 编译

## 许可

MIT。工具链与模板可自由使用；使用者放入项目的文本，其版权由使用者负责。
