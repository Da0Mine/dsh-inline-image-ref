# PROGRESS — dsh-inline-image-ref

> 插件源码仓库：本目录即 npm 包根（`D:\Plugins\dsh-inline-image-ref`），软链进 `~/.dsh/profiles/desktop`。
> 发版：`npm run release -- patch`（scripts/release.mjs，走 OIDC 由 CI 发 npm + 市场条目）。

## 恢复块

- **目标**：DSH 输入框把图片/长文本当「文件引用」处理（`@路径` 胶囊 + 悬停预览），并把已发消息里的裸 `@路径` 装饰成胶囊、超 5 行折叠。
- **当前阶段**：功能完整，1.0.14 已发布（npm 元数据上线，tarball 尚在 CDN 传播）。
- **已完成（本轮）**：Ctrl+Shift+V 强制把粘贴文本折成 `.md` 文件（不管字数）；回归 97/97、宿主 14/14、包自检 19/19。
- **下一步**：复核 `npm view` + `npm install dsh-inline-image-ref@1.0.14` 是否已可用（此前 tarball 返回 404，属 CDN 传播）；再等用户重启 DSH 后实测热键。
- **决策**：热键实现用「keydown 武装 1.2s 窗口 + paste 消费一次」——paste 事件不带修饰键，只能靠键盘事件提前武装；命中时优先于字数阈值与 `@路径` 还原逻辑。
- **未决风险**：若宿主在更早阶段拦掉 Ctrl+Shift+V 的 paste 事件，热键将不生效（届时需加 `beforeinput` 兜底）。
- **关键文件**：`client.js`（全部逻辑）、`scripts/release.mjs`（发版）、`tests/inline-image/run.cjs`（客户端回归）、`tests/host-route.test.cjs`、`_publish-smoke.mjs`。
- **验证**：`node tests/inline-image/run.cjs`（97 条）、`node tests/host-route.test.cjs`（14 条）、`node _publish-smoke.mjs`（19 条）。

## 当前目标

维持「图片与长文本都以文件引用进输入框」的一致体验，并让消息区渲染与输入框一致（文件名显示、胶囊对齐、长消息折叠）。

## 已完成

- 2026-12-08 跨插件协作（`dsh-appshot` 的快照）：它原本走 `conversation.createDrafts` + `input.addAttachments`（附件栏），**DOM 的 drop/paste 拦截完全碰不到** → 改为让它落盘后插 `@路径` 胶囊（图片 + `pasted-text-<ms>.md` 文本），并把「文件名→路径」写进 `dsh-inline-image/labels/v1`；本插件新增 `labelFromStorage()`：内存表取不到时现读 localStorage，悬停预览才能命中。回归 97/97。appshot 是 pnpm 实体目录（非 link），改动会被下次安装覆盖 —— 原件备份 `%TEMP%\dsh-appshot-client-0.2.3.bak.js`。

- 2026-11-26 Ctrl+Shift+V 强制折叠：keydown 武装 1.2s 窗口，paste 时优先折成 `.md`；回归 97/97。
- 2026-11-17 折叠按钮改左对齐（`align-self:flex-start`），避免右下角按钮误触；回归 93/93。
- 2026-11-17 展开后保留「收起」按钮，实现双向切换；回归 90/90。
- 2026-11-17 用户消息超 5 行自动折叠（`[class*="_userRow"]` + `[class*="_bubble"]`，不改 DOM）；回归 85/85。
- 2026-11-15 消息区胶囊改用 `baseline` + `line-height:inherit` 对齐（旧 `overflow:hidden` 会把基线变成盒子底边，偏上 6.2px）。

## 进行中

- 1.0.14 的 npm tarball 传播复核（元数据已在，`npm install` 暂时 404）。

## 下一步

执行 `npm view dsh-inline-image-ref dist-tags` 与 `npm install dsh-inline-image-ref@1.0.14 --prefix %TEMP%\v114` 确认 tarball 可用；仍 404 则等 10 分钟再试，无需重新发版。

## 坑与未决

- **第三方插件用 `createDrafts` + `addAttachments` 送内容时，事件层拦截无效**：它的图片走官方附件栏（就是“在上面那种”），只能要么改那个插件走落盘路由，要么事后把附件转引用（缺稳定的「从附件取回字节/路径」接口，未做）。
- **跨插件路径表**：`dsh-inline-image/labels/v1` 是约定键；别的插件写入后，本插件必须在取不到映射时**现读**（`labelFromStorage`），内存表不会自动同步。

- **折叠按钮与对齐**：`inline-block` + `overflow:hidden` 会把基线退化成盒子底边（偏上）；`vertical-align:middle` 会把多余高度挂在下方（偏下）。正解是 `overflow:visible` + `vertical-align:baseline` + `line-height:inherit`。
- **Ctrl+Shift+V**：`paste` 事件不带 `ctrlKey/shiftKey`，必须靠 `keydown` 提前武装并限时消费；否则无法区分普通粘贴与热键粘贴。
- **类名不可硬编码**：chat 区类名是 CSS Module 的 `<hash>_userRow` / `<hash>_bubble`，用 `[class*="_…"]` 子串匹配。
- **npm 首发热门的 tarball 滞后**：元数据与 dist-tags 先出现、tarball 后可用，属正常；不要因此重复发同版本（版本号已占用）。
- **本机 git push**：需 `git -c protocol.version=0`，且会偶发 `schannel` 断连，需重试几次。

## 关键文件

| 文件 | 作用 |
| --- | --- |
| `client.js` | 客户端全部逻辑：粘贴接管、胶囊插入、悬停预览、消息区装饰、长消息折叠、热键折叠 |
| `index.js` | 宿主半：`POST /dsh-inline-image/save` 落盘（内容寻址 + 24h TTL） |
| `scripts/release.mjs` | 一条命令发版：升版本 → tag → CI(OIDC) 发 npm → 轮询 registry → 市场条目 upsert |
| `tests/inline-image/run.cjs` | 客户端回归（97 条，需 playwright + 本机 chromium） |
| `tests/host-route.test.cjs` | 宿主路由回归（14 条） |
| `_publish-smoke.mjs` | 发布自检（19 条，纯 node，随包发布） |
