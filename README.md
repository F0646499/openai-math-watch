# OpenAI 数学突破监控

一个纯静态单页应用，定期检查 GitHub 公共仓库 `openai/math` 的 `main/history.md`，在内容发生变化时显示新增行，并可选发送浏览器通知。

## 访问

当前上线链接：<https://openai-math-watch.app.workbuddy.host/?sharecode=AY2HALLCBD>

GitHub Pages 待绑定：当前 GitHub CLI 授权为只读应用令牌，无法创建仓库或推送代码。重新授权后可发布到专用仓库。

## 文件说明

- `index.html` — 页面主体、监控逻辑与设置界面
- `manifest.webmanifest` / `icon-192.png` / `icon-512.png` — 添加到手机主屏幕所需的 PWA 文件
- `sw.js` — 离线缓存，首页网络优先

## 更新

修改 `index.html` 后推送到 `main` 分支，GitHub Pages 会自动重新发布（通常几分钟内生效）。

注意：页面只在浏览器打开且处于前台时定时检查；下载记录保存在浏览器本地存储中。
