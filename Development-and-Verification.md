# 开发与验证

## 本地命令

```bash
npm install
npm run dev
npm run lint
npm run build
```

Docker 生产预览：

```bash
docker compose up --build
```

默认 Docker 地址为 `http://localhost:8173`。

## 本轮重构入口

| 关注点 | 主要文件 |
| --- | --- |
| 全局侧栏、徽标、图钉 | `src/components/Layout.tsx`, `src/medieval-dashboard.css` |
| Dashboard 结构与 Progress | `src/pages/DashboardPage.tsx`, `src/medieval-dashboard.css` |
| 内部页面统一皮肤 | `src/medieval-pages.css`, `src/components/ui/*` |
| Atlas 页面和卷轴拖动 | `src/pages/WorldTreePage.tsx`, `src/worldtree/worldtree.css` |
| 动态树 SVG | `src/components/worldtree/GitWorldTree.tsx` 与 `WorldTree*.tsx` |
| Git 树布局 | `src/worldtree/core/*` |
| 生成材质 SVG pattern | `src/components/worldtree/TreeDefs.tsx` |
| Living World Map | `src/pages/MapsPage.tsx`, `src/components/worldmap/*`, `src/worldmap/*` |

## 验证基线

本轮功能分支提交前执行：

- `npm run build`：通过；首屏与 World Map 保持独立 chunk。
- `npm run lint`：通过，无 warning、无 error。
- `git diff --check`：通过。
- 凭据扫描：没有提交 GitHub Token；仓库中仅保留密码输入框的示例 placeholder。

## 性能重构结果

| 指标 | 重构前 | 重构后 |
| --- | ---: | ---: |
| 首屏 JavaScript | 691.20 kB | 366.77 kB |
| 首屏 JavaScript（gzip） | 210.27 kB | 117.96 kB |
| 通用 `public/` UI 资源 | 23.34 MiB | 1.80 MiB |
| Framer Motion 共享 chunk | 121.60 kB | 已移除 |

Living World Map 另有三张按页面使用的 WebP：四大陆底图、透明 Backlog 漩涡和透明自定义岛屿，共约 2.03 MiB。地图页面自身的延迟加载 JS 为约 31 kB、CSS 为约 23 kB；它们不进入 Character 首页首包。

实现包括路由级 lazy loading、导航意图预取、精确 Zustand selector、稳定的 LiveQuery 空数组、Quest 延迟搜索/批量写入、关系图休眠，以及 World Tree 卷轴的逐帧 DOM transform。

## 人工验收清单

- 调整浏览器宽高，确认 Dashboard 主框架四边贴合且无白边。
- 在每个左侧导航页面开合侧栏，并验证图钉状态跨页面保留。
- 载入拥有不同分支数量的仓库，确认树枝、树冠与统计会增减。
- 选择分支、Commit 和 PR，检查 Selection、Quest Log 与 GitHub 链接。
- 在 World Tree 外壳空白处拖动并双击归位；在树内单独拖动和缩放。
- 检查 Open PR 枝条火焰和 Dashboard Progress 动效。
- 在 World Map 内拖动海面、缩放、使用 minimap 重定位，再把任务依次投放到四块大陆和中央漩涡，刷新后确认状态与坐标保留。
- 开合全站侧栏并改变视口比例，确认世界地图自动 fit，右侧和底部无白边。
- 打开系统“减少动态效果”，确认装饰动画停止而状态仍可辨识。
