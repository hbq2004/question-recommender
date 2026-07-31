# 🔗 同类题推荐系统 V12（question-recommender）

Obsidian DataviewJS 视图：在**整个仓库**中推荐与当前专题笔记「同标签树」的题目，并内置六级评级、间隔复习计划、Tasks 复习任务同步与打印功能。

## 功能

- **全库同类题推荐**：候选题必须同时命中当前文件全部 tags 的标签树（AND 逻辑，含任意层级子标签）
- **题目页识别**：只收录带「题目」标记嵌入图片的页面
- **六级评级**：0（无法看懂）～5（熟练掌握）+ 历史峰值 `peak_level` + 结构化降级检测
- **自动复习计划**：按复习模式分级计算 `next_review`，降级题间隔再压缩 50%
- **Tasks 自动同步**：在对应日记（`_Daily_Tasks/`）自动创建/更新复习任务，兼容 Templater 文件夹模板
- **即时筛选**：表格上方一键切换「仅看降级题」
- **旧数据清理**：自动删除旧版生成的 Notice 降级警告属性
- **打印/PDF**：当前筛选结果按每页 1 题排版，可直接「另存为 PDF」

## 使用

把 `question-recommender` 文件夹放进 Obsidian 库（例如 `_Scripts/question-recommender`），在任意专题笔记中插入 DataviewJS 代码块：

````markdown
```dataviewjs
dv.view("_Scripts/question-recommender")
```
````

## 数据口径

| 字段 | 说明 |
| --- | --- |
| `level` | 当前评级（0～5，删除属性 = 暂未评级） |
| `peak_level` | 历史最高评级 |
| `previous_level` | 上一次评级 |
| `regressed` / `regressed_from` | 是否降级 / 从哪一级降下来 |
| `next_review` | 下次复习日期（`YYYY-MM-DD`） |
| `review_count` / `last_reviewed` | 复习次数 / 上次复习时间 |
| `level_history` | 评级历史（最近 20 条） |

- 降级 = `regressed=true` 或 `level < peak_level`
- 复习间隔按 `reviewMode`（默认 `accelerated`）对应等级天数；0 级当天复习，降级题 × 0.5（至少 1 天）

## 配置

编辑 `view.js` 顶部的 `CONFIG`：

- `reviewMode` / `reviewSchedules`：复习强度与各等级间隔
- `regressedReviewFactor`：降级题间隔压缩系数
- `dailyNoteFolder` / `dailyNoteFormat` / `dailyTaskHeading` / `reviewTaskPrefix`：日记与任务格式
- `templaterWaitTimeoutMs`：等待 Templater 模板写入的超时
- `tasksGlobalFilter`：Tasks 插件 Global Filter
- `cleanupLegacyRegressionNoticesOnLoad`：启动时清理旧 Notice 降级警告
- `repairExistingTasksOnLoad`：一次性迁移旧任务（完成后务必改回 `false`）
- `maxResults` / `historyLimit`：展示上限 / 评级历史条数

## 依赖

- Obsidian + **Dataview** 插件（必需）
- Templater、Tasks 插件（可选，用于模板与任务增强）

## 许可证

MIT License