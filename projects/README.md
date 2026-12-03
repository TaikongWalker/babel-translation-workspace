# 翻译项目

把每个项目放在 `projects/<slug>/`，参考 `templates/project/`。

本仓库不附带任何书籍原文或译文。新建项目：

```powershell
.\scripts\new-project.ps1 -Name my-book -Title "书名"
```

看板会扫描这里的 `project.json`、`notes/progress.csv`、`source/manifest.csv` 和 `chapters/*.tex`。
