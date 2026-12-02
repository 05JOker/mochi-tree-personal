# MochiServe Studio

一个纯前端、零依赖构建的交互式「麻薯冰淇淋出品台」概念站。单文件 HTML，打开即用，全部画面由 Canvas 2D 实时绘制。

![MochiServe Studio](docs/cover.jpg)

## 亮点

- **9 关键帧转台精灵**：前 / 侧 / 后等 9 个手绘关键帧按角度插值合成，配合独立的「动态 3D 眼部合成器」，转动时瞳孔与眼睑会跟随透视变化，不会贴图穿帮。
- **180 切片流变软体**：冰淇淋体被切成 180 条竖向切片，随下拉、挤压、回弹逐层形变，模拟真实软体糖浆的下坠与堆积。
- **五幕编排**：挤料 → 落下 → 落座 → 塑形 → 定格，一条时间轴贯通，可播放、暂停、拖拽、单帧跳转。
- **触感音效**：Web Audio 实时合成 click / extrude / pinch / bounce / swish / reveal 六种拟音，无任何音频文件。
- **暗场分镜 + 结构解剖**：深色滚动影院段落按 320vh 滚动推进镜头；浅色「解剖台」拆解锥筒、奶浆、光泽三层结构，并可实时调弹性与摆动参数。
- **导出成图**：一键把当前画面导出为 PNG，附赠 confetti 揭幕。

## 技术栈

| 项 | 说明 |
| --- | --- |
| 结构 | 单文件 `index.html`，无框架、无打包、无 npm |
| 样式 | Tailwind CSS 3.4（CDN）+ 内联 CSS 变量与毛玻璃质感 |
| 渲染 | Canvas 2D（转台合成、软体切片、静态帧合成） |
| 动效 | `requestAnimationFrame` 60fps 主循环 + 耦合扭转弹簧 |
| 音效 | Web Audio API 振荡器实时合成 |
| 交互 | 指针拖拽、滚轮/键盘/滑杆、按钮手势，全站无文案依赖 |

## 运行

直接双击 `index.html` 即可，或者起一个静态服务：

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080
```

依赖仅两个 CDN 资源（Tailwind CSS、canvas-confetti），需联网首次加载。

## 目录

```
.
├── index.html      # 完整站点（结构 / 样式 / 渲染 / 音频 / 交互）
├── docs/cover.jpg  # README 封面
└── README.md
```

## 浏览器支持

Chrome / Edge / Safari / Firefox 最新版本。`backdrop-filter`、`AudioContext` 在旧版浏览器上会降级但不影响主体渲染。

## License

MIT
