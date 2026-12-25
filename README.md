# happyGo

一个仿稀土掘金首页的前端练习项目（HTML + CSS + jQuery），仓库描述为 "ByteDance project"。

## 目录结构

```text
.
├── JuejinBlog-master/     # 参考/练习目录
└── happyGo/               # 页面实现
    ├── index.html         # 首页（文章列表，滚动加载）
    ├── detail.html        # 文章详情页
    ├── css/               # 样式
    ├── js/                # index.js（列表渲染与滚动节流）、jQuery
    ├── lib/               # 依赖库
    └── image/             # 图片资源
```

## 本地预览

直接用浏览器打开 `happyGo/index.html` 即可查看页面骨架。

首页文章列表通过 `happyGo/js/index.js` 中的 `$.ajax` 请求远端接口 `http://39.103.227.108:49154/article/list`；如果该后端不可达，列表标题与摘要会保持空白，这属于预期现象而非前端渲染错误。

## 技术栈

- HTML5 / CSS3
- jQuery（含滚动节流与虚拟列表式渲染）

## 协作

欢迎通过 Issue 讨论改进方向，或 Fork 后提交 Pull Request。建议保持改动聚焦、可本地预览验证，并避免提交大体积构建产物。
