# 使用指南

1. 修改 docs 目录中的 Markdown 文件。
2. 在本地预览并检查页面及链接。
3. 提交修改并推送到 main 分支。
4. 在 Actions 页面查看构建与部署状态。
5. 打开网站检查内容是否更新。

## 常用命令

- python -m mkdocs serve：本地预览。
- python -m mkdocs build --strict：构建网站并严格检查警告。

## 我的本地操作步骤

在 Windows PowerShell 中，我按以下步骤进行本地预览：

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m mkdocs build --strict
python -m mkdocs serve
```

然后浏览器打开 `http://127.0.0.1:8000/` 逐页检查。检查完毕按 `Ctrl+C` 停止预览服务器。

## 提交与推送

```bash
git add docs
git commit -m "更新文档内容"
git push origin main
```

正如我在 Git 实验笔记中总结的：commit 只影响本地仓库，push 之后远程仓库和自动部署流程才会感知到变化。
