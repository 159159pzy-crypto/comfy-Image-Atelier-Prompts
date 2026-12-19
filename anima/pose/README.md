# 姿势扩展包 v1（Anima 标签化 姿势 + 视角）

[返回仓库首页](../../README.md) · [主项目](https://github.com/159159pzy-crypto/comfy-Image-Atelier)

共 **634** 条，五个分级各 ≥100 条，全部通过校验并做过一次真实导入演练。

> [!IMPORTANT]
> Comfy Image Atelier 1.9.0 正式版尚未内置本包，可直接导入。主项目 `main` 分支自 2026-12-12 起已内置这 634 条姿势；在已内置的版本里，这些条目是只读内置项，再次导入会报“名称与内置条目冲突，内置条目不可覆盖”，无需重复导入。

## 文件清单

| 文件 | 内容 |
| --- | --- |
| `pose-expansion-all-634.json` | 全部 634 条，一次导入 |
| `pose-level1-1级-131.json` | 1级 全年齢（safe）131 条 |
| `pose-level2-2级-124.json` | 2级 R-15（sensitive）124 条 |
| `pose-level3-3级-123.json` | 3级 R-18(軟派)（nsfw）123 条 |
| `pose-level4-4级-130.json` | 4级 R-18（explicit）130 条 |
| `pose-level5-5级-126.json` | 5级 R-18(硬派)（explicit）126 条 |
| `pose-expansion-index.json` | 清单/统计/字段说明（机读） |
| `README.md` | 本说明 |

## 导入步骤

1. 在随机工作台的「姿势」卡片点「管理池 →」，打开「姿势池」抽屉。
2. 点「批量导入」，在「姿势池批量导入」对话框中选择 `pose-expansion-all-634.json`（或按级文件）。
3. 把自动填入的「导入大项名称」改为 `pose_anima_tags_expansion_v1`；按级导入时保持同一个大项名，即可归入同一大项。
4. 预览应显示「新增 634、冲突 0、错误 0」（按级文件分别为 131 / 124 / 123 / 130 / 126），确认没有错误行后点「确认导入」。

全量包与按级文件二选一，不要重复导入。按级文件适合只希望启用部分分级的用户。

> 若预览批量出现“名称与内置条目冲突，内置条目不可覆盖”，说明当前版本已经内置本包，无需再导入。

## 每条的结构

```text
1girl, solo, standing, contrapposto, hand on own hip, looking to the side, full body, from side
└ 人数/构图 ─┘ └──── 姿势 ────┘ └ 取景 ┘ └ 视角 ┘
```

- `title`：`L1-001 单手叉腰侧身站定`，全库唯一，便于检索。
- `subtitle`：`1级 全年齢 · standing / from side`，直接看出家族和视角。
- `groups`：`[级别, 姿势家族]`，导入后在大项下分别建立级别与家族分组，条目同时归入两组（例如同时出现在「1级 全年齢」和「站姿」下）。`站姿` 与 `站立位` 是两个独立家族分组，后者用于站立位性行为条目。
- `categories`：`[级别, 家族 slug, safe|sensitive|nsfw|explicit]`，第三位可直接筛分级；`站姿` 与 `站立位` 在源包里都记为 `standing`。
- `traits`：条目标签排序 + `tierN`，用于搜索。

`prompt` 以人数、姿势、取景和视角标签为主；少量条目包含服装穿脱/遮挡（如 `clothes pull`、`skirt lift`、`towel`、`see-through clothes`）、道具/状态（如 `holding sex toy`、`on floor`、`after bathing`）以及视线、闭眼、微笑等面部标签；不含具体背景和光影。

**为什么基本不写场景**：随机台字段顺序是 quality → artist → people → character → clothing → pose → background → expression，
姿势正文里带完整场景会和背景字段打架；所以这里以姿势 + 取景 + 视角为主，场景交给背景池。少量条目带有服装穿脱、道具或状态标签，与服装池等叠加使用时请留意。

## 分级与配合

| 级别 | 安全标记 | 写法 | 质量前缀建议（以模型推荐为准） |
| --- | --- | --- | --- |
| 1级 全年齢 | safe | 日常姿态，肩/腰/腿部线条，无暴露 | 默认串（含 safe）直接用 |
| 2级 R-15 | sensitive | 露肩/露背/露腰、衣物半褪、俯仰视角，不裸露 | 默认串，safe 可保留或换 sensitive |
| 3级 R-18(軟派) | nsfw | 裸体展示、M字腿、四肢着地、臀背曲线，无行为过程 | 把 safe 换成 nsfw |
| 4级 R-18 | explicit | 单人自慰、传教士/后入/骑乘/站立/口交等体位，用标签表达 | 把 safe 换成 explicit |
| 5级 R-18(硬派) | explicit | 两男一女、两女一男、多人、复杂体位、绳缚/吊缚/束具 | 把 safe 换成 explicit |

**边界**：角色一律为虚构成年人，不指向真实人物；不含未成年指向标签、性器官/体液/血腥描写；4-5 级以人数、体位和性行为类别标签表达，不写过程叙述。

## 视角覆盖（全库，按主视角统计）

视角按每条的主视角（即 `subtitle` 末尾的视角）统计；`L1-119 侧脸轮廓特写` 同时带有 `profile` 标签，未重复计入。

| 视角 | 条数 |
| --- | --- |
| from above | 165 |
| from side | 148 |
| from below | 98 |
| from behind | 86 |
| dutch angle | 37 |
| straight-on | 35 |
| profile | 25 |
| pov | 14 |
| foreshortening | 14 |
| fisheye | 6 |
| from outside | 6 |

## 姿势家族覆盖（全库）

`站姿` 与 `站立位` 的源分类都记为 `standing`，下表的 standing 合并计算两者。

| 家族 | 条数 |
| --- | --- |
| 站姿 / 站立位（standing）| 65 |
| 坐姿（sitting）| 49 |
| 卧姿（lying）| 46 |
| 跪姿（kneeling）| 38 |
| 自慰（masturbation）| 34 |
| 四肢着地（all_fours）| 32 |
| 前倾弯腰（leaning）| 32 |
| 两男一女（mmf）| 30 |
| 姿态特写（detail）| 26 |
| 百合（yuri）| 26 |
| 蹲姿（squatting）| 25 |
| 动态（dynamic）| 24 |
| 两女一男（ffm）| 24 |
| 束缚玩法（bondage）| 24 |
| 手臂上身（arms）| 21 |
| 足部聚焦（foot）| 20 |
| 复杂体位（complex）| 20 |
| 背后位（behind）| 16 |
| 多人混战（group）| 16 |
| 传教士仰卧（missionary）| 14 |
| 骑乘抱坐（riding）| 14 |
| 口交手交（oral）| 14 |
| 足交（footjob）| 14 |
| 百合多人（yuri_group）| 6 |
| 极限体位（extreme）| 4 |

## 已做的质量校验

1. 634 条全部用项目代码 `CustomPromptStore.preview_import` + `commit_import` 在独立临时库演练：new=634、error=0。
2. 全部标签均已对照产包时的 Danbooru 标签库命中（标签库保留下划线写法，prompt 中转为空格分隔），繁体和别名写法已统一为规范名。
3. `title` 与 `prompt` 全库唯一；产包时标题与既有 1939 条姿势池、当时的内置条目均不重名。
4. 每条包含 7–10 个 prompt 标签，`traits` 为 3–7 个（含 `tierN`），prompt 长度 58–113 字符。
5. 少量条目同时带语义包含标签（如 `standing` 与 `standing sex`、`from behind` 与 `sex from behind`），按实际语义保留。
6. 不含 `masterpiece`、`best quality` 等质量词，不含打光或完整场景背景标签；`indian style` 作为姿势名保留。
7. 视角按主视角统计，每级至少 11 种、单一主视角占比 ≤27%；按产包时本地标签库统计，197 个姿势标签全部命中，最低出现数为 1324（`figure four sitting`）。

## 不建议的用法

- 不要再在正文里叠 `masterpiece, best quality`：质量词归质量前缀或随机台 quality_prompt。
- 不要给单条加 `(tag:2)` 之外的大权重：Anima 权重需要更高才生效，全篇加权会糊。
- 4-5 级如出现手部/解剖问题，负面追加 `bad hands, bad anatomy, extra fingers`，不要靠正向堆词硬拉。
