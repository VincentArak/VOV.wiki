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

## 验证基线

本轮功能分支提交前执行：

- `npm run build`：通过；Vite 仅报告主 chunk 超过 500 kB 的体积提示。
- `npm run lint`：通过；仍有少量原有 React Hook / Fast Refresh warning，无 error。
- `git diff --check`：通过。
- 凭据扫描：没有提交 GitHub Token；仓库中仅保留密码输入框的示例 placeholder。

## 性能重构结果

| 指标 | 重构前 | 重构后 |
| --- | ---: | ---: |
| 首屏 JavaScript | 691.20 kB | 366.77 kB |
| 首屏 JavaScript（gzip） | 210.27 kB | 117.96 kB |
| `public/` 静态资源 | 23.34 MiB | 1.80 MiB |
| Framer Motion 共享 chunk | 121.60 kB | 已移除 |

实现包括路由级 lazy loading、导航意图预取、精确 Zustand selector、稳定的 LiveQuery 空数组、Quest 延迟搜索/批量写入、关系图休眠，以及 World Tree 卷轴的逐帧 DOM transform。

## 人工验收清单

- 调整浏览器宽高，确认 Dashboard 主框架四边贴合且无白边。
- 在每个左侧导航页面开合侧栏，并验证图钉状态跨页面保留。
- 载入拥有不同分支数量的仓库，确认树枝、树冠与统计会增减。
- 选择分支、Commit 和 PR，检查 Selection、Quest Log 与 GitHub 链接。
- 在 World Tree 外壳空白处拖动并双击归位；在树内单独拖动和缩放。
- 检查 Open PR 枝条火焰和 Dashboard Progress 动效。
- 打开系统“减少动态效果”，确认装饰动画停止而状态仍可辨识。
