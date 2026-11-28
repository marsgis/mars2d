# Mars2D 2D Map Client Development Platform

<p align="center">
<img src="http://mars2d.cn/logo.png" width="300px" />
</p>

<p align="center">🌎 A free 2D map client development platform</p>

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

## Introduction

Mars2D is a free 2D map client development platform built on [Leaflet](http://leafletjs.com/) with optimizations. It uses a browser/server (B/S) architecture, supports multi-industry extension, and provides big-data visualization and real-time streaming visualization for map rendering and spatial analysis on browsers and mobile devices.

- Website: <http://mars2d.cn>
- Tutorials: <http://mars2d.cn/docs/>
- API Reference: <http://mars2d.cn/api/>
- Issues: [GitHub Issues](https://github.com/marsgis/mars2d/issues) | [Gitee Issues](https://gitee.com/marsgis/mars2d/issues)
- Changelog: [CHANGE.md](./CHANGE.md)

## Main Repository

The Mars2D SDK main repository includes the changelog and open-source repository navigation.

- GitHub: <https://github.com/marsgis/mars2d>
- Gitee: <https://gitee.com/marsgis/mars2d>

## Feature Examples

Each feature is a standalone example. The open-source Vue 3 source code is available in [mars2d-example](https://github.com/marsgis/mars2d-example), matching the official online examples.

- GitHub: <https://github.com/marsgis/mars2d-example>
- Gitee: <https://gitee.com/marsgis/mars2d-example>

[Open the online examples](http://mars2d.cn/example.html)

<img src="http://marsgis.cn/img/project/mars2d-doc/example1.jpg" width="480" alt="Feature examples" />

The Vanilla JS examples are not open-sourced as a separate repository; their online demos are available in the [documentation](http://mars2d.cn/docs/guide/example-es5/).

## Project Templates

Templates are maintained in mars2d-templates:

- GitHub: <https://github.com/marsgis/mars2d-templates>
- Gitee: <https://gitee.com/marsgis/mars2d-templates>

Two categories:

- **Base projects (`mars2d-project-*`)**: common map features and business examples, suitable as a starting point for real projects.
- **Minimal templates (`mars2d-template-*`)**: one 2D map page with minimal project configuration, useful for learning how to integrate the SDK into different stacks.

| Template | Stack | Directory | Tutorial / Video |
| --- | --- | --- | --- |
| Vue base project | Vue 3 + Vite | [`mars2d-project-vue`](https://github.com/marsgis/mars2d-templates/tree/master/mars2d-project-vue) | [Tutorial](http://mars2d.cn/docs/guide/project-vue/) / [Video](https://www.bilibili.com/video/BV1DR4y1G75T/) |
| Vanilla JS base project | Vanilla JS + gulp | [`mars2d-project-es5`](https://github.com/marsgis/mars2d-templates/tree/master/mars2d-project-es5) | [Tutorial](http://mars2d.cn/docs/guide/project-es5/) |
| Vue minimal template | Vue 3 + Vite | [`mars2d-template-vue`](https://github.com/marsgis/mars2d-templates/tree/master/mars2d-template-vue) | — |
| React minimal template | React + Vite | [`mars2d-template-react`](https://github.com/marsgis/mars2d-templates/tree/master/mars2d-template-react) | — |
| Angular minimal template | Angular | [`mars2d-template-angular`](https://github.com/marsgis/mars2d-templates/tree/master/mars2d-template-angular) | — |
| Electron minimal template | Vue 3 + Electron | [`mars2d-template-electron`](https://github.com/marsgis/mars2d-templates/tree/master/mars2d-template-electron) | — |
| Vanilla JS minimal template | Vanilla JS (static page) | [`mars2d-template-es5`](https://github.com/marsgis/mars2d-templates/tree/master/mars2d-template-es5) | — |
| uni-app minimal template | uni-app | [`mars2d-template-uni-app`](https://github.com/marsgis/mars2d-templates/tree/master/mars2d-template-uni-app) | — |

Each directory is a standalone project. Gitee uses the same directory paths as the table above; see each directory's README for run instructions.

## Live Demos

### Base Project

**Vue base project** | [Live Demo](http://mars2d.cn/project/vue/index.html)

<img src="http://marsgis.cn/img/project/mars2d-vue-project-jcxm/1.jpg" width="420" alt="Vue base project" />

## License

Mars2D SDK uses a dual licensing model: **Community Free Edition + Commercial License**.

[![License](https://img.shields.io/badge/license-Apache--2.0%20%2B%20Mars2D%20Additional%20Terms-blue)](./LICENSE)

- **Community Free Edition**: based on **Apache License 2.0** with the *Mars2D Free Edition Additional Terms*. Free for learning, development, and commercial projects, but you **must retain** the Mars2D logo around the page and the copyright notice in the F12 console. You may not remove, obscure, modify, or circumvent them by any technical means.
- **Commercial License**: licensed per SDK major version. Removes the page logo, replaces the F12 console notice with your organization name, and includes a stamped license, dedicated technical support, and bug fixes. No limit on projects, nodes, users, or duration.

| Item | Community Free | Commercial |
| --- | --- | --- |
| Page logo | ✅ Required | ❌ Removed |
| F12 console notice | Generic copyright (required) | Your organization name |
| License fee | Free | One-time fee per major version |
| Quantity / duration limits | None | None |
| Commercial delivery / bidding | Attribution required | Stamped license provided |

📘 Full license: [`LICENSE`](./LICENSE) | [Buy a license](http://mars2d.cn/buy.html)
