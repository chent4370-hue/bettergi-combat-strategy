# 变更日志

> 格式：`日期 ｜ 结论 ｜ 影响 ｜ 验证状态`

## 2026-12-24 ｜ 建库

- 从《战斗策略编写与自动战斗设置【绮喵小课堂】》（BV1bASbzqEj2，UP：BetterGI / 绮凉凉）整理出 SKILL.md + 3 篇 reference（指令全表、自动战斗设置与万能策略清单、队伍示例）。｜ 全库 ｜ 已验证（视频转写整理）
- 对照 BetterGI 源码核对：`Method.cs` 含 `attack/普攻`、`dash/冲刺`；`CombatStrategyResolver` 支持 `User\AutoFight` 下 `.txt/.json`；`combat_avatar.json` 中 菲林斯 skillCD=6、伊涅芙=16、哥伦比娅=17、砂糖=15。｜ 指令 / 自动选择 ｜ 已验证（源码精读）
- 示例策略 `伊涅芙_哥伦比娅_砂糖_菲林斯_月感电.txt` 放入 `User\AutoFight\` 后可被下拉识别。｜ 示例 ｜ 已验证（写入+回读）
- 待验证：菲林斯 `e(wait)` 是否按 `skillCD=6` 正确等北国枪阵 CD；`attack(2)` 能否稳定打完期望的普攻段数。