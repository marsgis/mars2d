# Mars2D 二维地图客户端开发平台

<p align="center">
<img src="http://mars2d.cn/logo.png" width="300px" />
</p>

<p align="center">🌎 一款免费的二维地图客户端开发平台</p>

<p align="center">
  <a target="_blank" href="https://github.com/marsgis/mars2d">
    <img alt="GitHub stars" src="https://img.shields.io/github/stars/marsgis/mars2d?style=flat&logo=github" />
  </a>
  <a target="_blank" href="https://www.npmjs.com/package/mars2d">
    <img alt="Npm version" src="https://img.shields.io/npm/v/mars2d.svg?style=flat&logo=npm&label=version" />
  </a>
  <a target="_blank" href="https://www.npmjs.com/package/mars2d">
    <img alt="Npm downloads" src="https://img.shields.io/npm/dt/mars2d?style=flat&logo=npm&label=downloads" />
  </a>
</p>

[**English**](./README_EN.md) | [**中文**](./README.md)

## 简介

Mars2D 是一款免费的二维地图客户端开发平台，基于 [Leaflet](http://leafletjs.com/) 优化提升，采用 B/S 架构，支持多行业扩展，提供大数据可视化与实时流数据可视化能力，可快速实现浏览器和移动端的地图呈现与空间分析。

- 官网：<http://mars2d.cn>
- 开发教程：<http://mars2d.cn/docs/>
- API 文档：<http://mars2d.cn/api/>
- 问题反馈：[GitHub Issues](https://github.com/marsgis/mars2d/issues) ｜ [Gitee Issues](https://gitee.com/marsgis/mars2d/issues)
- 更新日志：[CHANGE.md](./CHANGE.md)

## 当前主仓库

Mars2D SDK 主仓库包含版本更新日志与开源仓库导航。

- GitHub：<https://github.com/marsgis/mars2d>
- Gitee：<https://gitee.com/marsgis/mars2d>

## 功能示例

每个功能一个独立案例，当前开源的 Vue 3 版源码见 [mars2d-example](https://github.com/marsgis/mars2d-example)，效果与官网示例一致。

- GitHub：<https://github.com/marsgis/mars2d-example>
- Gitee：<https://gitee.com/marsgis/mars2d-example>

[打开在线示例](http://mars2d.cn/example.html)

<img src="http://marsgis.cn/img/project/mars2d-doc/example1.jpg" width="480" alt="功能示例" />

原生 JS 版示例未单独开源，可在[官网教程](http://mars2d.cn/docs/guide/example-es5/)查看在线效果。

## 项目模板

模板统一维护在 mars2d-templates：

- GitHub：<https://github.com/marsgis/mars2d-templates>
- Gitee：<https://gitee.com/marsgis/mars2d-templates>

分为两类：

- **基础项目（`mars2d-project-*`）**：包含常用地图功能与业务示例，适合作为实际项目起点。
- **最简模板（`mars2d-template-*`）**：只保留一个二维地图页面和最小工程配置，适合快速了解 SDK 在不同技术栈中的引入方式。

| 模板 | 技术栈 | 目录 | 教程 / 视频 |
| --- | --- | --- | --- |
| Vue 基础项目 | Vue 3 + Vite | [`mars2d-project-vue`](https://github.com/marsgis/mars2d-templates/tree/master/mars2d-project-vue) | [教程](http://mars2d.cn/docs/guide/project-vue/) / [视频](https://www.bilibili.com/video/BV1DR4y1G75T/) |
| 原生 JS 基础项目 | 原生 JS + gulp | [`mars2d-project-es5`](https://github.com/marsgis/mars2d-templates/tree/master/mars2d-project-es5) | [教程](http://mars2d.cn/docs/guide/project-es5/) |
| Vue 最简模板 | Vue 3 + Vite | [`mars2d-template-vue`](https://github.com/marsgis/mars2d-templates/tree/master/mars2d-template-vue) | — |
| React 最简模板 | React + Vite | [`mars2d-template-react`](https://github.com/marsgis/mars2d-templates/tree/master/mars2d-template-react) | — |
| Angular 最简模板 | Angular | [`mars2d-template-angular`](https://github.com/marsgis/mars2d-templates/tree/master/mars2d-template-angular) | — |
| Electron 最简模板 | Vue 3 + Electron | [`mars2d-template-electron`](https://github.com/marsgis/mars2d-templates/tree/master/mars2d-template-electron) | — |
| 原生 JS 最简模板 | 原生 JS（静态页面） | [`mars2d-template-es5`](https://github.com/marsgis/mars2d-templates/tree/master/mars2d-template-es5) | — |
| uni-app 最简模板 | uni-app | [`mars2d-template-uni-app`](https://github.com/marsgis/mars2d-templates/tree/master/mars2d-template-uni-app) | — |

每个目录都是可独立运行的工程，Gitee 目录路径与上表一致，运行方式见各目录 README。

## 在线体验

### 基础项目

**Vue 基础项目** ｜ [在线体验](http://mars2d.cn/project/vue/index.html)

<img src="http://marsgis.cn/img/project/mars2d-vue-project-jcxm/1.jpg" width="420" alt="Vue 基础项目" />

## 授权协议

Mars2D SDK 采用 **“社区免费版 + 商业授权版”** 双重授权。

[![License](https://img.shields.io/badge/license-Apache--2.0%20%2B%20Mars2D%20Additional%20Terms-blue)](./LICENSE)

- **社区免费版**：基于 **Apache License 2.0** 并附加《Mars2D 免费版附加条款》。可免费用于学习、开发和商业项目，但**必须保留**页面周边的 Mars2D Logo 和 F12 控制台输出的版权信息，不得移除、遮挡、修改或通过任何技术手段规避。
- **商业授权版**：按 SDK 大版本付费，可去除页面 Logo、替换 F12 控制台信息，并提供盖章授权、专属技术支持和缺陷修复；不限项目数、节点数、用户数和期限。

| 对比项 | 社区免费版 | 商业授权版 |
| --- | --- | --- |
| 页面 Logo | ✅ 必须保留 | ❌ 已移除 |
| F12 控制台信息 | 通用版权信息（须保留） | 显示贵单位名称 |
| 授权费用 | 免费 | 按大版本一次性付费 |
| 数量 / 期限限制 | 无 | 无 |
| 商业交付 / 招投标 | 须保留署名 | 提供盖章授权 |

📘 完整协议：[`LICENSE`](./LICENSE) ｜ [购买授权](http://mars2d.cn/buy.html)
