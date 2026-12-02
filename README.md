<h1 align="center">ACCESS Explorer</h1>

<p align="center"><b>Next.js explorer for the ACCESS causal event graph benchmark, powered by Cytocausal.</b></p>

<p align="center">基于 Cytocausal 与 Next.js 构建的 ACCESS 因果事件图基准浏览器。</p>

<p align="center">
  <a href="https://access.songhai.site">Live / 在线访问</a> ·
  <a href="https://github.com/SonghaiFan/access/issues">Issues</a> ·
  <a href="https://github.com/SonghaiFan/cytocausal">Cytocausal</a> ·
  <a href="https://arxiv.org/abs/2502.08148">Paper / 论文</a>
</p>

Standalone Next.js application exploring the [ACCESS benchmark](https://arxiv.org/abs/2502.08148) causal event graph (725 abstract events, 1,494 causal links) using versioned `@cytocausal/*` release tarballs. Try the explorer directly at [access.songhai.site](https://access.songhai.site).

独立部署的 Next.js 应用，基于版本化 `@cytocausal/*` 发布包探索 [ACCESS 基准](https://arxiv.org/abs/2502.08148) 因果事件图（725 个抽象事件、1,494 条因果连线）。在线使用请访问 [access.songhai.site](https://access.songhai.site)。

## Quick Start / 本地运行

Prerequisites: Node.js `>=22.18` and npm. The `@cytocausal/*` dependencies are pinned to public GitHub Release tarballs (`v0.1.0-alpha.1`), so no local `cytocausal` checkout is needed.

前置环境：Node.js `>=22.18` 与 npm。`@cytocausal/*` 依赖直接固定指向公开的 GitHub Release tarball（`v0.1.0-alpha.1`），无需本地检出 `cytocausal` 仓库。

```bash
git clone https://github.com/SonghaiFan/access.git
cd access
npm ci
npm run dev
```

Open `http://localhost:3101`.

打开 `http://localhost:3101`。

Optional environment variables (no `.env` file required by default):

可选环境变量（默认无需创建 `.env`）：

- `NEXT_PUBLIC_DOCS_URL` — Overrides the default Cytocausal docs link (`https://cytocausal.songhai.site`).<br>`NEXT_PUBLIC_DOCS_URL`：覆盖默认的 Cytocausal 文档链接（`https://cytocausal.songhai.site`）。
- `CYTOCAUSAL_EXPLORER` — Local path to the original Causal Explorer source when running `npm run import-data`.<br>`CYTOCAUSAL_EXPLORER`：运行 `npm run import-data` 重新生成数据时指定的原项目本地路径。

## Architecture & Structure / 技术栈与目录结构

**Tech Stack / 技术栈**: Next.js 16, React 19, TypeScript 5, Tailwind CSS 4, Cytoscape.js 3.31, `@cytocausal/{core,cytoscape,react}`, Playwright.

| Path / 路径 | Description / 说明 |
| --- | --- |
| [`src/app/`](src/app/) | Next.js App Router entrypoints and layout<br>Next.js App Router 路由入口与页面布局 |
| [`src/components/`](src/components/) | Explorer UI components composing `@cytocausal/react`<br>基于 `@cytocausal/react` 组装的浏览器界面组件 |
| [`src/graph-style.ts`](src/graph-style.ts) | Cytoscape graph styling configuration for the ACCESS network<br>ACCESS 因果图的 Cytoscape 样式配置 |
| [`public/dataset.json`](public/dataset.json) | Pre-generated ACCESS causal event graph dataset<br>预生成的 ACCESS 因果事件图数据集 |
| [`scripts/import-data.ts`](scripts/import-data.ts) & [`e2e/`](e2e/) | Dataset import script and Playwright browser tests<br>数据导入脚本与 Playwright 端到端测试 |

## Development & Testing / 开发与测试

| Command / 命令 | Purpose / 用途 |
| --- | --- |
| `npm run dev` | Start Next.js dev server on `http://localhost:3101`<br>在 `http://localhost:3101` 启动开发服务器 |
| `npm run typecheck` | Run TypeScript type check (`tsc --noEmit`)<br>运行 TypeScript 类型检查（`tsc --noEmit`） |
| `npm run build` | Build production app (`next build`)<br>生成生产构建（`next build`） |
| `npm run check` | Run `typecheck` and `build`<br>依次执行 `typecheck` 与 `build` |
| `npm run test:e2e` | Run Playwright tests against production build (build first; requires Chrome)<br>基于生产构建运行 Playwright 测试（需先构建并安装 Chrome） |
| `npm run import-data` | Regenerate `public/dataset.json` (requires `CYTOCAUSAL_EXPLORER`)<br>重新生成 `public/dataset.json`（需设置 `CYTOCAUSAL_EXPLORER`） |

## Contributing / 参与贡献

1. Fork this repository and create a branch from `main`.<br>Fork 本仓库并从 `main` 切出新分支。
2. Run `npm run check` (and `npm run test:e2e` with Chrome installed) to verify changes locally.<br>本地运行 `npm run check`（如有 Chrome，再运行 `npm run test:e2e`）完成校验。
3. Open a pull request describing the change and test results.<br>提交 Pull Request，说明改动内容与测试结果。

## License / 许可证

Code and documentation are licensed under [MIT](LICENSE). The dataset in `public/dataset.json` is built on GLUCOSE and limited to non-commercial use; see [`DATA.md`](DATA.md).

代码与文档采用 [MIT](LICENSE) 许可证。`public/dataset.json` 中的数据基于 GLUCOSE 构建，仅限非商业用途，详见 [`DATA.md`](DATA.md)。

---

<!-- series-footer:start -->

<p align="center">
<a href="https://github.com/SonghaiFan/narrative-graph"><picture data-monochrome="ttng"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/ttng-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/ttng.png" width="32" height="32" alt="ttng" title="ttng" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/cytocausal"><picture data-monochrome="cytocausal"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/cytocausal-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/cytocausal.png" width="32" height="32" alt="cytocausal" title="cytocausal" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/aethel"><picture data-monochrome="aethel"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/aethel-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/aethel.png" width="32" height="32" alt="Aethel" title="Aethel" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/visdelta"><picture data-monochrome="visdelta"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/visdelta-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/visdelta.png" width="32" height="32" alt="VisDelta" title="VisDelta" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/syuze"><picture data-monochrome="syuze"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/syuze-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/syuze.png" width="32" height="32" alt="syuze" title="syuze" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/news-metro"><picture data-monochrome="news-metro"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/news-metro-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/news-metro.png" width="32" height="32" alt="News Metro" title="News Metro" /></picture></a>
</p>

<p align="center"><a href="https://github.com/SonghaiFan/access">Access</a> · <a href="https://github.com/SonghaiFan/perspectiva">Perspectiva</a></p>

<p align="center"><sub>Frank series · Made by <a href="https://github.com/SonghaiFan">Songhai Fan</a></sub></p>

<!-- series-footer:end -->
