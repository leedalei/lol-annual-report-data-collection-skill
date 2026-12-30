# WeGame Pallas 接口与批量拉取

以下为当前 LOL 助手页面实际使用的接口契约和实测限制。它是非官方、可能随前端改版变化的接口，不是长期稳定的公开 API。

## 基础信息

```text
Base URL: https://www.wegame.com.cn
LOL 路径前缀: /api/v1/wegame.pallas.game.LolBattle
```

通用请求头：

```text
Content-Type: application/json
Referer: https://www.wegame.com.cn/helper/lol/index.html
Accept: application/json, text/plain, */*
```

`trpc-caller` 因接口而异：

```text
GetBattleList / GetBattleDetail / GetBattleReport / GetChampion 等：
  trpc-caller: wegame.pallas.web.LolBattle

GetSummonerInfo：
  trpc-caller: wegame.pallas.web.TftBattle
```

会话来自用户已登录的 WeGame Web Cookie。常见必要键为 `puin`、`pkey`、`tgp_biz_ticket`、`tgp_id`。不要把 Cookie 放进 URL、日志、异常回执或仓库。

所有接口的 JSON 通常包含：

```json
{
  "result": {
    "error_code": 0,
    "error_message": ""
  }
}
```

`error_code != 0` 时先按认证、参数、频率限制分类，不要把所有非零错误都当成同一类重试。

## 大区 ID 参考

下表来自当前 WeGame 配置；接口改版后仍应以页面的实际请求为准。

| area | 大区 | 网络标识 |
| ---: | --- | --- |
| 1 | 艾欧尼亚 | HN1 |
| 2 | 比尔吉沃特 | WT1 |
| 3 | 祖安 | HN2 |
| 4 | 诺克萨斯 | HN3 |
| 5 | 班德尔城 | HN4 |
| 6 | 德玛西亚 | WT2 |
| 7 | 皮尔特沃夫 | HN5 |
| 8 | 战争学院 | HN6 |
| 9 | 弗雷尔卓德 | WT3 |
| 10 | 巨神峰 | HN7 |
| 11 | 雷瑟守备 | HN8 |
| 12 | 无畏先锋 | WT4 |
| 13 | 裁决之地 | HN9 |
| 14 | 黑色玫瑰 | HN10 |
| 15 | 暗影岛 | HN11 |
| 16 | 恕瑞玛 | WT5 |
| 17 | 钢铁烈阳 | HN12 |
| 18 | 水晶之痕 | HN13 |
| 19 | 均衡教派 | HN14 |
| 20 | 扭曲丛林 | WT6 |
| 21 | 教育网专区 | EDU1 |
| 22 | 影流 | HN15 |
| 23 | 守望之海 | HN16 |
| 24 | 征服之海 | HN17 |
| 25 | 卡拉曼达 | HN18 |
| 26 | 巨龙之巢 | WT7 |
| 27 | 皮城警备 | HN19 |
| 30 | 男爵领域 | BGP1 |
| 31 | 峡谷之巅 | BGP2 |

## 1. GetSummonerInfo

用途：确认当前账号、大区、等级和赛季摘要，并取得 `openid`。

```http
POST /api/v1/wegame.pallas.game.LolBattle/GetSummonerInfo
trpc-caller: wegame.pallas.web.TftBattle
```

请求体：

```json
{
  "account_type": 1,
  "area": 1,
  "id": "<puin>",
  "from_src": "lol_helper"
}
```

响应主要字段位于 `summoner`：

```text
id, name, level, experience, icon_id, praise, discredit,
top_of_canyon, openid, area,
season: {
  sid, total, wins, losses, tier, win_point, queue,
  team_total, team_wins, team_losses, team_tier,
  team_win_point
}
```

注意：

- `summoner.openid` 是敏感标识，只在本地私密层使用；
- `season` 是当前赛季摘要，不等同于最近 500 场的年度汇总；
- 这里的 `trpc-caller` 是 `TftBattle`，与其他 LOL 接口不同。

## 2. GetBattleList

用途：分页取得最近对局摘要。

```http
POST /api/v1/wegame.pallas.game.LolBattle/GetBattleList
trpc-caller: wegame.pallas.web.LolBattle
```

请求体：

```json
{
  "account_type": 1,
  "area": 1,
  "id": "<puin>",
  "count": 10,
  "filter": "",
  "offset": 0,
  "from_src": "lol_helper"
}
```

实测规则：

- `count` 最大为 10，超过会报参数错误；
- `offset` 可用 `0, 10, 20, ..., 490`，最多返回最近 500 场；
- `offset >= 500` 返回空；
- 只能查询当前登录账号自己的列表；
- `filter` 可为空字符串；不要假设某个固定过滤值对所有页面版本都有效。

响应：

```json
{
  "result": {
    "error_code": 0
  },
  "battles": [
    {}
  ]
}
```

常用摘要字段：

| 字段 | 含义 |
| --- | --- |
| `game_id` | 对局唯一键，用于去重和请求详情 |
| `game_start_time` | 开局时间，毫秒时间戳 |
| `game_time_played` | 对局时长，秒 |
| `game_queue_id` | 队列 ID，模式识别优先使用它 |
| `map_id` | 地图 ID |
| `champion_id` | 使用英雄 ID |
| `kills` / `deaths` / `assists` | K/D/A |
| `gold_earned` / `game_score` | 金币与游戏评分 |
| `win` | 原始结果，如 `Win`、`Fail`、`LeaverWin`、`LeaverFail` |
| `was_mvp` / `was_svp` | MVP / SVP 标记 |
| `was_surrender` / `was_early_surrender` | 投降 / 重开标记 |
| `was_afk` | 挂机或离开标记 |
| `double_kills` / `triple_kills` / `quadra_kills` / `penta_kills` | 多杀次数 |
| `team_made_size` | 组队规模 |
| `team_id` / `position` / `battle_type` | 阵营、位置和页面内部对局类型 |
| `player_subteam` / `player_subteam_placement` | 多队伍模式的子队与名次，存在时保留 |
| `game_level` | 段位等信息，保留原始内容 |

不要把 `win` 直接转成布尔值，也不要仅凭 `win == Win` 处理所有模式。标准口径见 [normalization-and-quality.md](normalization-and-quality.md)。

## 3. GetBattleDetail

用途：取得单场对局的两队汇总和所有玩家明细。

```http
POST /api/v1/wegame.pallas.game.LolBattle/GetBattleDetail
trpc-caller: wegame.pallas.web.LolBattle
```

请求体：

```json
{
  "account_type": 2,
  "area": 1,
  "id": "<openid>",
  "game_id": "<game_id>",
  "from_src": "lol_helper"
}
```

响应主要结构：

```json
{
  "result": {
    "error_code": 0
  },
  "openid": "<当前查询账号的 openid>",
  "battle_detail": {
    "game_id": "",
    "game_start_time": 0,
    "game_time_played": 0,
    "game_queue_id": 0,
    "game_mode": "",
    "game_type": "",
    "map_id": 0,
    "team_details": [],
    "player_details": []
  }
}
```

`battle_detail` 顶层还应保留 `game_server_version`、`platform_id`、`was_early_surrender`、模式特有字段和 `battleHonour` 所在的原始玩家对象。

`player_details[]` 常用字段：

```text
openid, name, championId, teamId, playerSubteam,
playerSubteamPlacement, position, level,
championsKilled, numDeaths, assists,
goldEarned, goldSpent, gameScore,
totalDamageToChampions, totalDamageDealt, totalDamageTaken,
totalHealth, totalHealthToMate, totalTimeSpentDead,
timeCcingOthers, visionScore,
doubleKills, tripleKills, quadraKills, pentaKills,
largestKillingSpree, largestMultiKill,
item0..item6, new_item0..new_item6,
playerAugment1..playerAugment6,
summonSpell1Id, summonSpell2Id,
wasAfk, win, teamMadeSize, skinIndex, battleHonour
```

注意事项：

- `name` 往往经过 URL 编码，展示前解码；
- `openid`、`puuId`、`uinId` 都是敏感或可用于关联的标识，报告安全层不能保留原值；
- 详情玩家的 K/D/A 字段名是 `championsKilled`、`numDeaths`、`assists`，与列表摘要不同；
- 当前用户用响应顶层的 `openid` 或请求时的目标 `openid` 在 `player_details` 中定位；
- 如果同一 `openid` 在一场中出现多于一次，或找不到，记录为身份匹配异常，不能随便取第一条；
- 常规 5v5/ARAM 常见 10 人、2 队，但多队伍或特殊模式不要写死 10 人/2 队。

`team_details[]` 常见字段：

```text
teamId, win, totalKills, totalDeaths, totalAssists,
totalGoldEarned, totalTurretsKilled, totalDragonKills,
totalBaronKills, banInfoList, isSurrender
```

某些模式下列表已带玩家子队，但 `team_details` 可能缺失或结构不同。优先用同一场的 `player_details` 按队伍聚合作为交叉校验；只有 `team_details` 完整时才直接用它计算队内占比，并把来源记入清洗日志。

## 4. 可选补充接口

这些接口可以补充账号资料，但不应阻塞 500 场主流程。页面改版时先停用补充接口，不要让补充统计拖垮主采集。

| 接口 | 主要参数 | 用途 |
| --- | --- | --- |
| `GetBattleReport` | `account_type=1, area, id=puin, sids=[255], from_src=lol_helper` | 全模式概览、赛季摘要；与本地年度汇总交叉校验 |
| `GetPlayerRecentStat` | `account_type=2, area, id=openid, from_src=lol_helper` | 近期 30 天与生涯汇总，用于校验和补充指标 |
| `GetChampion` | `account_type=2, area, id=openid, flag=2, from_src=lol_helper` | 英雄熟练度；不要把熟练度当作最近 500 场出场数 |
| `GetSkin` | `account_type=2, area, id=openid, from_src=lol_helper` | 皮肤数量等账号展示信息 |
| `GetPlayerProfile` | `account_type=2, area, id=openid, fields, from_src=lol_helper` | 主页资料展示；字段和用途依页面版本变化 |
| `GetUserLabel` | `account_type=2, area, id=openid, from_src=lol_helper` | 用户标签/荣誉；非年度报告必需 |
| `GetUserSnapshot` | `account_type=2, area, id=openid, action_type, limit, offset, from_src=lol_helper` | 名场面快照；非年度报告必需 |

## 5. 分页与断点续跑

### 列表分页

建议逻辑：

```text
seen = empty set
offset = 0
failures = []

while offset < 500:
    page = POST GetBattleList(count=10, offset=offset)
    if request failed:
        record failure and stop or retry according to error type
        break

    battles = page.battles or []
    if battles is empty:
        break

    new_items = [b for b in battles if b.game_id not in seen]
    save raw page
    if new_items is empty:
        break

    append new_items to list
    seen.add(new_ids)
    offset += 10
```

保存每一次成功页的 `offset`、返回数量、首个和末尾 `game_id` 的哈希或脱敏摘要、错误信息（不含 Cookie）。这样中断后可以知道上次翻到了哪里。

### 详情采集

1. 从列表按原顺序或从最新到最旧遍历 `game_id`；
2. 已有成功详情的 `game_id` 直接跳过，实现断点续跑；
3. 每次请求之间等待约 150–300ms，默认串行；
4. 单场失败写入失败队列，继续后续场次；本轮结束后再有限重试；
5. 每个成功响应单独保存，同时更新进度 manifest；
6. 全部结束后核对：`unique(list game_id)`、`success(detail game_id)`、`failed game_id` 三者的并集和交集。

不要并发几十个请求。接口没有承诺高并发额度，稳定拿全比短时间冲完更重要。

## 6. Hurl 示例

Hurl 适合复用用户已获得的会话，把请求做成可重复执行的本地模板。下面的变量只放在本地私密 `private/wegame.hurlvars`，不要提交：

```properties
area=1
puin=<本地填入>
openid=<本地填入>
cookie_header=<本地填入>
```

### 获取账号信息

```hurl
POST https://www.wegame.com.cn/api/v1/wegame.pallas.game.LolBattle/GetSummonerInfo
Content-Type: application/json
Referer: https://www.wegame.com.cn/helper/lol/index.html
trpc-caller: wegame.pallas.web.TftBattle
Cookie: {{cookie_header}}

{
  "account_type": 1,
  "area": {{area}},
  "id": "{{puin}}",
  "from_src": "lol_helper"
}

HTTP 200
[Asserts]
jsonpath "$.result.error_code" == 0
```

### 拉取一页列表

运行命令时额外传入 `--variable offset=0`，然后每次把 offset 增加 10。

```hurl
POST https://www.wegame.com.cn/api/v1/wegame.pallas.game.LolBattle/GetBattleList
Content-Type: application/json
Referer: https://www.wegame.com.cn/helper/lol/index.html
trpc-caller: wegame.pallas.web.LolBattle
Cookie: {{cookie_header}}

{
  "account_type": 1,
  "area": {{area}},
  "id": "{{puin}}",
  "count": 10,
  "filter": "",
  "offset": {{offset}},
  "from_src": "lol_helper"
}

HTTP 200
[Asserts]
jsonpath "$.result.error_code" == 0
```

### 拉取一场详情

运行命令时额外传入 `--variable game_id=<game_id>`。

```hurl
POST https://www.wegame.com.cn/api/v1/wegame.pallas.game.LolBattle/GetBattleDetail
Content-Type: application/json
Referer: https://www.wegame.com.cn/helper/lol/index.html
trpc-caller: wegame.pallas.web.LolBattle
Cookie: {{cookie_header}}

{
  "account_type": 2,
  "area": {{area}},
  "id": "{{openid}}",
  "game_id": "{{game_id}}",
  "from_src": "lol_helper"
}

HTTP 200
[Asserts]
jsonpath "$.result.error_code" == 0
```

执行时建议：

```bash
umask 077
hurl --variables-file private/wegame.hurlvars \
  --variable offset=0 \
  --output private/raw/list-000.json \
  private/list.hurl
```

不要把包含真实值的命令发到聊天，不要用 `echo`/`cat` 打印 Cookie 或 cURL 文件。Hurl 示例只是请求模板；真正的分页停止条件、去重、断点续跑和频率控制仍要由采集程序实现。

## 7. 字段映射与未知值

- 队列名称优先用 `game_queue_id` 映射；`game_mode` 可能是 `KIWI` 一类内部代码，不应直接当展示名称。
- 地图、英雄、装备、海克斯都需要带版本号的外部映射表；映射不到时保留 ID 并显示 `未知(ID)`，不要静默丢弃。
- 新版本英雄、装备、海克斯可能晚于映射表出现，报告中要显示映射覆盖率。
- `GetBattleReport`、`GetPlayerRecentStat` 中的生涯数字口径不一定等于最近 500 场之和，只用于补充或交叉校验，不要混用。
