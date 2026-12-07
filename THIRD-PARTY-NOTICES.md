# 第三方开源组件声明

本项目使用了第三方开源软件。以下列出主要直接依赖及其在 `package-lock.json` 中标注的许可证；完整依赖树（包含传递依赖）及锁定版本请以 [`package.json`](./package.json) 和 [`package-lock.json`](./package-lock.json) 为准。各组件仍受其各自许可证约束，重新分发时请一并保留相应版权、许可证及 NOTICE 文件（如有）。

| 组件 | 用途 | 许可证 |
| --- | --- | --- |
| [Next.js](https://github.com/vercel/next.js) | Web 框架 | MIT |
| [React](https://github.com/facebook/react) | UI 库 | MIT |
| [CesiumJS / @cesium/engine](https://github.com/CesiumGS/cesium) | 3D 地球与地理空间可视化 | Apache-2.0 |
| [MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js) | 2D 地图渲染 | BSD-3-Clause |
| [satellite.js](https://github.com/shashwatak/satellite-js) | 卫星轨道传播计算 | MIT |
| [Prisma](https://github.com/prisma/prisma) | 数据库 ORM | Apache-2.0 |
| [Tailwind CSS](https://github.com/tailwindlabs/tailwindcss) | CSS 框架 | MIT |
| [Zustand](https://github.com/pmndrs/zustand) | 状态管理 | MIT |
| [Lucide](https://github.com/lucide-icons/lucide) | 图标 | ISC |
| [Google model-viewer](https://github.com/google/model-viewer) | 3D 模型展示 | BSD-3-Clause |

上述列表是主要直接依赖的摘要，不代替每个依赖包自带的许可证文本，也不是完整的 SBOM。依赖的版本和许可证信息可能随更新变化；发布或再分发应用时，请根据实际安装/构建产物核验全部直接及传递依赖，并保留其要求的声明。

## 外部数据与服务

应用还会连接 Esri World Imagery、CelesTrak、NASA 媒体库及其他外部服务。它们提供的数据、影像、商标和服务条款不属于本项目依赖的开源软件许可证范围；请在使用或再分发相关数据/影像时，另行遵守各提供方当前适用的归属标注、许可和使用条款。

本项目自身采用 [Apache License 2.0](./LICENSE)。
