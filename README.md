# wang-x6927.github.io

我的个人主页源码。纯 HTML 与 CSS 手写，无框架、无外部依赖，托管于 GitHub Pages。

- 访问地址：https://wang-x6927.github.io
- 源码仓库：https://github.com/Wang-x6927/wang-x6927.github.io

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `index.html` | 页面结构与全部文案（名字、介绍、项目等都在这里改） |
| `styles.css` | 全部样式，顶部变量区可改配色 |
| `favicon.svg` | 站点图标 |
| `.nojekyll` | 告诉 GitHub Pages 按纯静态文件发布，不做 Jekyll 处理 |

## 本地预览

直接双击 `index.html` 用浏览器打开即可，无需安装任何软件。

## 如何更新

修改文件后，在 Git Bash 中执行：

```bash
cd "F:/储存/BUDDY/2026-12-25-18-10-02/wang-x6927.github.io"
git add .
git commit -m "更新主页内容"
git push
```

推送后 GitHub Pages 会自动重新构建，通常 1–3 分钟生效。
