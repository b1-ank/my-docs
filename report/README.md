# 实践项目2：个人实验报告

## 1. 基本信息

- GitHub 登录名：b1-ank
- 个人仓库地址：<https://github.com/b1-ank/my-docs>
- 最终网站地址：<https://b1-ank.github.io/my-docs/>

## 2. 实践过程与关键截图

> 使用说明：把截图保存到 `report/images/` 目录，用相对路径嵌入，并替换下面的占位文字为本人撰写的说明。

### 2.1 仓库创建

说明操作、结果和对应截图。

![个人仓库](images/01-repository.png)

### 2.2 项目结构与 MkDocs 配置

![项目结构与 mkdocs.yml](images/02-structure.png)

- `docs/`：存放网站的 Markdown 源文件。
- `nav`：定义网站导航顺序，路径相对于 `docs/`。
- `site/`：`mkdocs build` 生成的构建产物，不提交到仓库。

### 2.3 本地构建或预览

![本地构建/预览](images/03-local-preview.png)

### 2.4 Pages 设置

![Pages 发布来源选择 GitHub Actions](images/04-pages-settings.png)

### 2.5 Actions 首次构建和部署

![首次 Actions 运行成功](images/05-first-actions.png)

### 2.6 网站访问与四页导航检查

![公开网站效果](images/06-website.png)

已检查的页面：首页、关于、使用指南、API 参考。

### 2.7 第二次推送与自动更新验证

- 对应提交链接：
- 对应 Actions 运行链接：

![第二次推送后的网站新增内容](images/07-second-push.png)

## 3. 问题与解决

记录实际现象、关键日志、原因和解决操作。
如没有遇到错误，说明核对过哪些日志和配置。

## 4. 原理理解

1. **docs/ 和 site/ 各保存什么？为什么不用手工修改 site/？**
   （待填写：docs/ 保存 Markdown 源文件；site/ 是构建生成的静态 HTML，每次构建都会重新生成，手工修改会被覆盖。）

2. **本次工作流在什么情况下自动运行？**
   （待填写：当 `docs/**`、`mkdocs.yml`、`requirements.txt` 或 `.github/workflows/deploy.yml` 中的文件被推送到 `main` 分支时自动运行；也支持在 Actions 页面手动触发。）

3. **build 与 deploy 两个任务有什么区别？**
   （待填写：build 负责检出源码、配置 Python、安装依赖、执行 `mkdocs build --strict` 并上传 `site/` 构建产物；deploy 等待 build 成功后（`needs: build`），用官方 deploy-pages Action 把构建产物发布到 GitHub Pages。）

4. **只修改 report/README.md 会触发部署吗？为什么？**
   （待填写：不会。工作流的 `paths` 过滤器只匹配 docs/**、mkdocs.yml、requirements.txt 和工作流文件，report/ 不在其中，因此推送报告不会触发构建部署。）

5. **本次方案为何无需创建 gh-pages 分支？**
   （待填写：官方 Pages Actions 方案把 `site/` 作为 artifact 上传，再由 deploy-pages Action 直接部署，网站内容不依赖任何分支，Pages 的发布来源设置为 GitHub Actions 即可。）
