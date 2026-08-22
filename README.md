# 简洁个人主页模板

## 1. 填写信息

用任意文本编辑器打开 `index.html`，搜索“你的”“学校名称”“导师姓名”等占位文字并替换。链接都写在 `href="..."` 中。

## 2. 更换头像

1. 新建 `assets` 文件夹，把头像放进去并命名为 `profile.jpg`。
2. 在 `index.html` 找到“使用头像时”的注释。
3. 按注释说明，把头像占位的 `<div>` 替换为 `<img>`。

建议使用正方形照片，页面会自动裁剪成圆形。

## 3. 增删内容

- 复制一整段 `<article>...</article>` 可以增加教育经历、论文或项目。
- 删除不需要的 `<section>...</section>` 可以移除整个栏目。
- 颜色在 `style.css` 第一行的 `--accent` 中修改。

## 4. 发布到 GitHub Pages

1. 在 GitHub 新建公开仓库，名称必须是 `你的GitHub用户名.github.io`。
2. 把本文件夹里的所有文件上传到仓库根目录。
3. 打开仓库的 `Settings → Pages`。
4. 在 `Build and deployment` 中选择 `Deploy from a branch`，分支选择 `main` 和 `/ (root)`，然后保存。
5. 稍等片刻，访问 `https://你的GitHub用户名.github.io`。

以后修改内容并上传，网页会自动更新。
