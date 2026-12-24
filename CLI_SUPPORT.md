# 主流媒体平台 CLI / AI 自动发动态支持度调研

> 调研日期：**2026-12-24**  
> 目标：为「**一键同步发布动态到多平台**」评估各平台的 **本机已装 CLI**、**GitHub 开源方案**、**官方 API 友好度** 与 **风控难度**。

## 一、本机已安装工具盘点

| 命令 / 工具 | 位置 / 来源 | 覆盖平台 | 状态 |
| --- | --- | --- | --- |
| `tg` (`tg-cn`, `tg-uk`, `tg-upload-guard`) | `~/.local/bin` (`uv`: `kabi-tg-cli`) | **Telegram** | 已安装，可直接调用 |
| `twitter` / `x` / `x-sync-ego` / `twscrape` | `~/.local/bin` (`uv`: `twitter-cli`, `twscrape`) | **X (Twitter)** | 已安装，可直接调用 |
| `bit` (`qwerprog/bili-tools` v1.0.4) | `~/.local/bin/bit` (Rust) | **Bilibili 全能 CLI** | 已安装（支持 `--json`、`live`/`video`/`feed`/`user`/`fav`/`later`/`history`；暂无发布新动态子命令） |
| `lyblive` | `~/.local/bin/lyblive` | **Bilibili 直播** | 已安装（标题、弹幕、状态） |
| `yt-dlp` | `~/.local/bin/yt-dlp` | **YouTube / B站 / TikTok 等** | 已安装（下载/元信息，非发布） |

---

## 二、各平台 CLI 工具与自动发布支持矩阵

| 平台 | 支持等级 | 本机现状 | GitHub / 开源推荐方案 | 接入方式与风控备注 |
| --- | :---: | --- | --- | --- |
| **Telegram** | ★★★★★ | `tg` 已装 | [`humanwhocodes/crosspost`](https://github.com/humanwhocodes/crosspost) / Bot API | 官方 Bot API 与 MTProto 极其友好，几乎零风控 |
| **Discord** | ★★★★★ | 未装 | Webhook / [`humanwhocodes/crosspost`](https://github.com/humanwhocodes/crosspost) | 一条 `curl` Webhook 即可发图文动态，零风控 |
| **X (Twitter)** | ★★★★☆ | `twitter`, `x`, `twscrape` 已装 | `twitter-cli` / [`humanwhocodes/crosspost`](https://github.com/humanwhocodes/crosspost) | 官方 API 付费限额；Cookie/CLI 方式注意频率限制 |
| **Bilibili（B站）** | ★★★★☆ | `bit` v1.0.4 (`bili-tools`)、`lyblive` | [`qwerprog/bili-tools`](https://github.com/qwerprog/bili-tools) / [`biliup/biliup`](https://github.com/biliup/biliup) / [`dreammis/social-auto-upload`](https://github.com/dreammis/social-auto-upload) | `bit` 适合 AI/脚本读写直播、视频与动态时间线（支持 `--json`）；视频投稿用 `biliup`，发布动态建议用 `social-auto-upload` |
| **YouTube** | ★★★★☆ | `yt-dlp`（仅下载） | YouTube Data API v3 / `social-auto-upload` | 视频上传 API 成熟（有配额）；社区帖子开放度有限 |
| **LinkedIn** | ★★★★☆ | 未装 | [`humanwhocodes/crosspost`](https://github.com/humanwhocodes/crosspost) / [`profullstack/social-poster`](https://github.com/profullstack/social-poster) | 官方 OAuth 发帖接口较规范 |
| **Reddit** | ★★★★☆ | 未装 | 官方 API (OAuth) / [`profullstack/social-poster`](https://github.com/profullstack/social-poster) | API 规范，但需注意版规与账号 Karma 门槛 |
| **Douyin（抖音）** | ★★★☆☆ | 未装 | [`dreammis/social-auto-upload`](https://github.com/dreammis/social-auto-upload) (`sau`) | 无个人开放发帖 API，主流依赖 Playwright 创作者中心自动化 |
| **Kuaishou（快手）** | ★★★☆☆ | 未装 | [`dreammis/social-auto-upload`](https://github.com/dreammis/social-auto-upload) (`sau`) | 同上，走 `sau` 统一 CLI + 本地 Cookie |
| **WeChat（公众号/视频号）** | ★★★☆☆ | 未装 | 公众号官方 API / `social-auto-upload`（视频号） | **公众号**有正式接口（需认证/IP 白名单）；**视频号/朋友圈**受限 |
| **Xiaohongshu（小红书）** | ★★☆☆☆ | 未装 | [`jackwener/xiaohongshu-cli`](https://github.com/jackwener/xiaohongshu-cli) / [`dreammis/social-auto-upload`](https://github.com/dreammis/social-auto-upload) | **风控最严**：签名/验证码/设备指纹严格，建议仅低频图文 + 浏览器会话 |
| **TikTok（海外）** | ★★★☆☆ | 未装 | Content Posting API / `social-auto-upload` / `social-poster` | 官方 API 审核较严，个人自动化常走浏览器方案 |
| **Instagram** | ★★☆☆☆ | 未装 | Meta Graph API / [`profullstack/social-poster`](https://github.com/profullstack/social-poster) | 仅专业/商业号开放 Graph API，个人号受限 |
| **WhatsApp** | ★★☆☆☆ | 未装 | Cloud API（仅商业号） | 无通用个人动态/群发 CLI，封号风险高 |
| **Facebook** | ★★☆☆☆ | 未装 | Meta Graph API（主页） | 个人主页发动态限制多，公共主页可用 API |
| **Snapchat** | ★☆☆☆☆ | 未装 | 基本无成熟开源发帖 CLI | 封闭度高，不建议纳入首版自动同步 |

---

## 三、推荐的「一键多平台同步」落地方案

按 **稳 → 快 → 少风控** 拆成三层接入，用一个统一入口脚本（例如 `sync-post`）编排：

1. **第一层（立即可用、零风控，API/本机 CLI 直连）**
   - **Telegram**（复用本机 `tg` 或 Bot API）
   - **Discord**（Webhook `curl`）
   - **X / Twitter**（复用本机 `twitter` / `x`）
   - **LinkedIn / Reddit**（官方 OAuth 或 [`humanwhocodes/crosspost`](https://github.com/humanwhocodes/crosspost)）
2. **第二层（国内内容平台统一 CLI）**
   - 安装 [`dreammis/social-auto-upload`](https://github.com/dreammis/social-auto-upload)（`sau`）覆盖 **抖音 / 快手 / B站 / 小红书 / 视频号**
   - B站长视频投稿可叠加 [`biliup/biliup`](https://github.com/biliup/biliup)
3. **第三层（小红书等严风控平台）**
   - 单独设为 **半自动确认 / 仅草稿箱模式**（或使用 [`jackwener/xiaohongshu-cli`](https://github.com/jackwener/xiaohongshu-cli) + 低频发送），避免触发滑块或风控限流。

### 统一草稿格式建议（`post.yaml` / `post.md`）

```yaml
text: "这里写统一文案正文"
tags: ["AI", "开发"]
images: []      # 图片路径列表（可选）
video: ""       # 视频路径（可选）
targets:
  - telegram
  - discord
  - x
  - bilibili
  - xiaohongshu # 建议默认 draft 模式
dry_run: true   # 正式发帖前先预览
```
