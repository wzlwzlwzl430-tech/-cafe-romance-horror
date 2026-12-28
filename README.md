# 黄昏咖啡店的约定 · 3D（GitHub Pages 静态站）

独立网站版，不依赖 Muse：存档保存在浏览器 localStorage，资源全部相对路径，
加载界面显示真实下载 MB / 百分比 / 速度。

## 部署到 GitHub Pages

1. 把本目录里的全部文件（`index.html`、`assets/`、`.nojekyll`）上传到仓库根目录
   （仓库 `wzlwzlwzl430-tech/-cafe-romance-horror`）。
2. 仓库 Settings → Pages → Build and deployment → Source 选
   “Deploy from a branch”，Branch 选 `main` / `(root)`，保存。
3. 等一两分钟，打开 `https://wzlwzlwzl430-tech.github.io/-cafe-romance-horror/`
   就能玩（手机浏览器也可以）。

## 文件

- `index.html` — 入口（含首屏加载界面，JS 下载期间不白屏）
- `assets/index-*.js` — 游戏程序（约 0.91 MB，Pages 会 gzip 传输）
- `assets/index-*.css` — 样式
- `assets/cafe_scene-*.glb` — 咖啡店 3D 模型（0.54 MB，大厅出来后后台下载，
  进店前显示 MB 进度）
- `.nojekyll` — 让 Pages 原样托管文件
