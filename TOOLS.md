# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## What Goes Here

Things like:

- Camera names and locations
- SSH hosts and aliases
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Anything environment-specific

## Examples

```markdown
### Cameras

- living-room → Main area, 180° wide angle
- front-door → Entrance, motion-triggered

### SSH

- home-server → 192.168.1.100, user: admin

### TTS

- Preferred voice: "Nova" (warm, slightly British)
- Default speaker: Kitchen HomePod
```

## Why Separate?

Skills are shared. Your setup is yours. Keeping them apart means you can update skills without losing your notes, and share skills without leaking your infrastructure.

---

### 微信公众号

- app_id: 你的公众号AppID
- app_secret: 你的公众号AppSecret
- 配置方式：设置环境变量 `WECHAT_APP_ID` 和 `WECHAT_APP_SECRET`，或创建 `~/.wechat_mp_config` 文件

---

### Self-Improvement Skill

- 位置：`/home/ubuntu/.openclaw/workspace/skills/self-improving-agent`
- 日志目录：`/home/ubuntu/.openclaw/workspace/.learnings/`
- 使用：每次被纠正或遇到错误时，记录到对应的 .md 文件

---

### GitHub 推送（pk00749.github.io）

⚠️ **本机 `api.github.com` 被网络层 301 劫持到 github.com，GitHub REST API 完全不可用**（返回 HTML/404，不是 JSON）。不要再试 `https://api.github.com/...`。

**2026-12-14 起：直连 github.com:443 已被网络层阻断**（curl 超时、git push 报 "Operation too slow" / "Connection timed out"）。国内可用代理 `ghproxy.net`：

```bash
git push "https://<user>:<token>@ghproxy.net/https://github.com/pk00749/pk00749.github.io.git" main
git fetch "https://<user>:<token>@ghproxy.net/https://github.com/pk00749/pk00749.github.io.git" master
```
（用 `-c url."https://ghproxy.net/https://github.com/".insteadOf=...` 无效，因为 remote URL 里带用户名密码，前缀匹配不上。）

**唯一可靠姿势：git worktree + push 到 master 分支**
- 站点在 **master** 分支的 `_posts/`，默认分支 main 里没有 `_posts`
- workspace 仓库的 remote 已指向 `pk00749/pk00749.github.io`（凭据在 remote URL 里）

```bash
cd /home/ubuntu/.openclaw/workspace
git fetch origin master --depth=1
git worktree add /tmp/wt_master FETCH_HEAD
cp memory/stock/YYYY-MM-DD-XXX-stock-notice.md /tmp/wt_master/_posts/
cd /tmp/wt_master && git add _posts/<file> && git commit -m "..." && git push origin HEAD:master
cd /home/ubuntu/.openclaw/workspace && git worktree remove /tmp/wt_master --force
```
另外记得把同样的文件 commit 到 workspace 本地 main 分支。

### 东方财富公告正文抓取

`data.eastmoney.com/notices/detail/...` 页面是 JS 渲染的，web_fetch 抓不到正文。
**正确做法**：直接下 PDF → `https://pdf.dfcfw.com/pdf/H2_{公告ID}_1.pdf`，用 `pypdf` 提取文本。

Add whatever helps you do your job. This is your cheat sheet.
