# my-docs

我的个人文档网站，使用 MkDocs Material 编写，通过 GitHub Actions 自动部署到 GitHub Pages。

- 作者：b1-ank
- 最终网站地址：<https://b1-ank.github.io/my-docs/>
- 个人实验报告：[个人实验报告](report/README.md)

## 项目结构

```text
my-docs/
├── .github/workflows/deploy.yml   # GitHub Actions 自动部署工作流
├── docs/                          # 网站内容（Markdown 源文件）
├── report/                        # 个人实验报告与截图
├── mkdocs.yml                     # MkDocs 配置
├── requirements.txt               # Python 依赖
└── .gitignore
```

## 本地预览

```bash
python -m venv .venv
source .venv/Scripts/activate   # Windows Git Bash
python -m pip install -r requirements.txt
python -m mkdocs serve
```

浏览器打开 <http://127.0.0.1:8000/> 即可预览。

## 自动部署

推送到 `main` 分支（涉及 `docs/`、`mkdocs.yml`、`requirements.txt` 或工作流本身的修改）时，GitHub Actions 会自动构建并部署到 GitHub Pages。也可以在 Actions 页面手动触发（workflow_dispatch）。
