# 动态世界地图

Living World Map 是一张真正的地理地图，同时也是 Kanban。第一眼看到的是四块有不规则海岸线、山地、森林、道路与城市的大陆；海洋明确把它们分开。工作流含义只由大陆上的羊皮纸旗帜揭示：

| 大陆 | Task 状态 | 地貌 |
| --- | --- | --- |
| The Uncharted Wilds / To Do | `available` | 暖赭色荒野与山地 |
| The Great Marches / In Progress | `in_progress` | 苔绿沼泽与森林 |
| The Council Keep / In Review | `pending_review` | 灰紫色雪山与城堡 |
| The Verdant Expanse / Done | `completed` | 深绿森林、河流与巨树 |

## 拖放与持久化

- 世界坐标系固定为 4000×2500；相机只通过 DOM transform 平移和缩放。
- 每块大陆有与图像轮廓匹配的不规则 polygon。Quest 放手时执行 point-in-polygon，因此海面不是状态列，大陆本身才是投放区。
- 跨大陆拖动同时更新 Task 的 `status` 与 `worldMapPosition`。
- `worldMapPosition.x/y` 保存为所属大陆 bounds 内的归一化局部坐标，刷新、缩放和响应式重排后仍落在原位置。
- 在同一大陆内移动只改变坐标；投放到海面会弹回原处。

数据库 v13 为旧 Task 补充 `worldMapPosition: null`。旧数据会按当前状态获得稳定的默认位置，首次移动后写入精确位置。旧备份即使没有该字段也能继续读取。

## Backlog 漩涡

四大陆之间的海盆覆盖一张透明生成漩涡素材。拖入时转速、亮度与橙色符文光增强，Quest 被标记为 `continentId: "backlog"` 并从大陆消失。点击漩涡打开 Backlog 抽屉，可将任务恢复到 To Do。

## 地图控制

- 拖海面平移；滚轮或左侧控件缩放；Fit 按钮重新完整对齐地图。
- 左下 minimap 展示当前视口，并可直接点击定位。
- 顶栏提供新 Quest、标题/标签搜索、优先级筛选、自定义大陆和 Atlas Archive。
- Atlas Archive 保留原有图片地图、地点节点和父子 Map 层级；新世界地图没有删除旧功能。
- 自定义大陆使用透明生成岛屿素材，可选择绑定的工作流状态，设置持久化在浏览器本地。

## 生成素材

运行素材位于 `public/`：

- `world-kanban-atlas-v1.webp`：四块明确分海的手绘地理世界。
- `backlog-maelstrom-v1.webp`：透明顶视魔法海洋漩涡。
- `workflow-island-v1.webp`：透明自定义岛屿。

这些位图只负责地貌和物理质感；标签、Quest 内容、交互轮廓、状态、计数和可访问性仍由真实 DOM/SVG 与 IndexedDB 数据驱动。

所有循环动画都受 `prefers-reduced-motion` 控制。
