# lol年度报告数据采集skill

一个面向 Codex 的国服《英雄联盟》年度报告数据采集 Skill。它重点解决“如何安全拿到并校验数据”，不把报告限定成某一种模板。

Skill 会指导代理：

- 优先用 `ego-browser` 打开官方 LOL 助手页，并把 QQ/WeGame 登录、扫码和二次验证交还给用户；
- 通过用户已登录的 WeGame 会话调用 Pallas 接口，不接触密码或验证码；
- 分页拉取最近最多 500 场列表，并逐场获取 10 人详情；
- 保存原始层、标准化层和可分享的报告安全层；
- 校验完整性、覆盖范围、挂机/重开口径和隐私字段；
- 按需从指标菜单选择常规统计、趣味称号、行为风格和“莽夫—稳健保命”式娱乐画像。

## 数据源与边界

- 主方案：WeGame 英雄联盟助手页面使用的 Pallas 接口。
- 历史上限：实测单账号最多返回最近 500 场；`count` 最大为 10，`offset >= 500` 返回空。
- 自然年限制：如果最近 500 场没有覆盖到 1 月 1 日，报告必须标注覆盖不足，不能声称包含全年所有对局。
- 这是非官方、会随 WeGame 页面变化的采集方案，不是腾讯或 Riot 的公开 API 承诺。
- Riot 官方 API 不覆盖腾讯国服完整历史战绩；SGP/LCU 等客户端方案放在进阶降级说明中，不作为默认路径。

## 安装

```bash
git clone https://github.com/leedalei/lol-annual-report-data-collection-skill.git \
  ~/.codex/skills/lol-annual-report-data-collection
```

重新打开 Codex 后，可以通过 `$lol-annual-report-data-collection` 调用。

示例请求：

```text
使用 $lol-annual-report-data-collection 引导我登录 WeGame，采集我本人国服账号最近可访问的战绩，并先列出可选的年度报告指标。
```

第一次使用时，用户需要亲自在浏览器里完成 WeGame/QQ 登录。代理不应要求用户在对话里发送密码、Cookie、验证码或完整 HAR。

## 仓库结构

```text
.
├── SKILL.md
├── README.md
├── agents/openai.yaml
└── references/
    ├── login-and-auth.md
    ├── wegame-api.md
    ├── normalization-and-quality.md
    ├── metrics-catalog.md
    └── fallbacks-and-limits.md
```

## 隐私与合规

本仓库只包含方法和字段说明，不包含任何真实账号、Cookie、token、openid、PUIN、玩家名称或原始战绩。采集时请把本地凭据和原始数据放在仓库之外，或放进已被 `.gitignore` 忽略的本地目录。

只查询自己有权查看的账号，不绕过登录、付费墙、访问控制或反作弊。接口和字段可能变化；遇到认证失败应让用户重新登录，而不是尝试规避。
