# VOV Wiki

![VOV emblem](https://raw.githubusercontent.com/VincentArak/VOV/main/public/vov-emblem-v3.webp)

VOV 是一个本地优先的任务管理器：任务是 Quest，项目是 Campaign，组织结构是 Repository，Git 历史则会长成一棵可以阅读和操作的 World Tree。数据默认保存在浏览器 IndexedDB 中；GitHub 数据由浏览器直接读取。

## 当前视觉重构

主分支已完成中古奇幻 UI 重构，并加入可操作的 Living World Map：

- 主界面使用深色雕花木框、旧羊皮纸、金属徽记和真实蜡封素材。
- 所有内部页面共享同一套羊皮纸、墨色、边框、表单与弹窗语言。
- World Tree 页面是一张完整的 Repository Atlas 卷轴，可拖动；树本身仍可独立缩放和平移。
- 树干、树枝、树根和树冠的形状继续由真实 Git 拓扑实时生成，图像素材只提供木纹和叶片质感。
- Open Pull Request 会让对应树枝出现火焰、余烬与发光提示。
- 全站侧栏都可收起，并可用带动画的宝石图钉固定。
- Dashboard 的 Progress 是带闪烁、流光、火舌与余烬的魔兽式状态条。
- World Map 首先是一张由海洋分隔四块真实大陆的奇幻地图，靠近后才会发现大陆同时是 To Do、In Progress、In Review、Done 四个 Kanban 投放区。
- 任务卡可在大陆内自由摆放或跨海拖动；中央动态漩涡用于把任务送回 Backlog。
- 动画遵守 `prefers-reduced-motion`。

## 性能基线

- 非首页路由按页面拆包，导航悬停或键盘聚焦时预热对应 chunk。
- 首屏 JavaScript 从 691.20 kB 降至 366.77 kB；gzip 从 210.27 kB 降至 117.96 kB。
- 通用 UI 静态资源从 23.34 MiB 降至 1.80 MiB；World Map 的三张独立 WebP 素材按路由使用，约 2.03 MiB，并移除外部字体请求。
- Quest 列表使用延迟搜索与 IndexedDB 批量排序写入。
- 关系图稳定后停止动画帧；卷轴拖动不再触发整棵 World Tree 重渲染。

## 快速开始

```bash
npm install
npm run dev
```

开发服务器默认位于 `http://localhost:5173`。生产检查：

```bash
npm run lint
npm run build
```

## Wiki 导航

- [[视觉系统与生成素材|Visual-System]]
- [[动态世界树|Living-World-Tree]]
- [[动态世界地图|Living-World-Map]]
- [[交互与响应式布局|Interaction-and-Responsive-Layout]]
- [[开发与验证|Development-and-Verification]]

## 相关链接

- [代码仓库](https://github.com/VincentArak/VOV)
- [当前主分支](https://github.com/VincentArak/VOV/tree/main)
