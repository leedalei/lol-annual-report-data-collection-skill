# 标准化、隐私分层与质量校验

采集成功不等于数据可用。先保留原始响应，再生成标准化明细，最后才生成可展示的报告安全层；三层之间不要互相覆盖。

## 1. 数据分层

建议目录职责：

```text
private/
  session/                 # Cookie、cURL 或凭据，任务后可删
  raw/                     # 列表页、详情原始响应、失败队列
  normalized/              # 含敏感标识的本地标准化明细

output/
  report-data.json         # 报告安全层：聚合值、匿名别名、校验摘要
  manifest.json            # 覆盖范围、版本、数量、失败项
```

规则：

- 凭据与原始战绩不进入公开仓库；
- `normalized/` 仍视为私密数据，因为含 `openid`、`puin`、玩家名等；
- `report-data.json` 默认只保留聚合指标、用户本人明确同意展示的名称和匿名别名；
- 搭子、宿敌和其他九名玩家默认显示 `玩家 A1`、`对手 B3` 一类稳定别名，不展示真实召唤师名；
- 若用户要生成可分享的 HTML/Markdown 年报，对外发送前再扫描一次敏感字段。

## 2. 时间、年份与覆盖范围

### 时间

- 原始 `game_start_time` 是毫秒时间戳；
- 统一转成 `Asia/Shanghai`（北京时间，UTC+8），保存 `start_time_bj`；
- 日期、星期、小时都按北京时间开局时刻归属；
- 不要用运行脚本的机器本地时区直接格式化。

### 自然年

年度报告按 `start_time_bj.year == target_year` 筛选，时区转换完成后再筛选。

必须记录以下覆盖信息：

```text
target_year
target_year_match_count
total_visible_matches
earliest_visible_match_bj
latest_visible_match_bj
hit_500_cap
year_coverage_status
```

判断原则：

- 如果目标年内场次为 0，明确说明该年没有可见对局；
- 如果最早可见对局晚于目标年 1 月 1 日，且用户该年仍在持续游玩，标为“年度覆盖可能不完整”；
- 如果取得 500 条，`hit_500_cap=true`；
- 即使最早一条早于 1 月 1 日，也要说明数据源只覆盖“当前可见的最近记录”；
- 只有在证据足够时才写“覆盖目标年”，否则使用“最近 N 场 / 最近 500 场”。

`GetBattleReport` 的生涯总场次可能大于 500，不能拿它补出缺失的对局，也不能用它断言年度总场次无误。

## 3. 推荐标准字段

每场保留一层原始字段，再生成扁平分析字段。推荐至少包含：

```text
# 身份与时间
game_id
start_time_ms
start_time_bj
date_bj
weekday
hour
duration_seconds
duration_minutes

# 对局分类
queue_id
queue_name
queue_mapping_version
map_id
map_name
game_mode_raw
game_type_raw
team_id
player_subteam
player_subteam_placement
team_made_size

# 本人结果
champion_id
champion_name
raw_win
is_win
result_status
is_afk
was_surrender
was_early_surrender
was_mvp
was_svp
battle_honour_raw

# 本人战斗数据
kills
deaths
assists
kda
gold_earned
gold_per_min
champion_damage
damage_per_min
damage_taken
damage_taken_per_min
damage_to_gold_ratio
damage_share_pct
damage_taken_share_pct
gold_share_pct
kill_participation_pct
health_to_mates
cc_time_to_enemies
time_spent_dead_seconds
dead_time_share_pct
double_kills
triple_kills
quadra_kills
penta_kills
largest_killing_spree
largest_multi_kill
level
position
items
augments

# 质量标记
is_valid_sample
invalid_reason
self_match_status
detail_player_count
detail_team_count
team_totals_source
mapping_warnings
```

字段不存在时使用 `null`，不要用 `0` 冒充“字段缺失”。例如没有 `totalHealthToMate` 和真的为 0 是两种含义。

## 4. 胜负、挂机与样本口径

### 原始结果与标准胜负

保留 `raw_win`，并额外生成 `is_win`：

```text
Win        -> is_win=true
LeaverWin  -> is_win=true, is_leaver_result=true
Fail       -> is_win=false
LeaverFail -> is_win=false, is_leaver_result=true
```

前端把 `Win` 和 `LeaverWin` 视为胜利，把 `LeaverFail` 视为失败。多队伍或按名次的模式不能只看 `win`，应结合 `player_subteam_placement` / `playerSubteamPlacement` 计算名次结果，并把具体规则写入清洗说明。

### 两个分母

报告中同时保留以下口径：

1. **全部可见样本**：包括挂机、离场、重开和普通投降，用于总场次、原始胜负和出勤统计；
2. **有效竞技样本**：默认排除 `was_afk=1`、`LeaverWin/LeaverFail`、`was_early_surrender=1`、时长小于 5 分钟的重开对局。

必须固定并公开口径：

- 总场次通常使用“全部可见样本”；
- 场均伤害、KDA、英雄胜率等操作类指标默认使用“有效竞技样本”；
- 普通 `was_surrender=1` 通常是正常结束方式，除非用户另有要求，否则不因投降本身排除；
- `is_valid_sample=false` 时写 `invalid_reason`，不要静默删除；
- 被排除或缺失的场次永远不进分母，不能用 0 补齐后拉低平均值。

### 计算公式

```text
KDA = (kills + assists) / max(1, deaths)

gold_per_min = gold_earned / (duration_seconds / 60)
champion_damage_per_min = champion_damage / (duration_seconds / 60)
damage_taken_per_min = damage_taken / (duration_seconds / 60)

damage_to_gold_ratio = champion_damage / max(1, gold_earned)
death_per_10min = deaths / (duration_seconds / 600)

team_damage_share_pct =
  self.champion_damage / sum(same_team.champion_damage) * 100

team_damage_taken_share_pct =
  self.damage_taken / sum(same_team.damage_taken) * 100

team_gold_share_pct =
  self.gold_earned / sum(same_team.gold_earned) * 100

kill_participation_pct =
  (self.kills + self.assists) / max(1, same_team.total_kills) * 100

dead_time_share_pct =
  time_spent_dead_seconds / duration_seconds * 100
```

分母为 0 或源字段缺失时返回 `null`，并标记原因。百分比若因源数据异常超过 100%，保留原值和 warning，不要无声截断。

队伍汇总优先从同一场的 `player_details` 按 `teamId`（必要时结合 `playerSubteam`）重新求和；与 `team_details` 差异较大时，记录 `team_totals_source` 和差异。多队伍模式不要把两个以上的子队误合并成一个对手阵营。

## 5. 玩家身份与匿名化

### 定位本人

详情接口响应顶层通常返回当前查询账号的 `openid`。用它作为目标值，在 `player_details` 中匹配：

```text
self = rows where openid == target_openid
```

要求唯一匹配：

- 匹配 1 条：成功；
- 匹配 0 条：标为 `self_not_found`，不进入个人派生指标；
- 匹配多条：标为 `self_ambiguous`，保留原始场次，停止该场个人聚合；
- 请求目标与响应顶层目标不一致：标为 `identity_mismatch`，不要猜测。

### 稳定匿名别名

报告安全层中的其他玩家用不可逆、带本地随机盐的 HMAC：

```text
alias = "p_" + HMAC-SHA256(local_salt, f"{area}:{openid}")[:12]
```

要求：

- `local_salt` 只存本地，不进报告；
- 同一任务/同一赛季使用同一盐，保证搭子统计稳定；
- 不同任务可用新盐，避免跨报告关联个人；
- 若还要处理 `puuId`、`uinId`，同样只做 HMAC 或丢弃；
- 不把哈希前的值放进攻报告数据、异常消息或调试日志。

`name` 先 URL decode 再展示。默认报告只显示匿名别名；若用户明确要求展示搭子昵称，也只保存在本地报告中，并提示公开分享前需脱敏。

## 6. 队伍、搭子与宿敌

同队判定：

1. 优先 `teamId` 相同；
2. 多队伍模式同时保留 `playerSubteam`，不要把不同子队都算成双排队友；
3. 用 `openid` 的 HMAC 别名聚合，不能用昵称，因为昵称会改、也会重名；
4. 本人记录不进入队友/对手计数。

建议同时记录：

- 同队次数与同队胜率；
- 作为对手的次数与对位胜率；
- 同队后再对位的次数；
- 最近一次同队日期；
- 是否为同一 `team_made_size` 的开黑场次。

小样本阈值应在报告中写明，例如“至少同队 10 场才评最佳搭子”。

## 7. 映射表与派生分类

### 模式、地图、英雄与装备

- 队列、地图、英雄、装备、海克斯分别维护映射表；
- 每个映射表保存来源、版本号或抓取日期；
- 模式优先看 `game_queue_id`，其次看可靠的 `game_type`，最后才参考 `game_mode`；
- `game_mode` 可能是内部代码，如 `KIWI`，不能直接展示给普通读者；
- 找不到映射时保留 ID 并显示 `未知(1234)`；
- 记录 `mapped_count`、`unknown_count` 和覆盖率。

### 装备

- `item0..item6` 与 `new_item0..new_item6` 不要直接合并翻倍；
- 预先选定一套内容槽位作为统计来源，并在 manifest 中记录；
- 六神装判断要明确是否排除饰品槽（常见为 `item6`）和是否存在空槽；
- 不同模式（如特殊活动模式）的装备栏含义不同，不能共用固定阈值而不说明。

### 海克斯/强化符文

- 只统计非零/非空槽位；
- 同时保存 ID 与名称映射状态；
- 去重数量按不同海克斯 ID 计算；
- 低出场次数（如少于 10 场）的胜率只写“样本较少，仅供参考”；
- 未知海克斯仍计入原始槽位，但不冒充已识别图鉴。

## 8. 聚合与异常处理

聚合前先明确每个指标的样本集：

```text
ALL       = 全部可见对局
VALID     = 有效竞技样本
WIN       = ALL 中 is_win=true
LOSS      = ALL 中 is_win=false
TARGET_YEAR = start_time_bj.year == target_year
```

典型用法：

- 总场次、胜负、胜率、出勤：`ALL`；
- 操作均值、KDA、伤害、承伤、英雄胜率、名场面：`VALID`；
- 自然年报告：先取 `TARGET_YEAR`，再在各指标里使用 `ALL` 或 `VALID`；
- 胜局与负局对比：分别取 `VALID ∩ WIN` 和 `VALID ∩ LOSS`，不能拿包含挂机的场次做差。

空样本返回 `null` 并显示“暂无数据”，不要写 `0%` 或 `0 场` 造成误导。并列纪录可以保留全部并列项，或明确用开局时间等稳定排序。

## 9. 验收清单

### 数量与主键

- 列表原始条数、去重后条数、详情成功条数、失败条数能互相对账；
- `game_id` 在列表和成功详情中都唯一；
- 每个详情里的 `game_id` 与请求值一致；
- 断点续跑不会重复写入已成功的 `game_id`；
- 失败清单为空，或明确列出每个失败 ID 和原因。

### 玩家与队伍

- 每场本人唯一匹配，或明确记录异常；
- 常规模式玩家/队伍数量和模式规则一致；
- 队内伤害、承伤、金币总和与队伍字段差异有记录；
- 搭子/宿敌没有把本人算进去，也没有因昵称重复而误合并。

### 时间与覆盖

- 所有时间已转北京时间；
- 目标年份筛选与最早/最新时间一致；
- `hit_500_cap`、失败场次、映射未知数写入 manifest；
- 报告封面或摘要能看出数据范围，不把 500 场自动叫“全年”。

### 汇总对账

至少重算并比对：

```text
sum(kills), sum(deaths), sum(assists)
sum(duration_seconds)
count(is_win=true), count(is_win=false)
valid count, invalid count
multi-kill totals
champion desk: sum(hero plays) == valid match count
```

可另算一组百分比指标的加权平均，防止把“场均值当总和”或分母混乱。

### 隐私扫描

交付或提交前检查：

- 文件名和内容不含 Cookie、`pkey`、`tgp_biz_ticket`、`tgp_id` 的真实值；
- 报告安全层不含真实 `openid`、`puin`、`puuId`、`uinId`、QQ 号；
- 不包含 HAR、cURL 原文、浏览器 cookie 数据库、登录截图；
- 其他玩家名默认已匿名；
- 本地盐和会话文件未进入 Git 暂存区。

如果任一项失败，先修复数据层，再继续做报告；不要在已知不完整的样本上计算“年度冠军”。
