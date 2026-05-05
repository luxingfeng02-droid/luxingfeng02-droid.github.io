# 路兴锋个人简历展示页

这是一个用于 GitHub Pages 的中文个人简历展示页，目标岗位为京东采销、电商运营、商品运营方向。

## 文件结构

- `index.html`：GitHub Pages 首页
- `assets/luxingfeng-cv.pdf`：可下载的完整 PDF 简历
- `assets/resume-preview.png`：首页 PDF 预览图
- `.nojekyll`：让 GitHub Pages 直接按静态文件发布

## 发布到 GitHub Pages

1. 在 GitHub 新建公开仓库：`luxingfeng02-droid.github.io`
2. 将本目录下所有文件上传到仓库根目录
3. 进入仓库 `Settings` -> `Pages`
4. Source 选择 `Deploy from a branch`
5. Branch 选择 `main`，目录选择 `/root`
6. 保存后访问：`https://luxingfeng02-droid.github.io`

## 本地预览

直接用浏览器打开 `index.html` 即可预览页面。若希望模拟线上路径，也可以在本目录运行：

```bash
python3 -m http.server 8080
```

然后访问 `http://localhost:8080`。
