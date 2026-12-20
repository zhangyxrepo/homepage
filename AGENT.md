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

- 页脚保留原有 `hits.sh/zhangyxrepo.github.io/homepage.svg` 计数。Flag Counter 从地图首次加载时开始按 IP 估算国家和地区，两项统计独立，无法从原计数还原历史地区。
- 沿用计数器 ID `VXSO`。点击缩略图查看[地区统计](https://info.flagcounter.com/VXSO)，点击 “Visitor map” 打开[交互地图](https://s05.flagcounter.com/gmap/VXSO/)。统计页公开最近访客的大致地区和访问时间，不显示原始 IP。
- 若地图长时间不更新，先检查图片请求和统计页。[服务说明](https://flagcounter.com/faq.html) 提到免费计数器超过 30 天没有新访客可能被移除。
- 本地预览也可能计入访问。反复调试排版时可拦截两个统计图片请求，线上验收时确认图片和两个链接均可用。
- GitHub Pages 只托管静态文件，旧的 `record_ip.php` 不执行。不要把访客日志或私密凭据放入公开仓库。
