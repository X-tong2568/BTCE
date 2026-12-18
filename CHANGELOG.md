# Changelog

BTCE 各版本详细变更记录。简表见 [README.md](README.md#版本演进)。

## v5.8 — 归档补充 IP属地与评论直达链接 (2026-12)

- **IP属地归档**：`pinned_card_renderer.generate_pinned_card()` 新增可选 `meta_out` 输出参数，评论 API 与 DOM rpid 匹配后带回 `reply_control.location`；`monitor.py` 在置顶评论归档事件的 `extra` 中写入 `location`；`archive_utils.py` 为 ttkj 分组 CSV 增加 `location` 列，MD 元信息增加 `- IP属地：...` 行。
- **评论直达链接**：置顶评论归档 `source_url` 改为 `https://t.bilibili.com/{dynamic_id}#reply{rpid}`，无 rpid 时回退动态链接。
- **历史数据补齐**：本地扫描库按评论接口补扫 2022-07-25 之后的 5301 条评论 IP属地；归档仓历史 95 条实时置顶记录来源链接补上评论锚点（`#reply{rpid}`）。
- **验证**：`python -m unittest discover -s tests` 35 条通过；归档 CSV/MD / MD 元信息生成本地验证通过。

AI-assisted: Claude Code (Anthropic)

## v5.7 — 置顶评论抓取提速与卡死看门狗加固 (2026-12)

- **问题**：日报与日志分析显示，每轮监控耗时从 7～10 月的 3.0s 涨到 12 月的
  3.8～4.4s（11 月迁移到 2 核服务器后台阶式上涨），18000 轮日报送达时间从
  22:30 漂移到 23:06。阶段拆解后变慢全部落在 Playwright 页面阶段（3.6～4.0s），
  API 阶段稳定在 0.4s 左右。
- **修复**：`render_comment.py` 的 `get_pinned_comment()` 去掉每轮 3 次
  `window.scrollBy` 与 3×0.5s 固定等待。置顶评论在首屏 DOM 即可抓到，滚动
  0 次与 3 次结果完全一致；另移除因此不再使用的 `asyncio` 导入。
- **加固**：`monitor.py` 补两处兜底——① `new_page()` 加 15 秒超时，浏览器半死时
  弃用页面并重建浏览器；② 主循环每轮加 120 秒看门狗，单轮超时取消本轮并重建
  浏览器，避免循环静默卡死（日志、告警、日报全部停摆）。
- **验证**：本地真实抓取 3/3 成功；服务器临时脚本 4/4 成功，文本与 rpid 均与
  生产记录一致。部署后 56 轮统计：平均循环 4.00s（回到下限）、页面阶段
  2.16s、等待 1.32s、0 错误，页面阶段每轮省约 1.5s。加固分支用本地模拟卡死
  验证：15.0s / 120.1s 分别触发，重建原因正确；线上正常轮次不受影响。
- **部署**：更新 `render_comment.py` 与 `monitor.py`，服务器备份在
  `/root/BTCE2.0/bak_20261209/`（`render_comment.py` / `monitor.py`）。

AI-assisted: Claude Code (Anthropic)

## v5.6 — opus 动态解析与 QQ 通知适配 (2026-12)

- **动态发现补 features**：`feed/space` 请求增加 `features=itemOpusStyle`。
  不带该参数时，B站对 opus 新样式帖只返回旧结构骨架（`desc=null`），
  正文和图片不在响应里；本地实测 12 条动态有 8 条属于这种情况。
- **统一正文解析**：`bili_api` 按
  `desc.text → desc.rich_text_nodes → opus.summary.text →
  opus.summary.rich_text_nodes → archive.title` 提取正文；图片合并
  `major.draw.items` 与 `major.opus.pics`（去重），表情从两处 rich_text_nodes
  合并生成 `content_html`。
- **QQ 通知适配**：有正文时 `_build_new_dynamic_card` 使用正文和 opus 图片；
  有正文动态不再截图；无正文才截前 3 条。截图消息和降级消息都会带正文，
  有正文但没有截图时发送正常文本消息，不再套「推送超时/降级」文案。
- **邮件适配**：新动态邮件在无截图时直接展示正文 HTML；正文和截图都没有时
  提示点击链接查看原动态。
- **测试**：新增动态解析、QQ 消息、邮件正文兜底测试；全套 35 条 unittest 通过，
  Python 3.9 语法编译通过。
- **部署**：只更新 `bili_api.py`、`monitor.py`、`qq_message_generator.py`、
  `email_renderer.py`，未改动 config；备份在服务器
  `/root/BTCE2.0/.pre_20261202/`。

AI-assisted: Claude Code (Anthropic)

## v5.5 — QQ 推送兜底与置顶取消/恢复 (2026-11)

- **纯文本动态**：新动态没有图片和视频封面时，官方通道不再使用远程兜底图发
  `msg_type=8` 卡片，直接改发「文本 + 本地截图」。远程兜底图会失效并返回 404，
  平台侧下载失败会报 `40034141 图片转存失败`，整条卡片被拒。
- **qbot 卡片兜底**：`card` part 新增可选 `fallback_text`（≤2000 字）；卡片重试
  3 次后仍失败时，qbot 自动改发纯文本，避免入队成功但群里收不到消息。
  BTCE 会在卡片 part 内带上去掉 CQ 图片码的兜底文本。
- **置顶消失复核**：API 单次未返回置顶时不再立即判消失，改为后台每 60 秒复核
  一次、共 3 次，主监控循环不受阻塞；复核期间原 ID 回来视为 API 抖动，静默处理。
- **取消/恢复事件**：3 次复核都为空才确认「置顶已取消」，并继续监控原动态；
  同一 ID 重新置顶发「置顶已恢复」，换成其他 ID 发「置顶已更换」。首次发现
  使用独立的「置顶动态已发现」标题，不再套用「已更换」模板。
- **管理邮件**：发现/更换/取消/恢复四种事件统一使用同一套渐变模板，发送到
  `STATUS_MONITOR_EMAILS`；取消邮件注明系统会继续监控原动态。
- **弃用**：`QQ_CARD_FALLBACK_IMAGE` 不再参与发送，保留变量仅兼容旧配置。
- **文档**：qbot README 补充 `fallback_text` 契约；DEPLOY 与配置模板同步说明
  卡片兜底和无配图动态的处理方式。

AI-assisted: Claude Code (Anthropic)

## v5.4 — QQ 官方图文卡片与群别名管理 (2026-11)

- **新动态/直播卡片**：官方通道的新动态和直播通知改用 `msg_type=8` 图文卡片。
  标题沿用现有消息模板；新动态有正文写正文、无正文用固定兜底文案；直播写直播间标题；
  不写检测时间；封面/图片取动态图片或视频封面，缺失时使用 `QQ_CARD_FALLBACK_IMAGE` 空白兜底图。
- **链接展示**：新动态卡片链接使用 `https://www.bilibili.com/opus/{id}`，
  QQ 卡片底部显示蓝色「哔哩哔哩」；直播仍使用 `live.bilibili.com/{room}`。
- **qbot 卡片能力**：qbot `/official_send` 新增 `card` part，校验标题 50 字、描述 200 字、
  URL 与图片地址；通过底层 HTTP 调用 `msg_type=8`；`40011021` / `40011028` 标记不可重试。
- **失败兜底**：BTCE 在 qbot 同步拒绝卡片时立即补发旧文本；NapCat 关闭时只走官方卡片，
  不影响邮件、B站发布和归档。
- **群别名管理**：qbot 新增 `/official_alias` 接口和 `alias_overrides.json` 持久化；
  BTCE 官方管理指令新增 `@bot 修改别名 <当前别名> <新别名>`，改名同步更新推送列表；
  `官方列表` 增加 openid 尾号，便于区分自动加入的群。
- **NapCat**：默认关闭并停止 NapCat 服务；保留开关和代码用于回滚。
- **数据源**：`bili_api` 增加视频动态封面 `major.archive.cover`，新动态卡片可直接使用。
- **已知限制**：卡片描述在客户端存在视觉截断，新动态/直播只放短模板；置顶评论推送保持
  原有完整文本+图片。B站 App 的粉色分享卡片（Ark 模板）无法用 `msg_type=8` 复刻，
  当前只显示蓝色站点名。`QQ_OFFICIAL_WAIT_SECONDS=0` 时，qbot 队列内的异步失败由
  qbot 重试，BTCE 不再补文本。

AI-assisted: Claude Code (Anthropic)

## v5.3 — 超时雪崩修复 (2026-11)

- **问题**：2 核小内存机器上，每 100 轮自动重启浏览器后的首次页面加载偶发超过 20 秒；
  超时取消协程后页面导航仍挂在后台，后续轮次继续复用同一页面，形成连续超时，
  直到下一次定时重启才恢复。实测 33 小时日志出现 4 段事故，每段约 33 分钟，
  折算每天多耗约 1 小时，同时产生约 200 次失败抓取。
- **修复**：`monitor.py` 的 `check_dynamic_changes()` 超时后 5 秒内关闭并弃用当前页面
  （`self.page = None`），下一轮自动新建页面；连续 2 次超时再重建浏览器兜底。
- **计数清零**：抓取成功、页面正常加载但无置顶评论、浏览器初始化时清零连续超时计数。
- **日志**：`restart_browser()` 增加 `reason` 参数，日志可区分「凭证更新」与
  「连续超时恢复」；原有调用行为不变。
- **预期**：单次超时最多损失约 25 秒（20 秒超时 + 页面重建），不再连锁；
  正常轮次保持约 4 秒节奏。

AI-assisted: Claude Code (Anthropic)

## v5.2 — QQ 推送模板统一文-文-图 (2026-11)

- **模板顺序**：置顶评论、新动态、直播通知的 QQ 消息统一改为「文字在前、图片在最后」。
  标题/正文/链接/检测时间等文字全部提前，截图、封面、评论区图片统一放到消息末尾。
- **官方通道**：官方群消息不支持文字+图片单条混排，原「文-图-文」会被拆成三条；
  调整后单图消息稳定拆成「一条文字 + 一条图片」两条。
- **多图兜底**：置顶截图失败时的评论图片改为 CQ 码首尾相接，避免图片间换行被官方
  通道解析成额外的空文本消息；「还有 N 张图片」提示移到图片之前。
- **降级消息**：本身不含图片，模板保持不变。
- **影响范围**：NapCat 通道文案内容不变，仅调整顺序；邮件、B站发布、归档不受影响。

AI-assisted: Claude Code (Anthropic)

## v5.1 — 归档提交共同作者标识 (2026-11)

- **共同作者**：GitHub 归档提交信息末尾自动追加 `Co-authored-by` trailer，
  让自动归档提交同时计入指定账号的贡献图；未配置时保持原样。
- **配置**：新增 `GITHUB_ARCHIVE_CO_AUTHOR`（`config_github.py`，gitignored），
  格式 `用户名 <已验证邮箱>`；`config_github.example.py` 提供占位示例。
- **覆盖范围**：所有归档提交统一走 `_GithubStorage.commit()` 入口追加，
  包括新动态、置顶游标、ttkj 汇总和粉丝互动；消息已含 trailer 时不重复追加。
- **空仓初始化**：README 首次提交同样追加 trailer。
- **部署**：服务器 `config_github.py` 需单独追加该配置项，代码部署不会覆盖。
- **修正（2026-11-12）**：归档 Worker 改为进程启动时主动拉起并扫描队列。
  此前 Worker 仅在新归档事件时懒启动，进程若在任务执行中被重启（SIGINT/部署），
  队列中的任务不会再有线程处理；现在重启后自动补归档，`event-key` 幂等检查防重复。

AI-assisted: Claude Code (Anthropic)

## v5.0 — QQ 官方 Bot 双通道接入 (2026-11)

- **双通道**：新增 `QQ_NAPCAT_ENABLED` / `QQ_OFFICIAL_ENABLED` 独立开关；NapCat 群列表
  `QQ_GROUP_IDS` 与官方别名列表 `QQ_OFFICIAL_GROUPS` 完全分开维护，官方群不需要 QQ 群号。
- **官方发送**：`qq_utils.py` 新增 CQ -> parts 转换和官方 HTTP 发送；`send_qq_message`
  按 NapCat 群 + 官方别名构建 targets，逐目标记录结果；降级只补失败目标；
  官方通道全部异常兜底并记录日志，不影响 NapCat/邮件/归档。
- **官方指令**：`qq_callback_server.py` 新增 `/official/callback`；用 qbot 转发的 `group`
  别名和 `QQ_OFFICIAL_ADMIN_OPENIDS` 校验；支持 测试/状态、更换置顶、切换手动/自动、
  帮助、更新凭证；回复走 qbot `/official_reply` 被动消息。
- **官方群管理**：管理群 @NapCat 机器人可用 `官方列表 / 开启官方推送 <别名> /
  关闭官方推送 <别名>`；官方群管理员在群内也可直接操作（不带别名=当前群）。
- **加群事件**：qbot 转发 `group_add_robot` 时自动分配 `auto_N` 别名并通知管理群；
  `group_del_robot` 时自动关闭该群推送并通知管理群。
- **状态持久化**：启用列表存 `data/official_push_state.json`，首次用
  `QQ_OFFICIAL_GROUPS` 播种，群内/管理群指令修改后下一次发送立即生效。
- **更新凭证**：官方渠道首条被动回复“正在生成二维码”，二维码照旧发管理邮箱；
  后续扫码/保存/重启状态走官方主动消息，避免 5 分钟被动回复窗口限制。
- **配置模板**：`config_qq.example.py` 增加双通道开关、`QQ_OFFICIAL_GROUPS`、
  qbot 地址/口令、官方管理员 openid、等待策略、转发口令。
- **兼容**：NapCat 推送列表、回调路径、降级逻辑保持原样；`pinned_card_renderer.py`、
  `monitor.py`、`main.py` 零改动。
- **已知限制**：官方群消息不能文字+图片单条混排，文本/图片拆成多条；官方管理员按
  `member_openid` 配置，不是 QQ 号；官方通道需 qbot 常驻；官方主动消息受单群
  20 qpm / 1000 条/日限制。

AI-assisted: Claude Code (Anthropic)

## v4.22 — 粉丝互动月文件索引 (2026-11)

- **索引格式**：根 README 的「粉丝互动」从 `comments/YYYY/MM/` 目录链接改为
  `comments/YYYY-MM.md` + CSV 月度文件链接，与 `ttkj/` 的月度索引一致
- **解析兼容**：`_extract_comment_months()` 改为读取 `comments/README.md` 的月份索引
  `[YYYY-MM](./YYYY-MM.md)`，不再解析日链接
- **说明**：EchoWatch 从 v2.7 起按月份写 `comments/YYYY-MM.md/.csv`；
  历史 451 条已合并进 2026-07 ~ 2026-10 月文件

AI-assisted: Claude Code (Anthropic)

## v4.21 — 置顶评论物理并入 ttkj 归档 (2026-11)

- **归档路由**：`GROUP_DIRS["pinned_comment"]` 从 `pinned/` 改为 `ttkj/`，新置顶事件直接写
  `ttkj/YYYY-MM.md` + `.csv`；置顶评论不再有独立的 monthly 文件
- **CSV 字段**：`ttkj/` 增加 `pinned_at`、`source` 两列
  - 实时置顶 `source=btce`，历史扫描 `source=scan`，两者重叠 `source=scan+pinned`
  - `pinned_at` 记录实际检测到置顶的时间，与评论 ctime 区分
- **粉丝互动索引**：根 README 的「粉丝互动」不再只有目录入口，按月汇总 EchoWatch
  `comments/README.md` 的日期索引；EchoWatch 自动归档的新互动也会出现在该栏
- **数据迁移（B 阶段）**：
  - 1,010 条 pinned 事件按 rpid 合并进 `ttkj/`：991 个 ttkj 行标记 `scan+pinned`，
    1,008 条事件时间线存入 `extra_json.pinned_events`（含时间、渠道、截图）
  - 2 条 pinned 独有条目补入 `ttkj/2026-06.md`、`ttkj/2026-07.md`（`source=pinned`）
  - 5 条正文差异快照保留为 `extra_json.pinned_snapshot_content`
  - `pinned/*.md`、`pinned/*.csv` 删除；`pinned/_thread/` 保留给 EchoWatch 旁注
  - 根 README 索引分类改名「瞳瞳空间」，月份覆盖 2022-06 至最新
- **历史扫描脚本**：`tem/tongtong_scan/export_github_scan.py` 增加 `pinned_at/source` 列；
  重扫时保留实时置顶条目和置顶元信息，避免覆盖 BTCE 实时写入的数据
- **验证**：迁移前后 ttkj 基础列零差异、仅新增 2 行；预览存储验证新置顶写 ttkj、
  新月份建文件、README 索引更新；重扫保留逻辑测试通过

AI-assisted: Claude Code (Anthropic)

## v4.20 — 置顶游标供 EchoWatch 联合归档 (2026-11)

- **新增 `write_pinned_cursor()`**（`pinned_dynamic_monitor.py`）：自动发现置顶、QQ 群手动切 ID、
  `check_dynamic_changes()` 抓到 rpid 三处原子写归档仓 `_state/pinned_cursor.json`
- **MD5 守卫**：只比较 `pinned_dynamic_id / pinned_rpid / since / prev_*` 等语义字段；
  内容不变不写，6 秒主循环不会刷盘/刷 commit
- **独立 commit**：走 `archive_utils.write_archive_text()`，失败只记 warning，不影响推送主链路
- **署名分离**：`_GithubStorage.commit()` 固定 `author/committer = btce-bot`，
  EchoWatch 侧使用 `echowatch-bot`，同一私有仓可按作者区分
- **只读接口**：`archive_utils.read_archive_text()` 供游标首次加载；读失败按空游标处理
- **置顶 rpid 回填**：pinned 归档 1016 条中 1009 条补上 rpid，删除 6 条测试动态；
  剩余 1 条疑似已删除评论保留空白
- **归档索引**：新增「粉丝互动」分类，指向 `comments/README.md`（EchoWatch 互动归档入口）
- **置顶归档视图（A 阶段）**：`pinned/` 1,008 行正文改为指向 `ttkj/` 的指针；
  2 行保留完整正文；6 条正文差异快照存 `extra_json.pinned_snapshot_content`；
  `ttkj/` 明确为正文权威。B 阶段待未来置顶更新直接写 ttkj
- **验证**：DRY_RUN 预览下自动切换/手动切换/拿到 rpid/内容不变四条路径通过
- 注：EchoWatch v2.5 读取该游标，把 `rpid == pinned_rpid` 的正文只写 `pinned/_thread/`

AI-assisted: Claude Code (Anthropic)

## v4.19 — GitHub 通知归档 (2026-11)

- **新增 `archive_utils.py`**：把通知内容整理成可搜索的 Markdown + CSV，连同图片提交到 GitHub 私有仓库
  - 归档类型：置顶评论、开播、下播、标题修改、新动态；置顶动态更换、系统/无更新告警不归档
  - 目录：按类型+月份 `{type}/{YYYY-MM}.md` + `.csv`，图片在 `assets/`，新月份首次归档时自动创建
  - 内容：文字保持纯文本可搜索；B站表情、评论图内联显示；卡片截图放 `<details>` 折叠块
  - README 顶部自动维护“类型+月份”索引；首次已索引 24 个月，新月份首次归档时自动追加
- **实时归档**：后台队列串行处理，GitHub API 原子提交；失败落本地 `data/archive_queue` 按 1 分钟到 6 小时的退避重试，不影响 QQ/邮件/B站推送
- **图片处理**：评论图/封面/卡片转 WebP（最长边 1280、质量 80），表情按 URL 哈希全局去重；原图超过 4000 万像素直接跳过，避免超长图解码占满内存
- **`bili_api.py`**：新动态列表补充 `rich_text_nodes` 正文 HTML，B站表情还原为内联图片；动态正文随列表一起返回
- **`live_monitor.py`**：标题变化时记录 `previous_title`，归档可展示原标题→新标题
- **接入点**：`monitor.py`（置顶评论、新动态）、`monitor_scheduler.py`（开播/下播/标题修改）调用统一归档入口；归档启用时即使推送通道不需要图片，也会生成卡片用于归档
- **配置**：新增 `config_github.example.py` 模板；真实 token/仓库写入 `config_github.py`（gitignored），部署不覆盖
- **历史回填**：一次性归档 2025-10 ~ 2026-11 共 1450 条（置顶评论 1041、新动态 261、直播 148），0 失败；91 条已删除动态仅有邮件截图
- **验证**：本地渲染/图片下载/CSV 校验通过；服务器部署后 GitHub 读写、README 索引、服务启动正常
- **修正（2026-11-07）**：归档 Markdown 正文和表格转义 `~`，避免 `~~` 被 GitHub 识别为删除线；`_make_summary` / `_make_plain` 对应反转义，CSV 保持原文
- **修正（2026-11-07）**：新动态 QQ 单条推送改为只发截图，不附正文；截图生成失败沿用统一超时降级文案；多条仍只发链接，邮件、B站、置顶评论逻辑不变

AI-assisted: Claude Code (Anthropic)

## v4.18 — 无更新告警范围修正 + 重启类型识别 (2026-10)

- **告警计时范围**：`record_change()` 只在置顶评论变化 / 置顶动态更换时调用，新动态不再重置「无更新」计时；邮件标题「长时间未检测到置顶评论更新」与实际统计范围一致
- **重启识别**：`status_monitor.py` 读取 `/proc/sys/kernel/random/boot_id` 并持久化到 `monitor_status.json`
  - boot_id 变化 → 整机重启（服务器每日 02:20 crontab reboot），不视为人工确认，计时与告警状态保持不变
  - boot_id 相同 → 进程级重启（手动 `pm2 restart` / 崩溃拉起），视为人工确认，28 小时计时重新开始
  - 无历史 boot_id → 升级后首次运行，只记录 boot_id，不重置计时
- **启动调用时机**：人工确认从模块导入时改到日志初始化后（`main.py` 调用 `handle_startup()`），修复启动日志因 handler 未就绪而丢失的问题
- **数据迁移**：部署时将 `monitor_status.json` 的 `last_change_time` 校正为最后一次置顶评论变化时间（2026-10-28 12:24:16），清空 `last_alert_time`
- **验证**：本地 5 项启动场景测试通过（首次运行 / 手动重启 / 整机重启 / 无 boot_id / 幂等）；服务器部署后状态文件与启动日志确认，无更新时长按置顶评论变化正确计算

AI-assisted: Claude Code (Anthropic)

## v4.17 — 置顶评论卡片样式优化 (2026-10)

- **字号**：常规正文 37→46px；无图片且纯文本不超过 60 字的短评论自动使用 54px；名字 43→48px，时间/IP 20→24px，头像 127→140px
- **评论图片**：默认宽度从铺满内容区改为 300px（约 1/3 内容宽度），图片区域居中，多图自动换行
- **布局**：正文区域改为垂直居中；最小高度 890→700px，短内容不再顶部堆叠、下半张大片留白
- **签名**：从右下角移到底部居中
- **配置**：新增 `CARD_SHORT_TEXT_FONT_SIZE`、`CARD_SHORT_TEXT_MAX_CHARS`；调整 `CARD_MIN_HEIGHT`、`CARD_TEXT_FONT_SIZE`、`CARD_COMMENT_IMAGE_WIDTH` 等默认值
- **验证**：用服务器 2026-10-22 两条真实置顶评论在本地渲染，短内容 1080×700、长内容 1080×1517，字号/图片/签名位置正常
- **部署**：仅更新 `config.py`（保留服务器 `PINNED_DYNAMIC_ID`）和 `pinned_card_renderer.py`；未覆盖 `auto_publish.py`、`config_custom.py`
- **修正（2026-10-23）**：名字字号 48px 在实际卡片中偏大，调回 43px；服务器已同步并重启验证
- **修正（2026-10-24）**：B站表情图自带内联 `style="width:50px;height:50px"`，优先级高于卡片 CSS，导致表情尺寸不随正文字号缩放；清洗 DOM 时移除表情图的 `style`/`width`/`height`，改由 CSS `height:1.25em` 控制（46px 字号对应 57.5px，54px 对应 67.5px）；服务器已同步并重启验证
- **修正（2026-10-25）**：评论图片区域由居中改为左对齐。单张图片居中时与正文左边缘脱节，观感突兀；改后图片从正文左边缘开始排列，多图仍自动换行。服务器已同步并重启验证

AI-assisted: Claude Code (Anthropic)

## v4.16 — 置顶评论卡片渲染替代页面截图 (2026-10)

- **背景**：直接截 B站页面元素得到的图片又细又宽，发布到 B站新版动态后可能被裁切或放大局部，内容看不全
- **新增 `pinned_card_renderer.py`**：
  - 评论正文、表情、评论图片继续走 DOM，用 `i#top` 保证取到的是置顶评论
  - 作者、评论时间 `ctime`、IP 属地走评论 API；先用 `basic.comment_id_str` 取评论区 oid，再用 DOM rpid 与 API rpid 校验，不一致时不使用该条 API 的 IP/时间/作者
  - 头像使用 API 合成装扮图，本地缓存，默认 24 小时刷新；接口失败时用过期缓存或普通头像
  - 固定画布 1080 宽、最小高度 890，评论图片铺满内容区宽度，长图自动增高
  - Playwright 输出 1x PNG，金色签名固定在右下角；默认示例签名 `assets/signature_example.png`
- **`monitor.py`**：screenshot 模式先生成卡片，QQ/邮件/B站共用；任一通道需要图片只生成一次；生成失败自动回退旧截图
- **`config.py`**：新增 `CARD_WIDTH`、`CARD_MIN_HEIGHT`、`CARD_TEXT_FONT_SIZE`、`CARD_COMMENT_IMAGE_WIDTH`、`CARD_SIGNATURE_PATH`、`CARD_SCALE_FACTOR` 等配置
- **`config_custom.example.py`**：新增签名路径示例，实际使用时替换示例签名
- **部署**：服务器 `config_custom.py` 只追加 `CARD_SIGNATURE_PATH`，未覆盖原有文案；`auto_publish.py` 未改动，B站正文检测时间行保留；启动日志无异常
- **验证**：本地用历史邮件样本验证长文/长图/多表情/多图；服务器端生成预览卡片验证字体/表情/签名；未发布测试动态

AI-assisted: Claude Code (Anthropic)

## v4.15 — 开播与标题同轮变化不再丢失B站动态 (2026-10)

- **问题**：`detect_status_change()` 每轮只上报一种变化且开播优先。主播在下播状态改标题后立即开播时，标题变化被 `live_start` 覆盖：QQ/邮件只收到开播提醒，B站动态渠道因只认 `title_change` 而完全不发布
- **检测层**：`live_monitor.py` 的 `detect_status_change()` 改为返回 `(是否有变化, 变化类型, 标题是否变化)`；`change_type` 保持开播优先，新增 `title_changed` 标志并随 `live_state.json` 持久化
- **调度层**：`monitor_scheduler.py` 的B站动态发布条件增加「`change_type == "live_start"` 且 `title_changed`」分支；QQ/邮件仍只发送一条开播提醒，不重复打扰
- **文案层**：`auto_publish.publish_live_update()` 新增 `event_type` 参数，开播场景使用「直播开播！当前标题/开播时间」文案，纯标题更新维持原文案
- **边界**：仅放行 `live_start`，下播同轮标题变化不触发B站动态；标题短暂为空不算变化
- **验证**：8 项冒烟用例全部通过（首次启动/仅开播/开播+标题同轮/直播中改题/无变化/仅下播/下播+改题/标题为空）

AI-assisted: Claude Code (Anthropic)

## v4.14 — 置顶动态自动发现+手动/自动双模式 (2026-07)

- **置顶动态自动发现**：通过 API `modules.module_tag.text` 字段识别置顶，替换手动配置 `PINNED_DYNAMIC_ID`
- **`pinned_dynamic_monitor.py`**：纯检测模块，API 发现置顶+对比 state 文件+返回变更结果；不负责邮件/截图
- **手动/自动双模式**：`pinned_dynamic_state.json` 持久化 `mode` 字段；手动模式 API 照查但不自动切换，自动模式更换时自动跟进
- **QQ 回调控制**：`@机器人 切换手动`/`切换自动` 实时切换；`@机器人 更换置顶 <id>` 自动切手动；`测试` 指令显示 B站置顶 vs 监测动态两条
- **置顶更换通知**：自动模式下检测到更换→立即更新监控目标→全页截图→gradient 卡片邮件（base64 内嵌）→通知 `STATUS_MONITOR_EMAILS`
- **`bili_api.py` 重构**：新增 `_fetch_raw()`（含完整 modules）+ `get_dynamics()` 精简版新增 `module_tag` 字段
- **`monitor.py`**：新增 `_take_dynamic_screenshot()` 公用截图方法；主循环第3步定期检测（`PINNED_CHECK_INTERVAL` 间隔）+ 更换后截图邮件流程
- **config_custom 配置分离**：新增 `config_custom.example.py` 模板；个性化文案（QQ消息、邮件标题）走 config 变量 + `config_custom.py` 覆盖，Git 存通用默认，部署不误伤

### XTong 的贡献
- **需求与设计**：置顶动态更换自动检测 → 手动/自动双模式 → QQ 回调控制 → 截图邮件通知，全流程设计

### Claude (AI Assistant) 的贡献
- **编码实现**：全模块编写与重构 (`pinned_dynamic_monitor.py`、`bili_api.py`、`monitor.py`、`qq_callback_server.py`)；`config_custom.py` 配置分离方案设计与实现；部署与服务器验证

### v4.14 补丁 — 手动模式自动恢复 + api_pinned_id 同步修复 (2026-08-03)

- **手动模式自动恢复**：`pinned_dynamic_monitor.py` 手动模式下每1h照查API，若B站实际置顶ID与手动设定的ID一致（说明用户操作已生效），自动调用 `set_mode_auto()` 切回自动模式，返回 `auto_restored=True`
- **条件严格**：仅当 `api_pinned_id` 和 `monitored_id` 都非空且相等时触发；不一致或API失败不触发
- **邮件通知**：`monitor.py` 收到 `auto_restored` 后发邮件到 `STATUS_MONITOR_EMAILS`，模板复用置顶更换邮件的 `ColorConfig` 渐变样式（标题「置顶监测已恢复自动模式」，含恢复时间+当前动态链接+原因说明）
- **`api_pinned_id` 同步修复**：`update_pinned_dynamic_id()`（QQ回调更换置顶）漏更新 `self.api_pinned_id`，导致 `@bot 状态` 消息中「B站置顶」行显示旧ID。现增加 `self.api_pinned_id = new_id`，两条状态行实时一致

### 设计逻辑（备忘）

```
手动模式下的 check_pinned_dynamic() 每1h运行:

   API查到置顶ID → 跟 state 里的 monitored_id 比
   ├── api_id == monitored_id  → set_mode_auto() + auto_restored=True → monitor.py发邮件
   ├── api_id != monitored_id  → 只打日志「不自动切换」，保持manual
   └── api_id is None          → 只打日志，保持manual

自动模式（原有逻辑不变）:
   ├── api_id != monitored_id  → 自动切换 + 截图 + 邮件通知
   └── api_id == monitored_id  → 无操作
```

### XTong 的贡献
- **需求与设计**：手动模式API一致时自动恢复自动模式 + 邮件通知 + 修复状态消息旧ID问题

### Claude (AI Assistant) 的贡献
- **编码实现**：`pinned_dynamic_monitor.py` 手动模式自动恢复逻辑；`monitor.py` 邮件通知+`api_pinned_id` 同步修复；本地双向测试验证；服务器部署

### v4.14 补丁 — QQ消息发送重试降级修复 (2026-08-19)

- **事故背景**：8-19 晚动态推送三群并发带图消息，NapCat 的 sendMsg IPC 超时（约10s），动态消息丢失，群友未收到
- **根因**：服务器 `qq_utils.py` 为旧版（`max_retries` 恒为1，无重试）；动态推送路径（`monitor.py`）未传 `message_data`，无降级兜底
- **重试策略调整**：`qq_utils.py` 原始消息只发 1 次，失败后不重发相同内容；失败群等待 10s（NapCat sendMsg 超时窗口）后补发纯文本降级消息——共 2 次尝试且第 2 次必为降级消息，避免重复推送两条相同消息
- **动态推送接降级**：`monitor.py` 新动态批量推送补传 `message_data`，图片超时时降级兜底，消息不丢失
- **新增常量**：`qq_utils.py` 模块常量 `DEGRADED_RETRY_DELAY_SECONDS = 10`，降级消息延迟发送窗口
- **动态推送降级文案**：`qq_message_generator.py` 新增 `generate_new_dynamic_degraded_message()`，动态推送降级走独立文案（开头「发布了新动态~」+「消息推送超时，请自行查看」提示，不含动态正文）；置顶评论降级保持原文案（`config_custom.py` 个性化文案变量+正文提取）

### XTong 的贡献
- **需求与设计**：定位 NapCat sendMsg 超时问题，设计「重试那次必须是降级消息、不能两条一样」策略，明确测试只发测试群

### Claude (AI Assistant) 的贡献
- **编码实现**：`qq_utils.py` 重试策略调整+降级延迟常量；`monitor.py` 动态推送补传 `message_data`；服务器日志排查（定位旧版无重试根因）；部署与验证

### v4.14 补丁 — 置顶更换截图范围修复 (2026-09-01)

- **修复**：置顶动态更换邮件的内嵌截图从整页截图（`full_page=True`，会截到动态卡片下方的评论区）改为只截动态卡片本身——定位 `.bili-dyn-item, [class*="dyn-card"]` 元素截图，与普通新动态通知的截图方式一致
- **兜底**：未找到动态卡片元素时返回 None，邮件展示「截图加载失败」提示，不影响通知流程

### v4.14 补丁 — 直播动态封面提示条件化 (2026-09-13)

- **修复**：`auto_publish.py` 直播间标题更新动态中，「当前封面：」文案原先固定拼装，封面图下载/上传失败降级为纯文本动态时仍会发出，形成无图空标签
- **改动**：`publish_live_update()` 的 contents 组装改为封面图上传成功（`img` 非空）才追加「当前封面：」条目，图文要么都有、要么都没有

## v4.13 — 动态类型过滤，排除直播自动动态 (2026-07)

- **动态类型过滤**：新增 `DYNAMIC_SKIP_TYPES` 配置项，可排除 B站 自动生成的动态类型
- **默认过滤 `DYNAMIC_TYPE_LIVE_RCMD`**：开播时B站自动生成的直播推荐动态（下播后自动消失），不再触发 QQ/邮件/B站 三通道推送
- **`monitor.py` 过滤逻辑**：API 动态列表检测时增加 `type` 字段判断，命中跳过类型的动态静默加入 `seen` 但不通知
- **可扩展**：`DYNAMIC_SKIP_TYPES` 为集合类型，后续需过滤其他自动动态直接添加类型名即可

### XTong 的贡献
- **需求与设计**：发现问题（开播后B站自动生成的直播动态误推），提出过滤排除需求

### Claude (AI Assistant) 的贡献
- **编码实现**：`config.py` 新增 `DYNAMIC_SKIP_TYPES` 配置；`monitor.py` 导入+过滤逻辑+跳过日志；文档更新与部署

## v4.12 — 邮件HTML统一备份 (2026-07)

- **`send_email()` 内统一备份**：所有邮件发送前自动保存HTML到 `sent_emails/` 目录，覆盖此前遗漏的直播通知和告警邮件
- **移除冗余保存点**：`monitor.py` 中新动态批量通知和置顶评论更新两处手动写文件移除，统一走 `send_email()` 备份
- **备份格式**：`sent_emails/{YYYYMMDD_HHMMSS}_{主题}.html`，SMTP发送前写入确保即使发送失败也有留档

### XTong 的贡献
- **需求与设计**：提出邮件备份需求，便于后续数据分析

### Claude (AI Assistant) 的贡献
- **编码实现**：`email_utils.py` 新增 `_save_email_backup()` 函数；`monitor.py` 冗余保存点清理；文档更新与部署

## v4.11 — B站发布附加评论纯文本+去重标记 (2026-07)

- **动态末尾附加评论纯文本**：B站置顶评论更新动态自动附上评论纯文本（与QQ推送一致：emoji img替换为alt文字）
- **MD5去重标记**：`MD5(评论文本+时间戳)` 取前16位追加到动态末尾，避免B站判重拦截
- **仅影响置顶评论发布**：`publish_dynamic()` 新增 `comment_text` 参数，直播间标题发布 (`publish_live_update`) 不变
- **monitor.py 联动**：`_send_notification()` 从 `cur_html` 提取纯文本，传入B站发布流程

### XTong 的贡献
- **需求与设计**：提出B站动态附加评论纯文本+MD5去重标记需求

### Claude (AI Assistant) 的贡献
- **编码实现**：`publish_dynamic()` 新增 `comment_text` 参数与MD5去重逻辑；`monitor.py` 纯文本提取与传递；文档更新与部署

## v4.10 — 直播标题更新同步B站话题 (2026-07)

- **直播标题更新自动发布B站动态**：标题变化时同步发布图文动态到B站话题
- **动态内容**：封面图 + 新标题 + 更新时间 + 直播间链接 + 房间状态标签（加密/锁定/隐藏/付费/拜年纪）
- **容错降级**：封面下载/上传失败自动降级为纯文本动态，不阻塞QQ/邮件通知
- **可配置开关**：`LIVE_BILI_PUBLISH_ENABLED` 独立控制，复用已有话题配置
- **新增 `auto_publish.py` 函数**：`_download_cover_image()` 下载封面到本地、`publish_live_update()` 完整发布流程
- **`monitor_scheduler.py` 扩展**：`send_live_notification()` 新增B站动态发布通道，fire-and-forget 不阻塞

### XTong 的贡献
- **需求与设计**：提出直播标题更新同步B站话题需求，指定动态内容格式（封面+标题+时间+链接+状态标签）

### Claude (AI Assistant) 的贡献
- **编码实现**：新增 `_download_cover_image()`、`publish_live_update()` 函数；扩展 `monitor_scheduler.py` B站发布通道；容错降级逻辑；文档更新与部署

## v4.9 — 评论直达链接 (2026-07)

- **评论直达链接**：穿透 B站 Web Component 三层 Shadow DOM 提取 `rpid`（评论ID），B站推送新增 `#reply{rpid}` 直达链接
- **双链接推送**：`💻跳转链接`（评论直达）+ `📱跳转链接`（动态页），替代原来被 B站 自动转"网页链接"卡片的方式
- **状态显示当前置顶**：`@机器人 测试` 回复新增 `🔗 当前置顶: https://t.bilibili.com/{ID}`

## v4.8 — 性能优化 (2026-07)

- **页面复用**：`check_dynamic_changes` 持久化复用 Playwright 页面，不再每轮 `new_page()` + `close()`，省 ~1s/轮
- **滚动优化**：触发懒加载的滚动从 5次×1s 降为 3次×0.5s，省 ~3.5s/轮
- **检查间隔缩短**：`CHECK_INTERVAL` 8→6s，配合页面复用后 3s 工作耗时留足缓冲
- **浏览器重启间隔**：`BROWSER_RESTART_INTERVAL` 10→100 轮，减少重启开销
- **综合效果**：单轮总周期 8s→6s，8000 轮从 19.4h→13.3h（-31%）

## v4.7 — Cookie 远程更新 (2026-06)

- **管理群独立**：新增 `QQ_MANAGEMENT_GROUP_IDS` 配置，管理群只接收 `@机器人` 指令，不接收监控推送
- **Cookie 远程更新**：`@机器人 更新凭证` → B站 QR 登录 API 生成二维码 → 邮件内嵌二维码 → 管理员扫码 → 自动保存 `cookies.json` + 热重启浏览器
- **测试指令增强**：`@机器人 测试/状态` 回复增加当前轮次、运行时间、抓取成功率、API 成功率、凭证更新时间
- **新增 `cookie_renewer.py`**：独立模块，B站 `generate`/`poll` 双 API + `qrcode` 库 + MIME 邮件内嵌图片
- **`monitor.py` 新增 `restart_browser()`**：无条件重启浏览器，凭证更新后热加载新 cookie
- **`qq_callback_server.py` 扩展**：`更新凭证/测试/状态` 三条指令 + 推送群+管理群联合白名单

## v4.6 — 直播房间状态标签 (2026-05)

- **直播通知附加房间状态标签**：新增调用 `room_init` API，获取 `encrypted`/`is_locked`/`is_hidden`/`special_type` 四个字段
- **状态标签展示**：加密 → 🔒密码保护、锁定 → 🔐房间已锁定、隐藏 → 👻房间已隐藏、付费 → 💰付费直播、拜年纪 → 🎊拜年纪
- **纯展示不触发通知**：标签仅作为已触发通知的附加信息（路线A），不产生独立的变更事件
- **失败无感兜底**：`room_init` 请求失败时字段默认为 `false`/`0`，不影响开播/下播检测主流程

## v4.5 — API 接口迁移 (2026-04)

- **API 接口迁移**：B站旧版 `api.vc.bilibili.com` 已下线（HTTP 404），更换为 `api.bilibili.com/x/polymer/web-dynamic/v1/feed/space`
- **仅需 Cookie**：新版 polymer 接口无需 WBI 签名
- **响应结构适配**：新版返回 `items[]` 结构（含 `id_str` / `modules.module_dynamic`）
- **API 独立健康统计**：API 动态列表与置顶评论（Playwright）分开计数
- **API 独立 P1/P2 告警**：P1 连续失败 ≥10 次，P2 成功率 <90%
- **日报双通道**：性能报告分「置顶评论监控 (Playwright)」和「API 动态列表 (urllib)」两块

## v4.4 — QQ 群 @机器人 指令 (2026-03)

- **QQ群指令更换置顶**：在群里 `@Bot 更换置顶 <动态ID>` 实时更换，无需登录服务器改 config
- **qq_callback_server.py**：aiohttp HTTP 服务器，接收 NapCat 事件回调
- **权限校验**：`QQ_ADMIN_USERS` 白名单控制
- **双重更新**：写入 config.py 持久化 + 内存即时生效

## v4.3 — 三通道推送模式可配置 (2026-02)

- **三通道推送模式**：`QQ_MODE` / `EMAIL_MODE` / `BILI_MODE` 各可选 `"text"` 或 `"screenshot"`
  - `text`：纯文本+图片（快速不阻塞）
  - `screenshot`：截图内嵌（B站截图发布）
- **推送顺序优化**：默认 text 模式，QQ+邮件先推不等待截图
- **截图逻辑提取**：`_take_pinned_comment_screenshot` 独立方法

## v4.2 — 自动发布B站动态 (2026-01)

- **自动发布B站动态**：置顶评论变更时上传截图+发布带 `#TAG` 话题的图文动态
- **auto_publish.py**：独立模块，B站图床上传 + 动态发布 API，异步调用不阻塞通知
- **config 开关**：`AUTO_PUBLISH_ENABLED` 控制功能启用/关闭

## v4.1 — 置顶评论截图推送 (2025-12)

- **置顶评论截图推送**：高DPI context（`device_scale_factor=2`）截图 `#comment` 元素
- **截图替换旧格式**：QQ/邮件通知中用截图替换文字+表情+图片，失败自动兜底旧文字格式

## v4.0 — 架构升级

- **架构重构**：从单一 URL 硬编码升级为 API 动态列表 + 手动置顶 ID 的混合架构
- **bili_api.py**：B站新版 polymer API 客户端，带 Cookie 获取动态列表
- **monitor.py 全重写**：分离新动态检测和置顶评论监控两条独立线路
- **历史记录按 dynamic_id 追踪**：消除置顶动态更换时的误报
- **卡片截图推送**：Playwright 截取动态卡片 → QQ 群图片推送
- **新动态批量通知**：API 差集检测 → 邮件/QQ 合并推送，冷启动静默记录

## v3.0 — 本地重构版

## v2.0 — 云端部署版（BTCE2.0）

## v1.0 — 初始版本

Playwright 抓取置顶评论 + 邮件/QQ 通知。

---

## 待优化

### rpid 改用 B站公开 API 获取

**现状**（v4.9 fix）：从 Web Component 内部属性 `__data.rpid` 获取，依赖 Playwright 打开的页面。

**方案**：通过 B站公开 API 直接获取，无需登录、无需打开页面。

```python
# 1. 获取评论线程ID（oid）
async def get_comment_oid(dynamic_id: str) -> str:
    url = f"https://api.bilibili.com/x/polymer/web-dynamic/v1/detail?id={dynamic_id}"
    async with aiohttp.ClientSession() as s:
        r = await s.get(url)
        data = await r.json()
        return data["data"]["item"]["basic"]["comment_id_str"]

# 2. 用 oid 获取置顶评论rpid
async def get_rpid(dynamic_id: str) -> str | None:
    oid = await get_comment_oid(dynamic_id)
    url = f"https://api.bilibili.com/x/v2/reply/wbi/main?oid={oid}&type=11&mode=3"
    async with aiohttp.ClientSession() as s:
        r = await s.get(url)
        data = await r.json()
        top = data["data"].get("top_replies")
        return top[0]["rpid_str"] if top else None
```

**优点**：
- 不需要 Playwright、不需要 cookies
- API 响应始终包含 `rpid_str`，与评论是否带 emoji 无关
- 可并行调用（API 拿 rpid + Playwright 拿文字截图），互不阻塞

**代价**：
- 需要 WBI 签名（B站 API 防爬机制，已有实现可复用）
- 多 2 个 HTTP 请求（~1s）
- 仍需 Playwright 拿评论文字和截图（不能完全替代）
