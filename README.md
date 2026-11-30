<h1 align="center">ACCESS Explorer</h1>

<p align="center"><b>Explore the causal event graph from the ACCESS benchmark.</b></p>

<p align="center">探索来自 ACCESS 基准的日常事件因果图。</p>

<p align="center">
  <a href="https://access.songhai.site">Live app / 在线应用</a> ·
  <a href="https://arxiv.org/abs/2502.08148">ACCESS paper / 论文</a> ·
  <a href="https://github.com/SonghaiFan/cytocausal">Cytocausal</a>
</p>

Explores the causal graph from the [ACCESS benchmark](https://arxiv.org/abs/2502.08148), which links abstract events in everyday life. Search nodes and sentences, trace what causes each node and what it leads to, compare two nodes, and isolate the network's feedback loops.

探索来自 [ACCESS 基准](https://arxiv.org/abs/2502.08148) 的因果图，该基准将日常生活中的抽象事件联系起来。你可以搜索节点与句子，追溯每个节点的原因和结果，比较两个节点，并提取网络中的反馈回路。

This independent application uses the versioned [Cytocausal library](https://github.com/SonghaiFan/cytocausal) as installed dependencies:

这是一个独立应用，直接以版本化依赖的方式使用 [Cytocausal 库](https://github.com/SonghaiFan/cytocausal)：

```sh
npm ci
npm run dev
```

Open `http://localhost:3101`.

打开 `http://localhost:3101`。

## Data / 数据

`public/dataset.json` is the full graph, generated from the original Causal Explorer project with its node scores and feedback loops:

`public/dataset.json` 是完整的图数据，由原 Causal Explorer 项目连同节点评分与反馈回路一起生成：

```sh
CYTOCAUSAL_EXPLORER=/path/to/causal_explorer npm run import-data
```

The data is built on GLUCOSE and limited to non-commercial use. See [DATA.md](DATA.md).

数据基于 GLUCOSE 构建，仅限非商业用途。详见 [DATA.md](DATA.md)。

## Tests / 测试

`npm run test:e2e` runs the browser tests against a production build, so run `npm run build` first. They need Chrome installed.

`npm run test:e2e` 会基于生产构建运行浏览器测试，因此请先执行 `npm run build`。测试需要本机安装 Chrome。

## Library dependency / 依赖库

The three `@cytocausal/*` packages are pinned to the public Cytocausal `v0.1.0-alpha.1` GitHub Release tarballs. The lockfile records their integrity and overrides keep transitive Cytocausal dependencies on the same release. No sibling checkout, workspace link, or copied library source is needed. These packages are not yet published on npm.

三个 `@cytocausal/*` 包均固定指向公开的 Cytocausal `v0.1.0-alpha.1` GitHub Release tarball。lockfile 记录了它们的完整性校验，overrides 确保传递依赖也保持在同一版本，不需要同级目录检出、workspace 链接或复制库源码。这些包尚未发布到 npm。

## Deployment / 部署

Production: https://access.songhai.site

线上地址：https://access.songhai.site

Vercel builds this repository from its root with Node 22, `npm ci`, and `npm run build`. The documentation link defaults to https://cytocausal.songhai.site; `NEXT_PUBLIC_DOCS_URL` can override it.

Vercel 在仓库根目录使用 Node 22、`npm ci` 和 `npm run build` 进行构建。文档链接默认指向 https://cytocausal.songhai.site，可通过 `NEXT_PUBLIC_DOCS_URL` 覆盖。

## History / 历史

Extracted with `git subtree split` from `SonghaiFan/cytocausal` at `e3c8c8fbef81a8a3c40dff539c02c8cccef9abf4`, preserving this application's commit history, data and browser tests.

通过 `git subtree split` 从 `SonghaiFan/cytocausal` 的 `e3c8c8fbef81a8a3c40dff539c02c8cccef9abf4` 提交中拆分而来，保留了该应用的提交历史、数据与浏览器测试。

---

<!-- series-footer:start -->

<p align="center">
<a href="https://github.com/SonghaiFan/narrative-graph"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/ttng.svg" width="32" height="32" alt="ttng" title="ttng" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/cytocausal"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/cytocausal.svg" width="32" height="32" alt="cytocausal" title="cytocausal" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/aethel"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/aethel.svg" width="32" height="32" alt="Aethel" title="Aethel" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/visdelta"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/visdelta.svg" width="32" height="32" alt="VisDelta" title="VisDelta" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/syuze"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/syuze.svg" width="32" height="32" alt="syuze" title="syuze" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/news-metro"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/news-metro.svg" width="32" height="32" alt="News Metro" title="News Metro" /></a>
</p>

<p align="center"><a href="https://github.com/SonghaiFan/access">Access</a> · <a href="https://github.com/SonghaiFan/perspectiva">Perspectiva</a></p>

<p align="center"><sub>Frank series · Made by <a href="https://github.com/SonghaiFan">Songhai Fan</a></sub></p>

<!-- series-footer:end -->
