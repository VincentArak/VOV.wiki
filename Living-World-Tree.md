# 动态世界树

World Tree 不是一张固定树图。它是 Git 仓库拓扑的可视化，树的尺寸、分叉和状态会随仓库变化而重新生成。

## Git 与树的映射

| Git 概念 | World Tree 表现 |
| --- | --- |
| 默认分支 / `main` | 主树干 |
| 其他分支 | 从分叉提交处生长出的枝干 |
| Commit | 镶在木材上的生长符文/年轮节点 |
| Fork point | 树枝从树干或父枝伸出的愈合结 |
| Merged branch | 回接主干的弧线与合并结 |
| Open Pull Request | 着火的活动枝条与 Quest |
| Closed, unmerged branch | 暗红、枯萎的枝条 |
| Contributor | Atlas 顶部的 Hands 统计 |

## 不可破坏的动态行为

树的几何由 repository topology 和 layout 计算生成：

- 分支增加时生成新枝；分支减少时对应枝条消失。
- Commit 数影响枝条长度、节点密度和整体尺度。
- 分叉 SHA 与合并 SHA 决定枝条的起点和回接位置。
- 树冠簇由当前树干和枝条布局共同生成。
- 大型仓库会使用层级细节（LOD）；缩小时省略过密标签，放大后恢复。

`world-tree-bark-v3.webp` 与 `world-tree-foliage-v3.webp` 只通过 SVG pattern 叠加在这些动态 path 上。因此素材提高了质感，但不会把树冻结成背景图，也不会丢失随分支增减而生长/缩小的能力。

`world-tree-underpainting-v3.webp` 仅用于“尚未种下仓库”的空状态。

## Open PR 火焰

当分支关联未关闭的 Pull Request 时：

- 枝条上方绘制三层不同颜色、宽度和相位的动画火焰描边。
- 分支标记显示火焰符号。
- 动效使用已有 branch path，因此火焰始终跟随真实枝条曲线。
- `prefers-reduced-motion: reduce` 下停止持续动画，但仍保留清晰的高亮状态。

## 树内交互

- 鼠标滚轮：以指针位置为中心缩放。
- 拖动树图区空白：平移 SVG 树。
- `+` / `−`：分级缩放。
- Fit/Reset：恢复完整树视图。
- 单击枝条或分支标记：高亮当前枝及其祖先链，并在 Selection 中显示状态。
- 单击 Commit：显示 SHA、提交信息和 GitHub 链接。
- 悬停：显示轻量 Tooltip；位置通过 DOM 更新，避免整棵树在 pointer move 时重渲染。

## Repository Atlas 卷轴

World Tree 页面外壳是一张完整卷轴：

- 在非交互区域按住并拖动，可在有限范围内移动整张卷轴。
- 双击非交互区域可回到居中位置。
- 树图区、按钮、链接、输入框与右侧信息栏不会触发卷轴拖动。
- 卷轴移动与树内 pan/zoom 相互独立。

## 数据与令牌

仓库数据由浏览器调用 GitHub API 并缓存。访问令牌是可选项，用于提高 API 限额和访问私有仓库；令牌只保存在当前浏览器的本地数据库中，不写入源码或 Wiki。
