# 剪辑描述 JSON 编辑器

给「文件名剪辑语言」用的可视化编辑器：把素材拖进段落 → 背景 → 弹出物的结构里，标好关系（且 / 并 / 或）、时长与特效，一键导出 `描述.json`，交给本地 agent 按规范渲染。

在线使用：https://ethanmakes.github.io/clip-json-editor/

- 单文件网页，Tailwind 与 SortableJS 已内置在仓库里，不依赖第三方 CDN
- 编排自动存浏览器本地；工具栏有「导出存档 / 导入存档」可跨设备迁移
- 无 Service Worker，更新 = 推送后刷新页面
