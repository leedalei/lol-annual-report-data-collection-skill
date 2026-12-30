---
name: lol-annual-report-data-collection
description: 引导用户安全登录 WeGame，采集并校验中国大陆服《英雄联盟》账号本人可访问的最近对局数据（最多 500 场），并整理成适合年度报告的标准化数据与可选指标。用于用户要拉取国服 LOL 战绩、制作年度报告或设计趣味玩家画像时；不用于绕过登录、付费墙、反作弊或查询无权访问的账号。
---

# 国服 LOL 年度报告数据采集

这个 Skill 的重点是**把数据可靠、合规地拿全**，而不是把报告套进固定模板。报告形式由用户决定；指标只是可自由挑选和组合的菜单。

## 先守住四条边界

1. 只处理用户本人有权查看的账号。不要索取 QQ/WeGame 密码、短信验证码或扫码确认；登录、二次验证和切换大区都交给用户在浏览器里完成。
2. 不绕过付费墙、访问控制或反作弊，不批量查询他人隐私战绩。
3. Cookie、token、PUIN、openid、原始 HAR、含真实玩家名的原始战绩都只放本地私密目录，不写进日志、截图、对话或公开仓库。
4. WeGame Pallas 当前单账号最多返回最近 500 场。500 场未覆盖到 1 月 1 日时，要明确写成“最近 500 场”，不能称作完整自然年。

## 工作流

### 1. 先确认范围和交付

向用户说明将读取其本人在国服的最近对局，最多 500 场；确认目标年份和是否也要保存全部可拉取数据。若账号今年超过 500 场，或 500 场最早就晚于 1 月 1 日，先说明年度覆盖不完整。

### 2. 引导 WeGame 登录

按 [references/login-and-auth.md](references/login-and-auth.md) 操作。若环境提供 `ego-browser`，先按该工具要求加载使用说明，再在独立任务空间打开官方 LOL 助手页。页面要求登录、扫码或验证码时立即 handoff 给用户，不要试图代填；用户确认已登录后再验证账号和大区。

优先复用已登录的浏览器页，让同源请求自动携带会话，避免提取和打印 Cookie。浏览器内无法直接请求时，再让用户在开发者工具中复制自己的请求到本地私密文件，按参考文档提取最小会话字段。

### 3. 拉取列表和逐场详情

按 [references/wegame-api.md](references/wegame-api.md) 调用 WeGame Pallas：

- 先用 `GetSummonerInfo` 确认身份并取得 `openid`；
- `GetBattleList` 以 `count=10`、`offset=0,10,...,490` 翻页，按 `game_id` 去重，遇空页、无新增或达到 500 条停止；
- 对列表里的每场调用 `GetBattleDetail`，支持断点续跑，记录失败项；默认 150–300ms 间隔、低并发，429/5xx 才做有限退避重试。

原始响应单独落盘，不要把抓取逻辑、凭据和清洗结果混在一个文件里。

### 4. 标准化、拆分数据层并校验

按 [references/normalization-and-quality.md](references/normalization-and-quality.md) 处理：时间统一为北京时间、保留原始 `win` 并另算标准胜负、区分全量统计与排除挂机/重开的有效样本、把队友和对手身份转换成本地稳定别名，并 compute 队内占比等派生字段。

至少验证：列表与详情数量、`game_id` 唯一性、当前玩家在每场中唯一匹配、汇总数与逐场明细一致、目标年份覆盖范围，以及报告安全层不含 Cookie、openid、PUIN 或未脱敏玩家名。

### 5. 让用户挑选报告指标

报告**只需要列指标，不规定版式**，也不要求生成 HTML、PDF 或特定章节。从 [references/metrics-catalog.md](references/metrics-catalog.md) 选指标即可；如需趣味内容，把“趣味称号”“行为风格”“人物性格分析（游戏行为画像）”作为可选衍生层。

人物画像只能写成基于游戏行为的娱乐化观察，例如“铁血莽夫”“稳健保命派（俗称怂系）”“薛定谔的莽夫”“复活赛常驻嘉宾”。每个判断都要给出指标证据、样本量和阈值；样本不足时降级为“仅供娱乐”，不要冒充心理诊断。

## 参考文档

- 登录、接管浏览器与最小化凭据处理：[references/login-and-auth.md](references/login-and-auth.md)
- 接口、字段、Hurl 示例、分页与重试：[references/wegame-api.md](references/wegame-api.md)
- 数据分层、脱敏、口径与验收清单：[references/normalization-and-quality.md](references/normalization-and-quality.md)
- 常规指标、趣味称号、行为风格与娱乐化画像：[references/metrics-catalog.md](references/metrics-catalog.md)
- 数据上限、替代数据源与不可用方案：[references/fallbacks-and-limits.md](references/fallbacks-and-limits.md)
