# 视觉系统与生成素材

## 设计方向

本轮界面以“可以操作的古代冒险者档案”为视觉核心。页面不再像一组现代卡片套了复古颜色，而是由三层真实材质构成：外层深色木雕框架、中层旧羊皮纸、最上层墨线、金属与蜡封信息。

主要规则：

- 羊皮纸使用暖棕、烟熏金与近黑墨色，不使用刺眼纯白。
- 标题和正文使用内置 Cormorant Garamond / Cormorant SC 字体，并提高关键文字的字重和对比度。
- 功能色保持低饱和：进度用暗红与熔金，成功用苔绿，警告用酒红，选择态用旧金。
- 边框保持硬质、雕刻、压印感；避免现代圆角玻璃卡片。
- 生成图片是可替换的视觉资产，布局、可访问性和动态图形仍由 HTML/CSS/SVG 控制。

## ImageGen 素材

下列素材位于应用的 `public/` 目录：

| 文件 | 用途 | 处理原则 |
| --- | --- | --- |
| `vov-emblem-v3.webp` | 全站侧栏 VOV 徽标 | 保留蓝宝石与黄金主构图，透明背景 |
| `wax-seal-v3.webp` | Dashboard 右侧蜡封 | 酒红封蜡、四角星压印、透明背景 |
| `sidebar-pin-v3.webp` | 固定侧栏图钉 | 老金属、蓝宝石、真实物件质感 |
| `world-tree-scroll-v2.webp` | World Tree 整页卷轴 | 上下卷轴杆、破损纸边、中央可读区域 |
| `world-tree-underpainting-v3.webp` | 尚未加载仓库时的树底画 | 只在空状态显示，不替代动态图树 |
| `world-tree-bark-v3.webp` | 动态树干/树枝/树根木纹 | 作为 SVG pattern 覆盖，不改变几何 |
| `world-tree-foliage-v3.webp` | 动态树冠叶片纹理 | 作为 SVG pattern 覆盖，不改变树冠数据 |
| `medieval-main-frame-v2.webp` | Dashboard 主边框 | 深色雕花木材与黄铜结构 |
| `medieval-sidebar-v2.webp` | 全站侧栏材质 | 与主边框共享同一材质语言 |
| `parchment-ledger-v2.webp` | Dashboard 羊皮纸底板 | 保留污渍、裂纹和边缘磨损 |

## 字体

字体以 WOFF2 随应用发布，不依赖外部字体 CDN：

- `Cormorant Garamond 400/500/600`：正文、标题与数字。
- `Cormorant Garamond Italic 400`：少量叙事性提示。
- `Cormorant SC 500`：栏目眉题与小型大写标签。

正文必须在纹理最重的位置仍然可读。不要仅依赖阴影修正文案；优先提高字号、字重和墨色对比度。

## 动效语言

- Progress 使用暗红色能量填充、金色高光、横向流光、火舌和余烬。
- Open PR 使用贴合树枝曲线的多层火焰描边与火焰符号。
- 图钉固定时有压入、轻微旋转和宝石发光；取消固定时反向松开。
- 低动态偏好下关闭非必要动画，保留状态本身。
