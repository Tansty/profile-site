# 个人简历与项目作品集

这是一个纯静态个人展示站，可以直接部署到 GitHub Pages，不需要 Python、Node 或后端服务。

## 文件

- `index.html`：网页简历与项目作品集
- `styles.css`：页面样式
- `.nojekyll`：让 GitHub Pages 原样发布静态文件

## GitHub Pages 部署

1. 在 GitHub 新建一个仓库，例如 `profile-site`。
2. 把本目录下的文件提交到仓库根目录。
3. 打开仓库 `Settings` -> `Pages`。
4. Source 选择 `Deploy from a branch`。
5. Branch 选择 `main`，目录选择 `/root`。
6. 保存后等待 Pages 生成访问地址。

发布前建议再核对一遍网页内容，尤其是日期、百分比和项目指标。
