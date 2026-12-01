Waline 客户端（本地同源副本）
================================

文件
  waline.js    @waline/client 2.15.8  dist/waline.js
  waline.css   @waline/client 2.15.8  dist/waline.css

为什么放本地
  主题原版从 unpkg.com 加载。unpkg 在国内时通时不通，一旦不通评论区就是
  一片空白，而且报错藏在 iframe / 控制台里，很难看出是 CDN 的问题。
  这两个文件加起来 180K，直接随站点发布，零外部依赖。

升级
  curl -sL https://cdn.jsdelivr.net/npm/@waline/client@<版本>/dist/waline.js  -o waline.js
  curl -sL https://cdn.jsdelivr.net/npm/@waline/client@<版本>/dist/waline.css -o waline.css
  然后同步改 layouts/_partials/comments/provider/waline.html 顶部的版本说明。

  升级前先看 https://github.com/walinejs/waline/releases —— v2 → v3 有配置项
  调整（emoji 结构、locale 字段名），不要跨大版本直接覆盖。
