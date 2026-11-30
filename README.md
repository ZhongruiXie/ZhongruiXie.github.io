# ZhongruiXie.github.io

基于 [Hugo](https://gohugo.io/) 与 [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 搭建的个人主页与博客，访问地址：https://zhongruixie.github.io/

## 分支说明

- `main`：网站源码分支（日常编辑与提交都在此分支进行）
- `gh-pages`：GitHub Actions 自动编译生成的静态页面分支（无需手动修改）

## 本地开发（Windows）

### 1. 克隆仓库（含 PaperMod 主题子模块）

```powershell
git clone --recursive https://github.com/ZhongruiXie/ZhongruiXie.github.io.git
cd ZhongruiXie.github.io
```

> 建议放在普通本地目录（如 `C:\Users\xzr05\Projects\ZhongruiXie.github.io`），不要放在 iCloud / Google Drive / OneDrive 同步目录中。

### 2. 安装 Hugo Extended

```powershell
winget install Hugo.Hugo.Extended
```

### 3. 本地预览

```powershell
hugo server -D
```

浏览器打开终端提示的 `http://localhost:1313/` 即可实时预览。

### 4. 发布更新

编辑完成后提交并推送到 `main` 分支，GitHub Actions 会自动编译并部署到 `gh-pages`：

```powershell
git add .
git commit -m "Update content"
git push origin main
```