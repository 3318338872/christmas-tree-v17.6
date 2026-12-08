# christmas-tree-v17.6 · 圣诞树动态页

**在线地址：** https://3318338872.github.io/christmas-tree-v17.6/

单文件 HTML，零依赖、零外链：双击 `christmas-tree-v17.6.html` 就能在浏览器里直接看，不需要服务器，也不需要联网。

## 页面里有什么

- 3200+ 粒子的 3D 螺旋圣诞树，缓慢自转，有体积感和辉光
- 顶端星星：脉动光晕 + 旋转光束 + 十字星芒
- 星空闪烁、偶发流星、三层视差飘雪
- 彩灯沿锥面亮灭（金、红、青、粉、暖白、绿）
- 交互：点击 / 点按任意位置放一片烟火；鼠标左右移动可以让树转动
- 自适应手机竖屏，HiDPI 屏自动高清渲染

## 部署到 GitHub Pages（不用装 git，全程网页操作）

1. 登录 GitHub，右上角 `+` → **New repository**。
   - Repository name 填 `christmas-tree-v17.6`
   - 可见性选 **Public**（免费账号的 Pages 只支持公开仓库）
   - 不要勾选 README / .gitignore，直接 **Create repository**

2. 进入空仓库页面，点中间那行 **uploading an existing file**。
   - 把 `christmas-tree-v17.6.html` 拖进去
   - **建议把文件名改成 `index.html`**，这样别人打开根网址直接就是圣诞树，不用带长文件名
   - 下方 **Commit changes**

3. 仓库顶部 **Settings** → 左侧 **Pages**。
   - Source 选 **Deploy from a branch**
   - Branch 选 `main`，目录选 `/ (root)` → **Save**

4. 等 1～2 分钟（页面顶部会出现绿色的 "Your site is live at …"），访问：
   `https://<你的用户名>.github.io/christmas-tree-v17.6/`

   如果文件没改名，则访问
   `https://<你的用户名>.github.io/christmas-tree-v17.6/christmas-tree-v17.6.html`

5. 手机上打开同一个网址就能看，浏览器菜单里选「添加到主屏幕」，点开像 App 一样全屏。

## 以后改内容怎么办

在仓库里点开 `index.html` → 右上角铅笔图标编辑 → Commit，Pages 会在 1 分钟左右自动重新发布；也可以再走一次 upload 覆盖同名文件。

## 常见问题

- **访问 404**：Pages 首次构建要 1～2 分钟；确认仓库是 Public、分支名是 `main`、目录是 `/ (root)`。
- **样式没生效 / 白屏**：这个页面本身不引用任何外部文件，正常不会出现；若出现，先 `Ctrl + F5` 强刷。
- **想要自己的域名**：Settings → Pages → Custom domain 填写域名，并在域名商处加一条 CNAME 指向 `<用户名>.github.io`。
- **不想用 GitHub**：这是单文件页面，把 `index.html` 直接拖进 Netlify Drop / Vercel 也能立刻得到一个网址。

## 版本

`v17.6` · 2026-12
