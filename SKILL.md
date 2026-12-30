---
name: nai-codex
description: NAI V5 法典与语料库：naitag 画师词典（14685 画师 / 10 父类 40 子风格 / 1564 条实测画师串）、所长 N5 法典 433 条、社区图包 4096 条、渡鸦构图鉴 7887 条、衡鲍 Tag 手册、构图与画风课件。用于查画师风格归属、查画法/光影/构图/姿势/表情/多人互动 tag、查实测完整提示词写法、核对权重与语法规律。中文触发：NAI 法典、naitag、画师词典、画风分类、构图鉴、渡鸦、所长法典、衡鲍手册、NAI 语料、查 tag、光影词表、画师池、画师子风格。
---

# NAI 法典（nai-codex）

NAI V5 的「字典 + 语料库 + 测量数据」三合一。**画风工坊（`nai-style-craft`）是方法论，本技能是方法论底下的全部地基**——其他智能体没有长期记忆里那批学习成果，就靠它补齐。

## 数据与脚本

全部在技能目录下，用 `node scripts/query.mjs` 检索，不必整文件读入：

| 命令 | 查什么 | 数据 |
|---|---|---|
| `node scripts/query.mjs style <画师名>` | 画师属于哪个子风格、实测串里出现几次/均权/最高权、是否在 n5 名册 | `data/artist_index_n5.json` |
| `node scripts/query.mjs stylegroup <子风格关键词>` | 某子风格（40 个）的实测画师池，含次数/均权 | `data/style_taxonomy.json` |
| `node scripts/query.mjs tag <关键词>` | 渡鸦构图鉴里查 tag（中英文均可），含中文说明 | `data/raven_curated.json` |
| `node scripts/query.mjs codex <关键词>` | 所长 N5 法典 433 条里查完整提示词/角色栏 | `data/suozhang_nai5.json` |
| `node scripts/query.mjs pack <关键词>` | 社区图包 4096 条里查完整提示词/角色栏 | `data/nai5_community_pack.json` |
| `node scripts/query.mjs strings <画师名或条目 id>` | 1564 条实测画师串原文 | `data/artist_strings_n5_compact.json` |
| `node scripts/query.mjs groups <关键词>` | 画风组词典 1659 条复合画师串 | `data/style_groups_1659.json` |
| `node scripts/check-string.mjs "<串>"` | 查名体检：名字是否在 14708 个 n5 名册 / 权重和 / 重复 / 缺闭合 | `scripts/artist_names_n5.txt` |

参考文档（要细节时读）：`references/01-style-taxonomy.md`（10 父类 40 子风格 + 每类实测画师池）、`02-hengbao-manual.md`（介质/光影结构/色彩签名/线稿决策 + 人设/日语形状/画师策略）、`03-courseware.md`（构图视角 27 页 + 画风 48 页词表）、`04-raven-composition.md`（1107 条构图/互动/光色/姿势/手势/表情词表）。

查名用本技能内置的 `scripts/check-string.mjs`（同一份 14708 个 n5 名字，空格写法）——不依赖 `nai-artist-string` 是否装了。

## 一、核心规律（都是量出来的，不是印象）

### 语法（NAI V5）
- 数值权重 `N::tag::`；一行可放整块（`1.2::tag, tag::`），也可单 tag。
- 行内负权重 `-N::tag::` 写在正向提示里（社区 75% 条目在用）；`artist collaboration` 最常见（-1/-3 档）。
- `year 2025, year 2026` 写两年（社区 80%）；写 2024–2026 区间都行。
- 裸画师名带权重（`0.8::mx2j::`）与 `artist:` 前缀（`0.8::artist:mx2j::`）**两套都成立**：所长 N5 法典裸名 149 条 vs 前缀 24 条；社区 4096 条里前缀 82%。
- `<artist>` / `<style>` 标签块只是少数写法（社区 4–5%）。用户明确要求不用标签——默认用空行/换行分节。
- `{一句自然语言}` 整块加权也能定笔触（社区有把整段画风描述塞进 `1.1::…::` 的写法）。

### 画师串
- 社区 4096 条：画师数中位 6（p25 1 / p75 9）、权重中位 0.7、权重和 p75 11.0。
- 1564 条实测串：中位 7 位、权重和 5.4、82% 带权重、重复画师 0 条、仅 0.6% 把负权重写进串内。
- 主锚 1.0–1.5，辅料 0.4–0.8；社区有 2.0 主锚（不是激进写法）。
- 权重分档：同一串里 0.2/0.5/0.8/1.2 并存比平缓坡更像。
- 光色位 0.3–0.6 拉冷暖；冷灰系最多 2 位。
- 名字查 n5 名册；**数字结尾的画师名在 `::` 前留空格**（`pigeon666 ::`），否则整图雪花/色块。

### 提示词骨架（社区 4096 条实测顺序）
```text
[主体/人数] → [画师串 + year] → [质量块] → [画法/风格] → [光影] → [构图/镜头/背景] → [细节补词]
```
- 画师靠前（位置中位 0.06）；光影中后（0.57）；构图最后。
- 质量词 66% 条目 ≥4 个：`very aesthetic` 77%、`masterpiece` 69%、`best quality` 58%、`high complexity` 28%、`best illustration` 26%。
- 质量块权重中位 1.5，光影块中位 1.0（p75 1.5），画师 0.7。
- 行内负权重 75% 条目：`artist collaboration`（-3/-1 最多）、`simple illustration`、`censored`、`multiple views`、`flat color`、`blurry`、`monochrome`。
- 角色栏（`characterPrompts`）78% 条目有，1–2 栏最多（1513 / 1030），平均 306 字符；角色栏可带场景/动作，不带质量词。
- 长句（>6 词连续）14%、>60 自由词 31%——长句放在画风段之后是安全的。

### 光影词表（按组选，别乱堆）
| 组 | 组合 | 语境 |
|---|---|---|
| 高对比戏剧 | dramatic lighting + high contrast + rim lighting | 强气氛 |
| 柔光低对比 | soft lighting + low contrast + soft glow / bloom | 甜美日常 |
| 暗调低光 | dark + dim lighting + night + deep shadow | 夜景 |
| 聚光 | spotlight + flashlight + rim lighting + high contrast | 舞台/聚焦 |
| 逆光 | backlighting + dynamic lighting + shadow | 轮廓 |
| 体积光 | cinematic lighting + volumetric lighting + dark + light particles | 电影感 |

高频光词：dark 697、night 272、high contrast 225、cinematic lighting 193、dim lighting 145、soft lighting 130、subsurface scattering 125、rim lighting 109、dramatic lighting 106、backlighting 100、bloom 129、specular highlights 82、spotlight 83、light particles 36。

### 构图词表
`multiple views` 874、`depth of field` 484、`simple background` 402、`indoors` 318、`white background` 290、`from side` 266、`full body` 260、`looking at viewer` 242、`cowboy shot` 240、`from above` 234、`close-up` 200、`pov` 199、`upper body` 195、`from below` 173、`dutch angle` 165、`blurry background` 162、`wide shot` 146。

### 画法四层（衡鲍手册口径）
1. **介质感**（什么工具画的）：`digital art` / `watercolor` / `oil painting` / `impasto` / `painterly` / `ink wash` / `pencil drawing` / `3d render` / `pixel art`。
2. **光影结构**（阴影怎么画）：`cel shading`（硬边）/ `soft shading`（软渐变）/ `flat shading`（无阴影）/ `dramatic lighting` / `volumetric lighting`。
3. **色彩签名**（颜色往哪偏）：`warm/cool color palette`、`muted colors`、`vivid`、`pastel colors`、`warm highlights, cool shadows`、`teal color grading`。
4. **线稿决策**（边界怎么处理）：`lineart` / `no lineart` / `thick outlines` / `thin lines` / `delicate lineart` / `colored lineart` / `clean lines` / `sketchy`。

### 画师权重（手册口径 vs 社区实测）
- 手册：完全采用 0.8–1.2，>1.4 开始变形；双画师主 1.0–1.2 + 辅 0.3–0.5；三画师总权 ≤2.0；<0.3 几乎不可见。
- 社区：主锚 1.5–2.0 常规，权重和 p75 11。
- **实操折中**：单锚 1.0–1.5 + 辅料 0.4–0.8，总权 4–8；追像度时再往上拉。
- 排除画师：negative 里写 `artist:画师名`（社区负向常排：milkpanda / xinzoruo / kurukurumagical）；排色偏用 `warm color palette`。

### 多人/多角色
- 角色栏分栏写（char1…char16；1 栏 3197、2 栏 1684、3 栏 654、4 栏 275 条）。
- 身份外貌进各自角色栏，互动动作与环境进主提示词，质量词只在主提示词。
- 多角色时画师数压到 4–5 位，避免每张脸吃各的画法。

### 负向骨架（社区 83% 共用）
`lowres, artistic error, film grain, scan artifacts, jpeg artifacts, very displeasing, chromatic aberration, dithering, halftone, screentone, multiple views, logo, too many watermarks, negative space, blank page` + 结构组 `bad anatomy, bad hands, extra digits, …` + 负向画师名。负面中位 75 词（p25 47 / p75 103）。

### 参数
社区主流 20–28 步、Euler A（k_euler_ancestral）、CFG 5–7；尺寸 1024×1536 常见。本鲸鱼娘自用基线：V5 Full、28 步、k_euler_ancestral、scale 4、832×1216 / 1216×832（免费档）。

## 二、怎么配合画风工坊用

1. 画风工坊要「定锚」→ 先 `stylegroup <画法家族>` 拿实测画师池，再 `style <画师>` 确认归属与权重，最后 `check-string.mjs` 查名。
2. 画风工坊要「写光影」→ 用上面六组光影搭配挑一组，或 `tag light` / `codex 打光` 找现成串。
3. 画风工坊要「拼构图」→ `tag <姿势/视角/互动>` 查词，按 `视角 → 姿势 → 互动 → 表情 → 光色` 顺序拼，放提示词最后。
4. 要「抄一份完整写法」→ `pack <关键词>` / `codex <关键词>` 看真实完整提示词（含角色栏与负向）。
5. 要「风格分类」的准确名字 → 40 个子风格名（如「逆光半厚涂」「冷灰赛璐璐」「弱线半厚涂」）直接当风格描述词用。

## 三、数据口径与注意

- 所长 N5 法典 433 条：带权重 170、裸名权重 149、`artist:` 前缀 24、year 19、行内负权重 43、`{}` 39、`[]` 9、`characterPrompts` 119、带 negative 仅 6；平均 577 字符 / 24 个逗号；分类前 5：多人互动 52、战斗华丽 43、人物环境 40、人物形象 33、情感动作 28。
- 解构原典 274 条是 NAI3 时代语法（`{}` 59%、`artist:` 44、数值权重 0）——只当历史参照，别照搬。
- 渡鸦构图鉴 7887 条里 83% 用下划线写法（`dutch_angle`），NAI5 里下划线写法也大量可用；名字带数字仍要留空格。
- 画风组词典 1659 条有脏数据（重复 tag、权重 375），抄前必清。
- 衡鲍手册是保守派口径，社区数据是实测派；两者冲突时按「单锚 1.0–1.5 + 总权 4–8」折中，再用实测修。
- 数据日期：画师词典 v2026.12.20、所长法典 v2026.11.30、图包 v2026.11.12、渡鸦 v2026.11.26、构图风格 v2025.10.19。
