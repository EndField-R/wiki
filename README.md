# EndField Wiki

[访问文档](https://endfield-r.github.io/wiki/)。公开站点由本仓库的 Markdown 构建，OMV 文档位于 `docs/omv/`。

## 修改文档

1. 修改 `docs/` 下对应的 Markdown。新增页面时，在 `mkdocs.yml` 的 `nav` 下添加相对 `docs/` 的路径。每个产品可使用独立子目录和 `index.md`。
2. 将插图放入 `docs/assets/<产品>/`，从正文用相对路径引用。页面之间链接到相对的 `.md` 文件，Zensical 会生成网页链接。
3. 在本地预览或构建。提交文档、图片和导航到 `main`（也可以先开 PR，再合并）。
4. 在仓库 **Actions → Publish EndField Wiki** 查看构建及部署结果。部署成功后刷新公开站点。需要重新部署时可在同一页面选择 **Run workflow**。

## Windows 本地预览

安装 Python 3.13，在仓库根目录打开 PowerShell，首次运行：

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

编辑时运行以下命令，在浏览器打开终端给出的本地地址。保存 Markdown 后即可预览，按 Ctrl+C 结束。

```powershell
.\.venv\Scripts\zensical.exe serve
```

提交前可执行与 CI 相同的干净构建：

```powershell
.\.venv\Scripts\zensical.exe build --clean
```

## 复用发布流程

沿用 `mkdocs.yml`、`requirements.txt` 和 `.github/workflows/deploy.yml`，替换产品目录、导航、站点名、`site_url` 和 `repo_url`。目标仓库在 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**。若默认分支不同，同步修改工作流的推送分支。构建输出 `site/` 由 Actions 直接部署。

参见 [Zensical 安装](https://zensical.org/docs/get-started/) 和 [GitHub Pages 部署说明](https://zensical.org/docs/publish-your-site/)。
