# 我的笔记

个人笔记站点，基于 [Quartz v4](https://github.com/jackyzha0/quartz) 构建。

**在线阅读：** https://qinanze.github.io/notes

笔记由我手写，AI 辅助整理与排版。发现错误欢迎提 issue 或 PR。

## 目录结构

```text
content/
├── index.md        站点首页
├── <科目>/         每门课一个目录
│   ├── 上课笔记/
│   ├── 知识点/
│   ├── 教师/
│   ├── pdf/
│   └── 图片保存/
├── 跨学科/         把不同课程按同一个问题串起来
└── 原稿/           导入、排版前的原始 Markdown
```

新增科目 = 新建同级目录 + 在 `content/index.md` 加一行。
`跨学科/` 只做链接、不改原笔记，反链由 Quartz 自动生成。
`原稿/` 只存正文；已有课程的图片与 PDF 直接复用站内文件，不重复入库。

## 写笔记约定

完整流程见 `skills/import-notes/`。常用规则：

- 正文内链用裸 wikilink（`[[某章节.pdf]]`），前提是全库文件名唯一；重名时写路径式。
- `index.md` 里的链接从 `content/` 根写起，不要用绝对 URL。
- PDF 链接写连字符形式（`2 生命的化学基础.pdf` → `2-生命的化学基础.pdf`）。
- callout 里不放表格，表格拆到框外。
- 示意图用内联 SVG 或 Mermaid，不用 ASCII 字符画。
- 化学结构：整块用 `smiles` 代码块；行内用 `$smiles=...`，不要加收尾 `$`（会被当成公式）。
- 有真实数据才画定量图，否则标明「示意，非按比例」。

## 本地开发

需要 Node.js ≥ 18.14，以及 git-lfs（PDF 与图片存在 LFS 里）。

```bash
git lfs install
git lfs pull
npm install
npx quartz build --serve   # http://localhost:8080
```

`npx tsc --noEmit` 有历史遗留的类型错误，验收以 `npx quartz build --serve` 能跑、页面正常为准。
SPA 已关闭（`enableSPA: false`），避免子路径部署时丢 `/notes` 前缀。

## 部署

推送 `master` 触发 `.github/workflows/deploy.yml`，构建后发布到 `gh-pages`。

- `.gitattributes` 里的 LFS 规则不能删。
- workflow 关闭 checkout 的 LFS，单独 `git lfs fetch` 并重试，避免瞬时错误打挂部署。
- 仓库改名或搬家时，同步 `quartz.config.ts` 的 `baseUrl` 等硬编码路径。

## 维护提示

- 本项目对 Quartz 上游有补丁（链接解码、图谱、侧栏、Mermaid/SMILES 等），升级前先看 `.workbuddy/memory/MEMORY.md`。
- 站点背景图路径写死在 `quartz/styles/custom.scss`，改文件名会导致背景丢失。

## 许可证

笔记与内容采用 [MIT + No Capture（MITNC-1.1）](https://github.com/the-shop/mitnc)，版权归 QinAnze。

站点框架 Quartz v4 仍为 MIT 许可证，其版权与许可全文见 `LICENSE-Quartz.txt`。
