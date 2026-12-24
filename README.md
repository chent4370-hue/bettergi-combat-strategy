# bettergi-combat-strategy

一个给 AI Agent 用的 Skill：**BetterGI（原神自动化）战斗策略编写与自动战斗设置**。

整理自 B 站 UP 主「BetterGI」官方账号的视频《战斗策略编写与自动战斗设置【绮喵小课堂】》（[BV1bASbzqEj2](https://www.bilibili.com/video/BV1bASbzqEj2)，33:54，主讲：绮凉凉），并对照 BetterGI 开源代码与 `combat_avatar.json` 做了关键字核对。非官方文档，游戏或 BetterGI 版本更新后请以实际界面为准。

## 内容

| 文件 | 说明 |
|---|---|
| `SKILL.md` | 主入口：策略文件放哪、语法速览、七条铁律、写新策略流程、常见问题索引 |
| `references/combat-commands.md` | 指令全表（`e/q/attack/charge/wait/ready/check/keydown/click/round` 等）与示例、不确定点 |
| `references/auto-fight-settings.md` | 自动战斗设置速查、排障对照表、万能战斗策略逐项核对清单 |
| `references/teams.md` | 队伍策略示例（月感电队等） |
| `examples/*.txt` | 可直接放进 `User\AutoFight\` 的示例策略 |
| `changelog.md` | 更新记录 |

## 覆盖要点

- 一行 = `角色名 空格 动作1,动作2,...`；换人回车另起一行；`//` 或 `#` 注释；`;` 等于换行
- `attack(n)` 的 n 是**秒**不是次数，想要「打 N 下」得实测秒数
- `e(wait)` 等战技冷却、`e(fast)` 没好就跳过、`e(hold)` 长按、`e(hold,wait)` 组合
- 写进文件的顺序 ≠ 游戏里接得上：上一行行尾补 `wait`，一次只改一处 ±0.1 秒
- `ready` 等队伍编号、`check` 问战斗结束、`keydown/keyup` 按住松开
- 自动战斗设置排障：接不上 / 不出场 / 打完还循环 / 不聚材料 / 超时
- 万能策略里「盾奶位」「聚集材料」等要跟着队伍改

## 安装

把整个文件夹放进你的 Agent 用户技能目录即可，例如：

```
<agent workspace>/.user_skills/bettergi-combat-strategy/
```

或直接在会话中让 Agent 读取本仓库的 `SKILL.md`。

## 示例策略

`examples/伊涅芙_哥伦比娅_砂糖_菲林斯_月感电.txt`（复制到 BetterGI 的 `User\AutoFight\` 目录后，在「选择战斗策略」下拉里可见）：

```
伊涅芙 e,q
哥伦比娅 e,q
砂糖 attack,e
菲林斯 e,e,attack,q,attack(2),dash,e(wait),q,attack(2),dash
```

## 声明

- 视频内容与版权归原作者（BetterGI / 绮凉凉）所有；本仓库为学习笔记性质的文字整理，仅供个人参考。
- 部分界面按钮名、指令细节因 BetterGI 版本不同可能有差异，已在文中标注「不确定 / 以游戏内为准」。