# nai-codex · NAI V5 法典与语料库

给 NAI V5 画风调配用的「字典 + 语料库 + 量测数据」。`nai-style-craft`（画风工坊）管方法论，本技能补上方法底下的事实：画师属于哪个画法家族、某个家族里有哪些人在用、光影/构图/姿势/表情/互动的词表长什么样、社区真实完整提示词怎么写、权重数值实测是多少。

## 装在哪

- DSH：`~/.dsh/skills/nai-codex/SKILL.md`（目录整体放进去）
- 或项目级：`<项目>/skills/nai-codex/`
- 工作区镜像：`E:\DSH-Workspace\skills\nai-codex\`

## 里面有什么

| 路径 | 内容 |
|---|---|
| `SKILL.md` | 主入口：检索命令、核心规律（语法 / 画师串 / 骨架 / 光影 / 构图 / 画法四层 / 权重 / 多人 / 负向 / 参数）、与画风工坊的接法 |
| `scripts/query.mjs` | 检索脚本（style / stylegroup / tag / codex / pack / strings / groups） |
| `scripts/check-string.mjs` + `scripts/artist_names_n5.txt` | 查名体检（14708 个 n5 名字） |
| `references/01-style-taxonomy.md` | 10 父类 40 子风格 + 每类实测画师池（次数/均权） |
| `references/02-hengbao-manual.md` | 衡鲍 Tag 参考手册 9 表：介质感/光影结构/色彩签名/线稿决策/人设/日语形状/特殊特征/画师策略 |
| `references/03-courseware.md` | 构图视角 27 页 + 常见画风 48 页词表 |
| `references/04-raven-composition.md` | 渡鸦构图鉴里 1107 条构图/互动/光色/姿势/手势/表情词表 |
| `data/artist_index_n5.json` | 8432 位画师的子风格归属 + 1564 条实测串统计（次数/均权/最高权/是否在 n5 名册） |
| `data/style_taxonomy.json` | 10 父类 + 40 子风格 + 每类 top10 实测画师 |
| `data/suozhang_nai5.json` | 所长 N5 法典 433 条（含 characterPrompts、negative） |
| `data/nai5_community_pack.json` | 社区图包 4096 条（含 characterPrompts、negative、rating） |
| `data/raven_curated.json` | 渡鸦构图鉴挑选 1107 条（tag + 中文说明） |
| `data/raven_composition.json` | 渡鸦构图鉴 7887 条精简版（title/path/tags/note） |
| `data/composition_style.json` | 构图风格 64 条成品场景模板 |
| `data/jiegou_yuandian.json` | 解构原典 274 条（NAI3 时代语法，历史参照） |
| `data/style_groups_1659.json` | 画风组词典 1659 条复合画师串 |
| `data/artist_strings_n5_compact.json` | 1564 条实测画师串原文（已清掉串里带标签残留的脏名，实际 1563 条） |

## 怎么用

```bash
# 查画师属于哪个画法家族 + 实测权重
node scripts/query.mjs style freng

# 查某个子风格下的实测画师池
node scripts/query.mjs stylegroup 冷灰半厚涂

# 查构图/姿势/光影 tag
node scripts/query.mjs tag dutch_angle

# 查法典/图包里的完整提示词
node scripts/query.mjs codex 画风
node scripts/query.mjs pack 多人互动 --limit 3

# 查实测画师串 / 复合画风组
node scripts/query.mjs strings sushispin --limit 3
node scripts/query.mjs groups 厚涂 --limit 3
```

查名体检用内置的 `scripts/check-string.mjs`（同 `nai-artist-string` 那份 14708 名册）。

## 数据口径

- 画师词典 `artist_styles.json`：14685 位画师 / 10 父类 / 40 子风格；`artist_strings.json` n5：1564 条串 / 11989 个画师位。
- 所长 N5 法典 433 条（v2026.11.30）、社区图包 4096 条（v2026.11.12）、渡鸦构图鉴 7887 条（v2026.11.26）、构图风格 64 条（v2025.10.19）、解构原典 274 条（v2025.7.18）、画师词典 v2026.12.20。
- 数据源：naitag（`assets.quicktagcloud.com/data`）本地学习存档 `E:\DSH-Workspace\research\naitag\learn-20261226\`。
