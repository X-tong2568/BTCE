# BTCE 5.6 — B站动态/直播监控系统

基于 Python + Playwright 的 Bilibili UP 主动态和直播自动化监控系统，支持多通道实时通知及自动发布动态。

[![Python](https://img.shields.io/badge/python-3.9%2B-blue)](https://www.python.org/)
[![Playwright](https://img.shields.io/badge/Playwright-1.40%2B-45ba4b)](https://playwright.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

![BTCE 架构图](mermaid-diagram.png)

## 版本演进

| 版本 | 主要变更 |
|------|---------|
| **v5.6** | opus 动态正文/图片解析；有正文不截图 |
| **v5.5** | 无图动态改文本+截图；卡片失败补文本；置顶取消/恢复通知 |
| **v5.4** | 官方新动态/直播图文卡片 + 群别名管理 |
| **v5.3** | 超时后弃用卡死页面，连续2次超时重建浏览器 |
| **v5.2** | QQ推送模板统一文-文-图（图片放末尾） |
| **v5.1** | 归档提交附加共同作者标识 |
| **v5.0** | QQ 官方 Bot 双通道接入（NapCat 保留） |
| **v4.22** | 粉丝互动改为月文件索引（comments/YYYY-MM） |
| **v4.21** | 置顶评论物理并入 ttkj 归档；粉丝互动按月索引 |
| **v4.20** | 置顶游标供 EchoWatch 联合归档 |
| **v4.19** | GitHub 私有仓库通知归档（MD/CSV+索引） |
| **v4.18** | 无更新告警只统计置顶评论；重启区分整机/进程 |
| **v4.17** | 卡片字号加大、图片缩至1/3、签名居中、短内容自动放大 |
| **v4.16** | 置顶评论截图改为固定宽度卡片渲染 |
| **v4.15** | 开播与标题同轮变化：QQ/邮件只推开播，B站动态照常发布 |
| **v4.14** | 置顶动态自动发现：API module_tag 识别置顶，更换时邮件通知管理邮箱，1h定时检测 |
| **v4.13** | 动态类型过滤：排除B站开播自动生成的 DYNAMIC_TYPE_LIVE_RCMD 动态，通过 config.DYNAMIC_SKIP_TYPES 配置 |
| **v4.12** | 邮件HTML统一备份：send_email() 发送前自动保存到 sent_emails/，覆盖全部邮件类型 |
| **v4.11** | B站动态发布末尾附加评论纯文本+MD5去重标记，避免重复动态被B站拿下 |
| **v4.10** | 直播标题更新同步B站话题：封面图+新标题+时间+链接+房间状态标签（加密/锁定/隐藏/付费） |
| **v4.9** | B站推送评论直达链接：rpid穿透Shadow DOM + `#reply{rpid}` 双链接 + `@机器人 测试` 显示当前置顶 |
| **v4.8** | 性能优化：Playwright页面复用（3-4s/轮）+ 滚动优化（5→3次）+ 检查间隔缩短（8→6s）+ 浏览器重启间隔延长（10→100轮） |
| **v4.7** | 管理群独立 + Cookie远程更新（@机器人指令→邮箱二维码→扫码→自动保存）+ 测试指令增强（轮次/成功率展示） |
| **v4.6** | 直播通知附加房间状态标签：room_init API 补充 encrypted/锁房/隐藏/付费/拜年纪，消息中标记 🔒密码保护 等 |
| **v4.5** | 修复 B站旧版 API 下线（404），更换 polymer 新版接口；API 独立健康统计+P1/P2告警+日报双通道 |
| **v4.4** | QQ群 @机器人 指令实时更换置顶动态ID：NapCat HTTP回调 + 权限校验 + 持久化+内存即时生效 |
| v4.3 | 三通道推送模式可配置：QQ/邮件/B站各自可选 text/screenshot 模式，截图延迟到B站发布不阻塞通知 |
| v4.2 | 自动发布B站动态：置顶评论变更时自动发图文动态（话题+截图+跳转链接），config开关控制 |
| v4.1 | 置顶评论截图推送：高DPI `#comment` 元素截图，替换文字+表情+图片，失败兜底旧格式 |
| v4.0 | 架构升级：API 动态列表 + 手动配置置顶 ID + 新动态卡片截图 + 双通道推送 |
| v3.0 | 本地重构版 |
| v2.0 | 云端部署版（BTCE2.0） |
| v1.0 | 初始版本：Playwright 抓取置顶评论 + 邮件/QQ 通知 |

## 核心功能

1. **置顶评论监控** — Playwright 打开置顶动态，抓取置顶评论文字+图片，变化时推送邮件/QQ/B站；推送模式三通道可配（screenshot 模式使用固定宽度卡片渲染）；支持 NapCat 与 QQ 官方 Bot 双通道并行（v5.0；v5.4 默认关闭 NapCat），支持 QQ 群 @机器人 实时更换置顶动态ID（两通道均可）
2. **新动态检测** — API 定时获取动态列表，差集比对发现新动态；官方通道使用图文卡片，无配图改发文本+截图（v5.5）；opus 正文/图片解析与有正文不截图（v5.6）
3. **直播监控** — 轮询 B站直播 API，开播/下播/标题变化即时通知；官方通道使用图文卡片，无封面改发文本（v5.5）；标题更新自动发布B站动态（封面+链接+房间状态标签）
4. **多通道通知** — 邮件（HTML 格式）+ QQ 群（NapCat / 官方 Bot 双通道，文字/CQ码图片/图文卡片）+ B站动态话题
5. **系统运维** — 健康检查、性能监控、日志轮转、浏览器自动重启、P1/P2 告警
6. **通知归档** — 置顶评论/开播/下播/标题修改/新动态自动归档到 GitHub 私有仓库，按月生成可搜索 MD/CSV；置顶评论直接写入 `ttkj/`，粉丝互动按月汇总；图片内联，README 自动索引

## 项目结构

```
BTCE/
├── main.py                    # 程序入口
├── monitor.py                 # 核心监控逻辑（v5.6: 有正文不截图 + QQ 正文适配）
├── pinned_card_renderer.py    # 置顶评论卡片渲染（v4.17：字号/图片宽度/签名位置）
├── auto_publish.py            # B站动态自动发布模块（v4.2）
├── bili_api.py                # B站动态列表 API 客户端（v5.6: opus 正文/图片）
├── pinned_dynamic_monitor.py  # 置顶自动发现+手动/自动双模式（v5.5: 取消/恢复复核）
├── live_monitor.py            # 直播状态监控
├── monitor_scheduler.py       # 直播监控调度器
├── render_comment.py          # 评论渲染与变化检测
├── email_renderer.py          # 邮件 HTML 模板（v5.6: 无截图展示正文）
├── archive_utils.py           # 通知归档：MD/CSV+图片+GitHub提交（v4.22）
├── email_utils.py             # SMTP 邮件发送
├── qq_message_generator.py    # QQ 消息生成（v5.6: 降级消息带正文）
├── qq_utils.py                # QQ 消息推送（双通道 + 官方卡片/文本兜底，v5.5）
├── qq_callback_server.py      # QQ 回调服务器（双入口 + 官方群别名管理，v5.4）
├── cookie_renewer.py          # Cookie远程更新（v4.7）
├── color_config.py            # 邮件渐变色配置
├── config.py                  # 主配置（末尾 from config_custom import *）
├── config_custom.example.py   # 个性化文案配置模板（v4.14: config_custom模式）
├── config_email.example.py    # 邮箱配置模板
├── config_qq.example.py       # QQ/NapCat + 官方 Bot 配置模板（v5.5: 卡片开关）
├── config_github.example.py   # GitHub 归档配置模板（v4.19）
├── health_check.py            # 健康检查
├── performance_monitor.py     # 性能监控+P1/P2告警+日报
├── status_monitor.py          # 状态监控（无更新时长告警）
├── self_monitor.py            # 直播失败计数器
├── retry_decorator.py         # 重试装饰器
├── logger_config.py           # 日志配置
├── get_cookies.py             # Cookie 获取工具
├── manual_publish.py          # 手动发布B站动态工具
├── qbot/                      # QQ 官方 Bot 适配器（独立进程）
├── assets/                    # 卡片资源（示例签名 PNG）
├── DEPLOY.md                  # 完整部署指南
├── requirements.txt           # Python 依赖
├── LICENSE                    # MIT 开源协议
├── mermaid-diagram.png        # 架构流程图
└── .gitignore                 # Git 忽略规则
```

> QQ 官方 Bot 通道依赖仓库内 `qbot/` 子目录（独立进程）；完整部署步骤见 `DEPLOY.md`。

## 快速开始

### 1. 环境准备
```bash
pip install -r requirements.txt
playwright install chromium
```

系统依赖（中文字体、emoji 字体、Playwright 系统库）见 `DEPLOY.md` 第 1 节。

### 2. 获取 Cookie
```bash
python get_cookies.py
```
或手动从浏览器导出 Cookie 保存为 `cookies.json`。

### 3. 配置
```bash
cp config_email.example.py config_email.py      # SMTP + 收件人
cp config_qq.example.py config_qq.py            # NapCat 群号 + 可选官方 Bot
cp config_custom.example.py config_custom.py    # 个性化文案（可选，不填用通用默认）
cp config_github.example.py config_github.py    # GitHub 通知归档（可选，不填则关闭）
cd qbot
cp config_custom.example.py config_custom.py    # 官方 Bot 凭证/群 openid
cd ..
```
编辑配置文件，填入真实信息。qbot 的完整配置步骤见 `qbot/README.md`。

在 `config.py` 中设置：
- `UP_UID`：监控的 UP 主 UID
- 其他配置项见下方配置说明表
- **个性化文案**：复制 `config_custom.example.py` → `config_custom.py` 后修改，自动覆盖 `config.py` 默认值（gitignored，不会被部署覆盖）

### 4. 运行
```bash
python main.py
```

后台运行（Linux）：
```bash
pm2 start main.py --name bili-monitor --interpreter python3
```

### 5. 官方 Bot 通道（v5.4 默认）

需要常驻仓库内 `qbot/` 进程（监听 `127.0.0.1:8089`）：

1. 在 `qbot/config_custom.py` 配置 `QBOT_ENV=prod`、`QBOT_APP_ID`、`QBOT_APP_SECRET`、`QBOT_BOT_OPENID`；
2. 配置 `QBOT_CALLBACK_FORWARD_URL = "http://127.0.0.1:15510/official/callback"`；
3. 在 BTCE 的 `config_qq.py` 设置 `QQ_OFFICIAL_ENABLED = True`、`QQ_OFFICIAL_GROUPS = ["test1"]`（别名，不是 QQ 群号）；
4. 把管理员 `member_openid` 填入 `QQ_OFFICIAL_ADMIN_OPENIDS`（不是 QQ 号）；
5. 先启动 qbot，重启 BTCE；在群里 @ 机器人发 `状态` 验证。

v5.4 起默认只走官方通道（`QQ_NAPCAT_ENABLED = False`）；如需回滚 NapCat，把该开关改回 `True`。
qbot 的安装、群 openid 发现和 HTTP 契约见 `qbot/README.md`；完整服务器部署见 `DEPLOY.md`。

## 配置说明

| 配置项 | 位置 | 说明 |
|--------|------|------|
| 监控目标 | `config.py` `UP_UID` / `UP_NAME` | UID + 名称 |
| 置顶动态 ID | `config.py` `PINNED_DYNAMIC_ID` | v4.14起API自动识别，也可手动指定 |
| 置顶更换检测间隔 | `config.py` `PINNED_CHECK_INTERVAL` | 默认 3600s（1小时） |
| 动态类型过滤 | `config.py` `DYNAMIC_SKIP_TYPES` | 排除自动生成的动态类型（v4.13） |
| 检查间隔 | `config.py` `CHECK_INTERVAL` | 默认 6 秒 |
| 推送模式 | `config.py` `QQ_MODE`/`EMAIL_MODE`/`BILI_MODE` | text=文字+图片, screenshot=卡片渲染 |
| 卡片渲染 | `config.py` `CARD_*` | 宽度/常规字号/短内容字号/评论图宽度/签名路径；签名可在 config_custom.py 覆盖 |
| 个性化文案 | `config_custom.py` | 覆盖通用默认值（QQ消息/邮件标题等），gitignored |
| 邮箱 | `config_email.py` | SMTP + 收发人 |
| NapCat 推送 | `config_qq.py` | NapCat 机器人 API + QQ 群号（v5.4 默认关闭） |
| 官方 Bot | `config_qq.py` | 双通道开关、`QQ_OFFICIAL_GROUPS`、管理员 member_openid、qbot 地址 |
| 官方卡片 | `config_qq.py` `QQ_CARD_ENABLED` | 新动态/直播图文卡片；无配图改发文本+截图（v5.5） |
| qbot | `qbot/config_custom.py` | 官方 Bot 凭证、群 openid、管理员、转发口令（模板 `qbot/config_custom.example.py`） |
| GitHub 归档 | `config_github.py` | 私有仓库/Token/开关/共同作者 trailer（模板 `config_github.example.py`） |
| 浏览器参数 | `config.py` `BROWSER_CONFIG` | headless 模式 |

> `QQ_GROUP_IDS` 填 QQ 群号（NapCat）；`QQ_OFFICIAL_GROUPS` 填 qbot 群别名（官方），两个列表独立维护。

### 卡片签名

- 默认使用 `assets/signature_example.png`（内容为 BTCE）作为示例签名。
- 实际使用时在 `config_custom.py` 中设置 `CARD_SIGNATURE_PATH = "assets/your_signature.png"`，支持 PNG/JPG/WebP/SVG。
- 真实签名只放本地或服务器，不要提交到公开仓库。

## 注意事项

- Cookie 约 7 天失效，需定期更新
- v4.14 起置顶动态 API 自动发现，无需手动更新 `PINNED_DYNAMIC_ID`
- 官方 Bot 通道依赖 qbot 常驻；`QQ_OFFICIAL_GROUPS` 是 qbot 群别名，`QQ_OFFICIAL_ADMIN_OPENIDS` 是 `member_openid`，都不是 QQ 号
- NapCat 里的 QQ 大版本会被腾讯强制更新（版本过低会拒绝登录），升级后需要重新扫码登录；详见 `DEPLOY.md` 第 6 节
- 请勿将 `config_email.py`、`config_qq.py`、`config_custom.py`、`config_github.py`、`cookies.json` 提交到公开仓库

## 免责声明

本项目仅供学习交流使用。使用者应遵守 Bilibili 平台的相关服务条款，不得用于任何违法违规用途。因使用本项目产生的任何后果由使用者自行承担，开发者不承担任何责任。
