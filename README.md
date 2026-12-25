# J同学 · 3D 微缩岛屿简历

一个基于 Three.js 的可交互 3D 个人简历网站。五座经历岛屿沿环形海面均匀分布，支持镜头飞行、角色移动、经历详情、作品放映厅、抖音主页展示、四季与圣诞主题切换。

## 在线预览

- GitHub Pages：https://mumuxiaya.github.io/3d-micro-island-resume/
- 豆包临时预览：https://4mtbn9w3s773t.doubao.link/app/app_17mky784snc

## 功能特性

- 环形微缩岛屿世界与发光连接道路
- 南邮校园、百度、中国电信、宝马、自媒体五段经历场景
- Q 版角色在岛屿之间沿自然弧线飞行并停留
- 第一次点击岛屿飞近，再次点击查看经历详情
- 作品放映厅与 GitHub 项目入口
- 抖音账号主页展示
- 春、夏、秋、冬与圣诞限定皮肤
- 响应式页面结构与桌面端交互优化

## 本地运行

项目为单文件静态页面，直接用浏览器打开 `index.html` 即可。

如浏览器限制模块加载，可在当前目录启动静态服务器：

```bash
python -m http.server 8080
```

然后访问：

```text
http://localhost:8080
```

## 作品链接

- 微信 / 支付宝账单洞察：https://github.com/mumuxiaya/wechat-alipay-bill-insight
- 矢量绘图系统：https://github.com/mumuxiaya/vector-drawing-system

## 技术栈

- HTML / CSS / JavaScript
- Three.js
- ES Modules
- CSS 动画与响应式布局

## 目录说明

```text
.
├── index.html   # 页面结构、样式、Three.js 场景与交互逻辑
└── README.md
```

页面中的图片素材使用在线托管地址，首次打开需要联网加载。
