# TPSH的小窝

个人博客，记录免费服务器的领取、攒分、部署与避坑经验。

- 纯静态站点，无后端、无数据库、无外部计费服务
- 部署目标：AWS Amplify Basic（$0/月）免费档
- 域名：tpsh816.loc.cc

## 结构

- `index.html` — 首页与文章列表
- `posts/` — 文章页
- `assets/style.css` — 样式
- `amplify.yml` — Amplify 构建配置（静态站，无构建步骤）

## 本地预览

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```
