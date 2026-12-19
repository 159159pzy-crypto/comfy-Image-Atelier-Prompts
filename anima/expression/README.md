# 表情扩展包（Anima，117 条）

[返回仓库首页](../../README.md) · [主项目](https://github.com/159159pzy-crypto/comfy-Image-Atelier)

为 Comfy Image Atelier 表情池准备的可导入扩展，共 **117** 条，按 9 个表情分类组织。全部条目的 `title` 与 `prompt` 均唯一。

> [!IMPORTANT]
> Comfy Image Atelier 1.9.0 正式版尚未内置本包，可直接导入。主项目 `main` 分支自 2026-12-12 起已内置这 117 条表情；在已内置的版本中，重复导入会报“名称与内置条目冲突，内置条目不可覆盖”，无需再次导入。

## 文件清单

| 文件 | 内容 |
| --- | --- |
| `custom-prompts-expression-expansion-20261211.json` | 全部 117 条，一次导入 |
| `README.md` | 本说明 |

## 分类覆盖

| 分组 | 分类短名 | 条数 |
| --- | --- | ---: |
| 愉悦表情 | 愉悦 | 18 |
| 羞涩表情 | 羞涩 | 13 |
| 悲伤表情 | 悲伤 | 14 |
| 愤怒表情 | 愤怒 | 13 |
| 惊讶表情 | 惊讶 | 12 |
| 紧张表情 | 紧张 | 12 |
| 坚定表情 | 坚定 | 9 |
| 个性表情 | 个性 | 16 |
| 平静表情 | 平静 | 10 |
| **合计** | — | **117** |

`groups` 填完整分组名（如 `愉悦表情`），`categories` 填分类短名（如 `愉悦`）。

## 导入步骤

1. 在随机工作台的「表情」卡片点「管理池 →」，打开「表情池」抽屉。
2. 点「批量导入」，在「表情池批量导入」对话框中选择 `custom-prompts-expression-expansion-20261211.json`。
3. 把自动填入的「导入大项名称」改为 `expression_anima_tags_expansion_v1`。
4. 预览应显示「新增 117、冲突 0、错误 0」，确认没有错误行后点「确认导入」。

> [!NOTE]
> 不同版本的摘要栏用词可能略有差异；若批量出现“名称与内置条目冲突，内置条目不可覆盖”，说明当前版本已经内置本包，无需重复导入。若已经导入过本包，再次导入时会显示冲突/已有条目，可按需选择覆盖或跳过。

## 条目结构

```json
{
  "section": "expression",
  "title": "浅笑",
  "prompt": "smile, closed mouth",
  "subtitle": "Soft Smile",
  "gender": "unknown",
  "hair": "",
  "eye": "",
  "copyright": "",
  "groups": ["愉悦表情"],
  "categories": ["愉悦"],
  "traits": ["smile", "closed mouth"]
}
```

- JSON 外壳为 `{"version": 1, "items": [...]}`，可整包一次导入。
- `title` 为中文名称，`subtitle` 为英文副标题，便于中英双语显示与检索。
- `groups` 在导入大项下建立对应分组；`categories` 与 `traits` 用于分类和特征筛选。
- 标签采用英文规范名，全部为表情相关标签，不含成人内容。
