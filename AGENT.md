# Yuxiang Zhang 的个人主页

## 仓库和发布

- 本地工作目录为 `~/Documents/ChatGPT/homepage`。进入项目后可用 `git rev-parse --show-toplevel` 核对仓库根目录。
- GitHub 公开仓库为 [zhangyxrepo/homepage](https://github.com/zhangyxrepo/homepage)。本地 `main` 跟踪 `origin/main`。
- `origin` 通过 HTTPS 拉取（`https://github.com/zhangyxrepo/homepage.git`），通过 SSH 推送（`git@github.com:zhangyxrepo/homepage.git`）。用 `git remote -v` 和 `git branch -vv` 核对。
- 正式主页为 [https://zhangyxrepo.github.io/homepage/](https://zhangyxrepo.github.io/homepage/)。推送到 `main` 后，在 [GitHub Actions](https://github.com/zhangyxrepo/homepage/actions) 查看对应提交的 `pages build and deployment`。发布和验收流程见 [AGENTS.md](./AGENTS.md)。

## 页面维护

- 直接编辑根目录的 `index.html` 和 `style.css`。图片和字体放在 `assets/`，使用相对路径，保留线上 `/homepage/` 子路径。
- `publication.html`、`code.html`、`service.html` 和 `teaching.html` 为旧链接保留跳转。
- 在仓库根目录运行 `python3 -m http.server 8000 --bind 127.0.0.1`，访问 [本地预览](http://127.0.0.1:8000/)。

## 访客统计

- 页脚通过 `hits.sh/zhangyxrepo.github.io/homepage.svg` 展示累计访问量。本地预览也可能计入访问。
- Statcounter 项目 `Yuxiang Zhang Homepage` 使用北京时间（`Asia/Shanghai`）。站主登录后在 `Recent Activity → Page View Activity` 查看逐次访问的 IP 和时间，在 `Visitor Activity` 查看访客记录。
- `index.html` 在 `</body>` 前加载 Statcounter 生成的无脚本统计图片。保持公开分享、统计 Cookie、热图和邮件报告关闭。不要恢复会公开最近访问时间的 Flag Counter。
- 改动统计时，先检查 `User/Public Access` 仅授权站主，并用未登录窗口确认明细页要求登录。调试时拦截 `c.statcounter.com` 和 `hits.sh` 请求，正式发布后再用一次真实访问验证入账。
- GitHub Pages 只托管静态文件，旧的 `record_ip.php` 不执行。不要把访客日志或私密凭据放入公开仓库。
