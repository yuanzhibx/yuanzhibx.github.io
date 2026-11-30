# Yuanzhibx 个人网站

Astro + TypeScript 静态网站，导航为 Home / Study / Coding / Tools / About。网站地址为 <https://yuanzhibx.github.io/>。

在 Obsidian 的 `yuanzhibx.github.io` 文件夹编辑公开文章，在 Mac 手动提交后，由 GitHub Actions 自动检查并发布。完整说明见 [Obsidian 同步发布](docs/Obsidian同步发布.md)。

## 山东省耕地土壤盐渍化时空变化可视化系统

课程项目通过 `/soil/` 提供只读地图查询。 [打开在线地图](https://yuanzhibx.github.io/soil/)

| 项目 | 说明 |
| --- | --- |
| 输入 | geoBoundaries 山东省界、CTAmap 2021 年初山东 16 市边界、WorldCover 2021 基准耕地、2015–2024 年 ECe 及 Terra/MODIS 春季观测。 |
| 输出 | 年度盐渍化图、点选网格的十年 ECe 曲线、具体等级变化筛选、春季 NDVI 图层，以及当前视野或指定地市的耕地面积占比。 |
| 技术 | 网页使用 Vue 3.5.45 和 OpenLayers 10.11.0。GeoServer 3.0.2 WMS 与 Spring Boot、MySQL 用于本地全栈版。 |
| 模块 | Python、GDAL 和 NumPy 生成地图与市级面积权重。本地服务导出年度、年际和网格历史快照，公开网页按需加载。 |
| 规则 | ECe 用于盐渍化分级，NDVI 表示春季植被绿度。放大后按约 60–74 米的耕地像元绘制边界，盐分取所属约 1 千米网格的值。曲线在缺测年份断开。选市后，缩放和平移时保留全市统计。 |
| 当前进展 | 覆盖 206,049 个含耕地网格，支持 10 年点查询、25 种有效等级组合和 16 市统计。点「定位东营示例」可以看到 2023 和 2024 年 ECe 分别为 2.010 和 1.985 dS/m。 |

市界从 Cheng、Xiao、Wang 和 Hu 发布的 CTAmap v2.0 提取，网页描边经过简化。统计时将省内基准耕地按细像元中心分配给各市，16 市合计 8,753,300.03 公顷。两份边界未重合的 156,526.92 公顷仅计入全省。 [CTAmap 数据集](https://doi.org/10.5281/zenodo.22179207) · [CC BY 4.0 许可](https://creativecommons.org/licenses/by/4.0/)

GitHub Pages 部署的 `public/soil/` 采用静态发布方式。实时 WMS 接入需要单独部署的公共 HTTPS GeoServer。更新快照时，先在课程项目重新执行 `npm run build:pages`，再同步发布包。 [GitHub Pages 静态托管说明](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)

## 本地开发

需要 Node.js 22.12.0 或更高版本。

```bash
npm ci
npm run dev
```

## 从 Obsidian 提交

本地 `.obsidian-publish.json` 指定内容源，不放入公开仓库：

```json
{ "contentDirectory": "/你的笔记库/Yuanzhibx/yuanzhibx.github.io" }
```

```bash
npm run sync -- --dry-run
npm run publish
```

提交脚本保留远端历史，不强制推送；只上传已发布文章及其引用附件。直接从 Git 编辑本仓库时，请保持 `content/` 中只有愿意公开的内容。公开仓库中的历史文件无法通过设置 `draft: true` 撤回。

## 检查

```bash
npm run test:publishing
npm run build
npx playwright install chromium
npm test
```

浏览器验收在 `.verification/` 中建立隔离项目，不将测试文章加入正式内容。Actions 检查成功后部署正式 `dist/`，不会将源码和 Markdown 当作网站静态文件提供。
