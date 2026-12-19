# Comfy Image Atelier · 扩展提示词库

> Extended prompt library for [Comfy Image Atelier](https://github.com/159159pzy-crypto/comfy-Image-Atelier).

这是 [Comfy Image Atelier](https://github.com/159159pzy-crypto/comfy-Image-Atelier) 的扩展提示词库：按模型和内容池提供可直接导入的 JSON 提示词包，用来补充工作台的随机词库。现有的姿势与表情包和主项目内置扩展同源，同时保留独立文件，供尚未内置这些内容的版本导入。

[主项目](https://github.com/159159pzy-crypto/comfy-Image-Atelier) · [使用指南](https://github.com/159159pzy-crypto/comfy-Image-Atelier/blob/main/docs/guide.md) · [最新发布](https://github.com/159159pzy-crypto/comfy-Image-Atelier/releases/latest)

> [!WARNING]
> 姿势包包含 R-18 分级内容，仅面向成年用户。所有条目均为虚构成年角色，不指向真实人物，也不含未成年指向标签、性器官描写、体液或血腥内容；本仓库只提供文本提示词，不含示例图片。请确认所在地法律与使用场景允许此类内容。

> [!IMPORTANT]
> **先确认应用版本。** Comfy Image Atelier 1.9.0 正式版尚未内置这里的扩展包，可按下方步骤导入。主项目 `main` 分支自 2026-12-12 起已内置 634 条姿势与 117 条表情；在已内置的版本中，这些条目是只读内置项，再次导入会提示“名称与内置条目冲突，内置条目不可覆盖”，无需导入，直接使用即可。

## 当前内容

| 模型 / 池 | 内容 | 条目 | 文件与说明 | 状态 |
| --- | --- | ---: | --- | --- |
| Anima / 姿势池 | 姿势 + 取景 + 视角，五档分级 | 634 | [全部 JSON](anima/pose/pose-expansion-all-634.json) · [说明](anima/pose/README.md) | 可用 |
| Anima / 表情池 | 九类表情标签 | 117 | [全部 JSON](anima/expression/custom-prompts-expression-expansion-20261211.json) · [说明](anima/expression/README.md) | 可用 |
| Anima / 角色池 | 角色扩展 | — | `anima/character/` | 预留 |
| Anima / 服装池 | 服装扩展 | — | `anima/clothing/` | 预留 |
| Anima / 背景池 | 背景与环境扩展 | — | `anima/background/` | 预留 |
| Krea 2 | 母题扩展 | — | `krea/` | 预留 |

- **姿势包**：634 条，分 1级 全年齢、2级 R-15、3级 R-18(軟派)、4级 R-18、5级 R-18(硬派) 五档。条目以人数、姿势、取景和视角标签为主，另含少量服装穿脱/遮挡、道具、状态与面部标签；不含具体背景与光影，以降低与背景池等其他池的冲突。
- **表情包**：117 条，覆盖愉悦、羞涩、悲伤、愤怒、惊讶、紧张、坚定、个性、平静九类；全部为表情相关标签。
- **后续**：角色、服装、背景与 Krea 2 母题的目录已预留，后续补充时沿用相同的导入格式与说明结构。

## 快速导入

1.9.0 等尚未内置这些扩展包的版本，可在随机工作台直接导入。推荐使用下面的统一大项名，便于日后识别和整理。全量包与按级文件二选一即可，不要重复导入。

### 姿势包

1. 在随机工作台的「姿势」卡片点「管理池 →」，打开「姿势池」抽屉。
2. 点「批量导入」，在「姿势池批量导入」对话框中选择 `anima/pose/pose-expansion-all-634.json`（或按级文件）。
3. 把自动填入的「导入大项名称」改为 `pose_anima_tags_expansion_v1`；按级导入时保持同一个大项名即可归入同一大项。
4. 预览应显示「新增 634、冲突 0、错误 0」（按级文件分别为 131 / 124 / 123 / 130 / 126），确认没有错误行后点「确认导入」。

### 表情包

1. 在随机工作台的「表情」卡片点「管理池 →」，打开「表情池」抽屉。
2. 点「批量导入」，在「表情池批量导入」对话框中选择 `anima/expression/custom-prompts-expression-expansion-20261211.json`。
3. 把自动填入的「导入大项名称」改为 `expression_anima_tags_expansion_v1`。
4. 预览应显示「新增 117、冲突 0、错误 0」，确认没有错误行后点「确认导入」。

> [!NOTE]
> 不同版本的摘要栏用词可能略有差异；关键是所有行均为新增且没有错误。若批量出现“名称与内置条目冲突，内置条目不可覆盖”，说明当前版本已经内置该扩展包，无需再次导入。重复导入同一文件时，已有条目会显示为冲突/已有，可按需选择覆盖或跳过。

## 目录结构

```text
.
├── anima/
│   ├── pose/            # 姿势扩展包（634 条，五档分级）
│   ├── expression/      # 表情扩展包（117 条，九类）
│   ├── character/       # 角色扩展（预留）
│   ├── clothing/        # 服装扩展（预留）
│   └── background/      # 背景与环境扩展（预留）
├── krea/                # Krea 2 母题扩展（预留）
├── LICENSE
└── README.md
```

每个已有扩展包的目录内都包含可直接导入的 JSON 与说明；`anima/pose/pose-expansion-index.json` 还提供机器可读的清单与统计。

## 分级与内容边界

姿势包从 3 级起为 R-18，五档分级如下：

| 级别 | 安全标记 | 内容范围 |
| --- | --- | --- |
| 1级 全年齢 | `safe` | 日常姿态，无暴露 |
| 2级 R-15 | `sensitive` | 露肩、露背、露腰等轻度暗示，不裸露 |
| 3级 R-18(軟派) | `nsfw` | 裸体展示与曲线，不含行为过程 |
| 4级 R-18 | `explicit` | 单人及双人成人内容，以标签表达 |
| 5级 R-18(硬派) | `explicit` | 多人、复杂体位、束缚玩法等，以标签表达 |

- 全部姿势按成年虚构角色构图编写，不指向真实人物，不含未成年指向标签，不含性器官、体液或血腥描写。
- 4-5 级以人数、体位和性行为类别等标签表达，不写过程叙述；使用这些分级时，建议按所用模型的质量前缀写法把 `safe` 换成 `explicit`。
- 详细分级、视角覆盖和导入说明见[姿势包说明](anima/pose/README.md)。

## 新增扩展约定

- 扩展包放在对应模型/池目录下，至少包含可直接导入的 JSON 和一份 README；README 应写明条目数、导入池、推荐大项名、预览预期与兼容性。
- JSON 采用 Atelier 自定义词库导入格式：`{"version": 1, "items": [...]}`。每条至少包含 `section`、`title`、`prompt`，可按模板提供 `subtitle`、`groups`、`categories`、`traits` 等字段；字段约束以 Atelier 当前导入模板为准。
- 单次导入最多 2000 条，文件不超过 5 MiB；`title` 在同池内唯一，且不能与内置条目重名；`groups` 用于在导入大项下建立分组。
- 成人向内容沿用现有分级标记与边界；新增包应附带适用的内容提示，不包含未成年指向、性器官、体液或血腥描写。

## 许可

本仓库采用 [MIT License](LICENSE)。扩展包内容与 [Comfy Image Atelier](https://github.com/159159pzy-crypto/comfy-Image-Atelier) 保持同一许可；标签使用 Danbooru 规范名。
