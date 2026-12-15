# 左文钰 · AI 编导作品集

面向「AI 编导实习生（成都）」投递的作品集单页站点。纯静态：`index.html` + `assets/`，不依赖构建工具、不需要服务器。

板块：作品（六件）、案例设计（三组分镜横滑）、IP 设计（造型与意象）、方法、数据、经历、工具、联系方式。

## 一、网页上传（不用命令行，最省事）

1. 登录 GitHub，右上角 **+ → New repository**。
2. 仓库名填 `portfolio`（英文、数字或连字符），可见性选 **Public**（免费版 Pages 需要公开仓库），不勾 README，点 **Create repository**。
3. 进入空仓库，点 **uploading an existing file**（或 Add file → Upload files）。
4. 把本文件夹里的全部内容拖进去：`index.html`、`README.md`、`assets` 整个文件夹（含 `assets/opt/` 图片）。注意保持目录结构，别把图片摊到根目录；`.nojekyll` 是隐藏文件，系统不显示时可跳过。
5. 底部点 **Commit changes**。
6. 打开 **Settings → Pages**：Source 选 `Deploy from a branch`，Branch 选 `main`，目录选 `/ (root)`，**Save**。
7. 等 1–2 分钟，顶部出现站点地址，形如 `https://<你的用户名>.github.io/portfolio/`。

这个地址就是线上作品集，可以直接发给招聘方。

## 二、命令行（装了 git）

```bash
cd 本文件夹
git init
git add .
git commit -m "portfolio: 左文钰 AI 编导作品集"
git branch -M main
git remote add origin https://github.com/<用户名>/<仓库名>.git
git push -u origin main
```

推完同样去 Settings → Pages 选 `main` / `root` 保存。

## 三、更新内容

改完文件后重新上传覆盖即可（Add file → Upload files → 拖入 → Commit），Pages 约 1 分钟自动重新发布。

## 四、说明

- **图片已本地化并压缩**：45 张图都在 `assets/opt/` 里，WebP 格式、合计约 3.5MB（原图 10MB），页面用相对路径引用，不依赖外部图床，仓库拷到哪里都能直接打开。
- **加载策略**：首屏图预加载，其余图片懒加载（滚到附近才请求），首屏不会一次性拉全部图片。
- **字体**：中文标题与正文通过 `miaoda.feishu.cn` 的字体接口加载，属公开可访问资源；取不到时回退系统字体，排版不会垮。
- **交互**：三处横向滑轨支持鼠标拖拽、左右箭头、触屏滑动；作品图可点击放大。
- **成片**：没有内嵌视频，走各作品页的百度网盘链接，提取码统一 1010。
- 仓库设为 Private 时 Pages 需付费账户才能发布，用 Public 免费。
- 国内访问 `github.io` 偶尔偏慢，必要时可把同一份文件放对象存储 + 自有域名。
