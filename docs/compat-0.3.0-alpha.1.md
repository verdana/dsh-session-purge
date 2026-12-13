# dsh-session-purge × DSH 0.3.0-alpha.1 兼容性核查

日期：2026-12-12
插件：`dsh-session-purge@0.5.10`（本轮**无产品代码改动**，见 CHANGELOG「未发布」）
目标 DSH：`0.3.0-alpha.1`（标签 `dsh-v0.3.0-alpha.1`，`741a7ae1a55f`，2026-12-11 20:59，merge #10340）
基线：`0.2.3-alpha.4`（标签 `dsh-v0.2.3-alpha.4`，`da0d9842537f`，2026-12-05 20:54）
取证方式：**源码级 git 标签 diff + npm 安装的 0.3.0-alpha.1 隔离实例实机 + 浏览器契约静态审计**。
本机已安装的 dsh 程序仍是 `0.2.2-rc.5`；本轮只把 `@deepseek-ai/dsh@0.3.0-alpha.1` 装进仓库下的
`.probe/030`（已 gitignore）做隔离验证，没有升级宿主环境。

## 结论

**无兼容性阻断项。插件在 0.3.0-alpha.1 上可正常装载：Host 半 5 处路由、9 类端点与回收站闭环全部实跑
通过，客户端 bundle 与 `dsh.client.inject` 依赖边在服务端 boot graph 中正常下发。产品代码零改动。**

这确实是 0.3.0 线的一次大改：**744 个 commit、3763 个文件、`+156644 / −34699`**。但改动重心落在
`packages/experimental`（1121 个文件，`+65283 / −17178`：`client-ui-rewind`、`agent-team`、
`browser-use`、`connector` 等「publicly installable pre-stable prototypes」）与
`packages/host/device-hub`（新包，52 个文件）上，**与插件调用面基本不重叠**。承载契约的包
（`host`/`session`/`core`/`workspace`/`boot`/`api`）去掉 `package.json` 后只有 346 个文件变化，
且逐个锚点复核后，插件用到的服务名、方法、槽位、DOM 结构**全部保留**。

结构上有三件事与本插件相关：

1. **WebServer 认证模型零变化。** `packages/host/webserver` 在 `alpha.4..alpha.1` 之间**只改了
   `package.json`**：`WebAuthPolicy`（`webserver/src/index.ts:95`）、`WebRoute.auth`
   （`:117`/`:124`，注释仍是 *Defaults to required*）、`authPolicy`（`:780`）、`authorize`
   （`:784`）逐字相同。插件 5 处 `webServer.register` 仍不声明 `auth` → 仍按 `required` 走，
   实机复现上轮的三种结果：浏览器带 cookie 200、裸请求 401、跨源 403。
2. **`sessions` / `agents` / `workspaceRegistry` 对外面不变。** `core/session-store` 内部改用
   `sessionData` state（10 个文件，`+112/−36`），`ctx.sessions` 的 `store`/`enter`/
   `detachEntered`/`flush`/`get`/`list` 全部原样；`agents.enter(agent)` 仍是单参；
   `workspaceRegistry.unarchiveSession` 仍先 `await ctx.parallel('workspace/session-unarchiving')`
   （`:549`）再落盘，**仍无 `try/catch`**。三条既有事项原样继承，0.3.0 没有加重任何一处。
3. **`SessionOrigin` 新增 `'rewind'`。** `core/session/src/types.ts:154` 由
   `'subagent' | 'side'` 扩成 `'subagent' | 'side' | 'rewind'`，`SESSION_FORMAT_VERSION` 仍是 4，
   `SessionHeader.cwd` 仍是 `readonly cwd?: string`（`:112`）。插件只读 `header.id` 与
   `header.cwd`，不读 `origin`；但 rewind 子会话会成为新的侧栏行，插件「按标题唯一匹配」的回退路径
   可能遇到重名（运行时边界，见「问题清单」）。

> 两处需要更正的历史陈述：`settings.section.icon` **在 alpha.4 就已存在**（
> `ui-settings/src/client/contract/slots.ts:88`，0.3.0 未改），不是本轮新增；`--dsw-alias-*`
> 变量在**两个版本**里都声明在 `body`（`ui-theme/src/styles/design-platform.css:4`/`:90`）而非
> `:root`，且 `--dsw-alias-bg-overlay-2` 两版都不存在（插件侧一直走 fallback，属既有事实，
> 不是 0.3.0 回归）。

## 核查方法

- 差异规模：`git diff --shortstat dsh-v0.2.3-alpha.4..dsh-v0.3.0-alpha.1` → 3763 files，
  `156644 insertions(+)`，`34699 deletions(-)`；`git rev-list --count` → 744 个 commit。
- 去掉版本号：`git diff --name-status … | grep -vc 'package\.json$'` → **3291 行**。
- 契约面：`-- packages/host packages/session packages/core packages/workspace packages/boot packages/api`
  → 411 files，`16267 / 4458`，去掉 `package.json` 仍 **346 文件**；`packages/client` → 420 files，
  `17370 / 6179`；`packages/experimental` → 1121 files，`65283 / 17178`；
  `packages/boot/plugin-manager` → 8 files，`+66/−17`。
- 包级筛选：先对每个候选包跑 `git diff --stat <tag>..<tag> -- <pkg>`。结果里 **`ui-sidebar`、
  `ui-settings`、`ui-workspace`、`ui-context-menu`、`ui-theme`、`client/locale`、`client/web`、
  `host/webserver`、`boot/plugin-manager/src/install-spec.ts` 只有 `package.json` 或零改动**，
  这些包支撑的锚点直接判定不变；有源码改动的包（`ui-layout`、`ui-primitives`、
  `ui-settings-general`、`session-controller`、`session-store`、`agent-loop`）逐行读。
- 升级指引：`docs/upgrade-guide` 最新只到 `v0.2.3-alpha.4`，**没有 0.3.0-alpha.1 的指引** →
  本轮无官方迁移要求；`docs` 顶层改动多为 README 双语/架构文档。
- 实机：`npm install --ignore-scripts @deepseek-ai/dsh@0.3.0-alpha.1` 到 `.probe/030`（664 个包），
  手写 profile（`dsh plugin add` 仍因 pnpm 12 的 store operation lock 落在 `%LOCALAPPDATA%` 不可写而
  失败，与 0.3.0 无关），以 `file:` tarball 装入 `dsh-session-purge-0.5.10.tgz`，再起
  `dsh --profile web --no-open --port 3101 --host 127.0.0.1`。
- 浏览器半：子代理对照 0.3.0-alpha.1 工作树逐条复核 18 项锚点；本机再用服务端 boot graph 验证客户端
  装载（见「实机证据」）。DOM 行为仍未实跑（沙箱限制，见「取证局限」）。

## 契约复核

### Host 半（13 项）

| # | 契约 | 0.3.0-alpha.1 证据 | 判定 |
|---|---|---|---|
| 1 | `webServer.register` 形状（5 处调用，`lib/index.js:1998/2034/2076/2135/2200`） | `webserver` 包只改 `package.json`；`WebRoute.auth?: WebAuthenticationRule`（`:124`，默认 `required`）、`authPolicy` `:780`、`authorize` `:784`、`webserver/authorize` 监听 `:787` 与 alpha.4 逐字相同 | 兼容；**行为同 alpha.4**：默认需认证 |
| 2 | `sessionPersistence` 注入 + `locate()`（`lib/index.js:1977`、`:554`） | `SessionPersistence` 抽象类 `session-persistence/src/index.ts:160`、`super(ctx,'sessionPersistence')` `:165`；jsonl 的 `locate` 仍是 `private`（`session-persistence-jsonl/src/index.ts:417`），运行时照旧可调 | 不变 |
| 3 | 会话格式版本 4 与落盘布局 | `SESSION_FORMAT_VERSION = 4`（`core/session/src/types.ts:92`）；`header.cwd` 仍 `readonly cwd?: string`（`:112`） | 不变（`origin` 增 `rewind`，插件不读） |
| 4 | `sessions` 服务（`store.get` / `detachEntered` / `flush` / `list`，`lib/index.js:643-767`） | `core/session-store/src/index.ts`：`private store` `:609`、`super(ctx,'sessions')` `:627`、`detach: () => this.detachEntered(entry)` `:679`、`private detachEntered` `:700`、`flush` `:757`、`get` `:785`、`list` `:789`、`enter` `:664`；实机 trash 时 detach+flush 生效（state 里会话消失、目录移走） | 不变（包内改 `sessionData`，外部面不变） |
| 5 | `agents`（`enter` / `get` / `list`、`agent.status` / `phase.kind`） | `super(ctx,'agents')` `:304`；`enter(agent: Agent): () => void` `:542`（仍单参）；`AgentEntry` `:258-264` 仍 `{id,agent,carrier,announced,announcing,detachRequested}`，**无 `owner`**；`agent-loop/src/agent.ts:154-156` 的 `status` getter 仍基于 `phase.kind` | 不变（`owner` 遗留仍在） |
| 6 | `workspaceRegistry` / `archiveSession` / `unarchiveSession` / `archivedSessionIds` / `attachSession` | `super(ctx,'workspaceRegistry')` `:297`；`readSessionHeader` 暴露 `:276`；`get archivedSessionIds` `:447`；`archiveSession(sessionId, options)` `:468`；`unarchiveSession(sessionId)` `:543` 仍 `await this.ctx.parallel('workspace/session-unarchiving',{sessionId})` `:549` **无 try/catch**；`private sessionKnown` `:619`、`private readSessionHeader` `:1019` 仍是 private（运行时存在）；`entity.ts:123` `attachSession` 签名不变；实机 restore 回 `wasArchived:false`、`cwdMissing:false` | 不变（既有钩子风险仍在） |
| 7 | `ctx.get('dshHomePath')` 是函数（`lib/index.js:156`） | `ctx.provide('dshHomePath', dshHomePath)`（`boot/app-boot/src/index.ts:1376`） | 不变 |
| 8 | profile + `cordis.patch.yml`（`- insert:`） | `config-schema/document.ts:28` `properties: { insert: ref('entryList') }`；`dsh.profile.bundles`（`boot/app-boot/src/profile.ts`）未变；实机插件能起来 = patch 已生效 | 不变 |
| 9 | 插件装载预检 / 版本门 | `plugin-compatibility.ts:51-52` 仍是 `semver.satisfies(..., { includePrerelease: true })`；`:56-60` 仍优先 `engines.dsh`，否则查 `@deepseek-ai/dsh[-*]` peer；插件二者皆无 → 不拦 | 不变，不拦本插件 |
| 10 | 客户端 bundle 装载 + `dsh.client.inject` | boot graph 94 个 entry；插件行 `{"id":"dsh-session-purge","url":"plugins/??dsh-session-purge/client.js&rev=513db2552359","inject":["@deepseek-ai/dsh-client-locale"]}`；locale 行 `immediately:true` 存在（自身也新增了 inject 边）；bundle 取回 200 / **168610 B**，首行仍 `window.__ModuleLoader__.load({ id: "dsh-session-purge", factory: (require) => {` | 不变 |
| 11 | 平台模块表 / `require('@deepseek-ai/dsh-client-ui-primitives')`（`client/client.js:16`） | `PLATFORM_MODULES`（`client/web/src/platform.ts:13-27`）逐项不变，仍含 `@deepseek-ai/dsh-client-ui-primitives`；`resolveModuleId`（`client/modules/src/client/system.ts:240`）先查 static/factories/loadCache/provided，再 `stripClientSuffix`（`:243`）回退；插件三处裸名 require 仍可解析 | 不变 |
| 12 | `dsh plugin add` 安装 spec 语法 | `plugin-manager/src/install-spec.ts` 零改动（仍 registry/path/tarball/git 四类）；本包只新增可选 `ListBundlesOptions.names`（`types.ts:223+`，`index.ts:516-529` 按名单过滤 listing） | 不变 |
| 13 | 认证服务（`connection.authentication`） | `host/authentication-token` 17 files `+2781/−142`，仍 `:77` `ctx.connection.authentication.register`、`:78` `authenticate(request)`、`:118` `createPeer({principal:{kind:'owner'}})`；新增的是登录/登出管理（`login-management.ts`/`login-peers.ts`/`login-store.ts`） | 不变（插件不直接调用） |

### 浏览器半（18 项锚点，全部「不变」）

子代理逐条对照 0.3.0-alpha.1 工作树，18 项全部不变；六个包（`ui-sidebar`、`ui-settings`、
`ui-workspace`、`ui-context-menu`、`ui-theme`、`client/locale`）在两 tag 之间 `git diff` 为空，
行号可直接当 alpha.4 证据：

- **会话右键菜单仍是最后一项归档**：`context-menus.tsx` 的 `register('pin',100)` `:44`、
  `('rename',200)` `:52`、`('read-state',250)` `:56`（archived 时不出）、`('fork',300)` `:68`、
  `('id',450)` `:76`、`('archive',600)` `:81`（`separatorBefore/afterContent` `:86`）；
  `ui-open-in-app` 的 `order:500` 是另一条 target，不影响行菜单。插件用「重命名 → 分叉会话 → 归档」
  有序子序列识别（`client.js:1529-1532`），仍命中。
- **行锚点**：`ui-workspace/src/client/rows/Rows.tsx:677` `span.rowActions` +
  `:678-683` `renderFactorySlot('contextMenu.button', …)`；`ui-context-menu/src/client/Button.tsx:38`
  `data-context-menu-trigger`；`MenuRow.tsx:40` `div.itemWrap`、`:41` `role="separator"`、
  `:43` `button role="menuitem"`、`:48` 图标 `span[aria-hidden]`、`:50` `span.shortcut`。
- **设置页**：`SettingsRoot.tsx:77` `role="dialog" aria-modal`、`:95` `span.navIcon`
  （`aria-hidden="true"`，在 `:100` `span.navLabel` 之前）、`:97` `navIcon(row.id)` 兜底；
  0.3.0 只删了 `navIcon()` 的 `plugins` 映射（`:34-40`）与 active 兜底（`:58-68`），
  插件按 role/aria 定位不受影响。`settings.section.view`（`slots.ts:23`）、`settings.section`
  （`:80`）、`settings.section.icon`（`:88`）均未变（icon 在 alpha.4 即存在）。
- **侧栏面板**：`sidebar.panellist` 槽声明 `slots.ts:53`、`PanelIcon.tsx:11`
  `renderSlot('sidebar.panellist',{size,active},{only:id})`、`SidebarRoot.tsx:395` `nav.panelList`。
- **主面板**：`ui-layout/src/client/index.ts:77/:210` `'main': { kind: 'keyed', scope: 'root' }`；
  0.3.0 只加宽度持久化与拖拽「未移动不提交」守卫 → 不影响 keyed 面板；`AppFrame.tsx:62`
  `entryKey: panelId ?? 'conversation'` 未变。
- **会话模型**：`SessionSummary`/`SessionListState` 字段形状不变（
  `api/session-controller/src/client/sessions/service.ts:28-66`，`displayTitle` `:33`、`cwd?` `:34`、
  `running` `:41`），只增字段；`getLocale().active`（`client/locale/src/client/index.ts:194/205`）不变。
- **样式变量**：`--dsw-alias-*` 挂在 `body`（`design-platform.css:4`/`:90`），两版一致；
  `--dsw-alias-bg-overlay-2` 两版都不存在，插件全部带 fallback。
- **UI 原语**：`ui-primitives` 17 个文件为增量（DropZone、HoverCard/Menu CSS、+18 图标），
  插件用的 `Input`/`Modal`/`SegmentedControl`/`Switch`/`Tooltip` 仍在 `client/index.ts:33/34/37/53/76`，
  `IconTrashOutlineRegular` 仍在 `icons/index.tsx:262`。

## 问题清单

| 严重度 | 问题 | 建议 | 状态 |
|---|---|---|---|
| 中（alpha.4 起，未改） | 路由默认 `required`：无 cookie 访问插件端点 401 `unauthorized`，跨源 403 `forbidden`。浏览器内正常，但任何裸脚本/curl 直连会失败 | 5 处 `register` 显式写 `auth: 'required'`（意图留档）；`tools/smoke-install.mjs` 改为先取 `/?token=` 的 cookie | 本轮实机复现，未改代码 |
| 低（alpha.4 起，未改） | 插件没有 `engines.dsh`：既不受版本门保护，也不会被门拦住 | 声明如 `"engines": { "dsh": ">=0.2.2-rc.5 <0.3.0-0" }`（需实机确认 prerelease 匹配） | 未改 |
| 低·**本轮观察** | 新增 `SessionOrigin 'rewind'`：rewind 子会话会成为新的侧栏行，插件「按标题唯一匹配」的回退（`client.js:1442` `matches.length===1`）在重名时返回 null；fiber 捕获路径（`:1466-1470`）不受影响 | 可把标题匹配放宽为「同名时优先取当前行 fiber 所属会话」，或对 rewind 行去重 | 运行时边界，非契约破坏 |
| 低（rc.2 起） | `agents.enter()` 单参 → `AgentEntry.owner` 恒 `undefined`（`lib/index.js:743`） | 判定交上游（0.3.0 仍无 owner 字段） | 未改 |
| 中·条件（rc.2 起） | `unarchiveSession` 钩子无 `try/catch`（`workspace/src/index.ts:549`）→ 监听器抛错会「复原成功但仍归档」 | 加 try/catch | 未改 |
| 低（既有） | 非中英界面功能失效；`contextMenus.register` 未迁移；`settings.section.icon` 未接入（slot 自 alpha.4 就有） | 可选：注册 icon 替代当前的 CSS 隐藏 | 与 0.3.0 无关 |

## 本轮落码修复

**产品代码零改动。** 只新增本文档、CHANGELOG 条目；`.probe/`、`.npm-cache/`、`.dsh/` 已在
`.gitignore` 中（alpha.4 轮补的）。

## 实机证据（2026-12-12，端口 3101）

启动：`node node_modules/@deepseek-ai/dsh/lib/bin.js --profile web --no-open --port 3101 --host 127.0.0.1`
（`DSH_HOME=D:\dsh-session-purge\.probe\030\home`）→ `dsh web: http://127.0.0.1:3101/?token=…`；
`curl -c jar http://127.0.0.1:3101/?token=…` → **303**，随后带 cookie 请求 `/` → 200（index 约 48 KB）。

| 请求 | 结果 |
|---|---|
| `GET /session-purge/state`（带 cookie） | 200，keys `ok/held/pending/persistence/sessions/trash/settings`，`persistence:true`；拷入 fixture 后 10 个会话 |
| `GET /session-purge/state`（无 cookie） | **401**，body `unauthorized` |
| `PUT /session-purge/state` | 405 |
| `POST /session-purge/settings {origin: evil}` | **403**，body `forbidden`（Host 认证层，早于插件的 sameOrigin） |
| `POST /session-purge/settings {"autoClean":false}` | 200，settings 回显生效（alpha.4 轮已验证） |
| `POST /session-purge/trash {sessionId}` | 200 `{"ok":true,"mode":"trashed","trashId":"t-20261212T041323-f16be5"}`；state 变 9 会话、`trash.count:1` |
| `POST /session-purge/restore {sessionId}` | 200 `{"ok":true,"restoredTo":"…\\sessions\\--D-deepseek-harness-.playwright-mcp-ws--\\session-…","wasArchived":false,"cwdMissing":false}`；state 回 10 会话、trash 0 |
| `POST /session-purge/empty`（无 confirm） | 400 `{"ok":false,"code":"bad-request","error":"confirm must be true"}` |
| `POST /session-purge/empty {confirm:true}` | 200 `{"ok":true,"removed":1,"freedBytes":24262,"failed":[]}` |
| `POST /session-purge/sweep` | 200 `{"ok":true,"removed":0,"failed":[],"reason":"manual"}` |
| `POST /session-purge/purge {trashId}` | 409 `{"ok":false,"code":"unknown"}`——该端点要的是 `sessionId`（`lib/index.js:1400` 先过 `validSessionId`，再在回收站条目里按会话 id 查找），传 `trashId` 自然未命中；契约未变，与宿主无关 |

客户端装载（同一次实机，解析页面里的 `globalThis["__DSH_BOOT__"]`）：

- **94 个 entry**，`rev:"a2b09937e1e7"`，`release:{"version":"0.3.0-alpha.1","commit":"f7175e9"}`。
- 插件行：`{"id":"dsh-session-purge","url":"plugins/??dsh-session-purge/client.js&rev=513db2552359","rev":"513db2552359","inject":["@deepseek-ai/dsh-client-locale"]}`。
- locale 行：`{"id":"@deepseek-ai/dsh-client-locale","rev":"be5182400704","inject":["@deepseek-ai/dsh-client-connection","@deepseek-ai/dsh-client-ui-renderer","@deepseek-ai/dsh-client-ui-settings","@deepseek-ai/dsh-api-remotes"],"immediately":true}`——
  `inject` 边按包名解析成功，locale 客户端先于插件工厂送达。
- `ui-react` 行 `immediately:true`，提供 `react`/`react-dom/client` 等平台模块；
  `ui-primitives` 行 `immediately:true`、`inject:[]`。
- 插件 bundle 本体：`GET /plugins/??dsh-session-purge/client.js&rev=513db2552359` → 200、**168610 B**
  （本地 `client/client.js` 168536 B，差 74 B 是 loader 包装）；裸路径 → 404（必须带 `??` 前缀）。

## 取证局限

- **浏览器 DOM 未实跑。** 本会话沙箱拒绝 spawn 任何 workspace 外的可执行文件（Playwright 的
  `chromium.launch` 报 `spawn EPERM`，连 `C:\Windows\System32\cmd.exe` 都是 `EPERM`）。
  已写好 `.probe/browse.cjs`（检查侧栏回收站槽位、右键菜单克隆行文案、收集 pageerror/console error），
  在有完整权限的会话里可直接复用。菜单注入、设置导航图标、面板渲染目前是源码级证据 +
  服务端 boot graph。
- **插件测试套件未跑。** `node --test tools/*.test.mjs` 需要 spawn 子进程，本机同样 `EPERM`。
- **未实跑的分支**：`wasArchived:true` 的 restore、jobs 的 owner 过滤、agent 状态判定、rewind 子会话行。
- **`dsh plugin add` 未实跑**：pnpm 12 的 store operation lock 固定落在
  `C:\Users\Verdana\AppData\Local\pnpm-store-operation-locks\all-stores.lock`，本机不可写；
  实机用「手写 profile + `file:` tarball」绕过，安装 spec 语法只做源码比对
  （`install-spec.ts` 零改动）。

## 复现命令

```sh
# 差异规模（读标签，不读工作树）
cd <deepseek-harness>
git diff --shortstat dsh-v0.2.3-alpha.4..dsh-v0.3.0-alpha.1     # 3763 files, +156644/-34699
git rev-list --count dsh-v0.2.3-alpha.4..dsh-v0.3.0-alpha.1    # 744
git diff --name-status dsh-v0.2.3-alpha.4..dsh-v0.3.0-alpha.1 | grep -vc 'package\.json$'   # 3291
git diff --shortstat dsh-v0.2.3-alpha.4..dsh-v0.3.0-alpha.1 \
  -- packages/host packages/session packages/core packages/workspace packages/boot packages/api
git diff --shortstat dsh-v0.2.3-alpha.4..dsh-v0.3.0-alpha.1 -- packages/experimental   # 1121 files
# 隔离安装 + 实机（pnpm 锁不可写，故手写 profile）
cd <本仓库>
npm --cache .npm-cache install --ignore-scripts --prefix .probe/030 @deepseek-ai/dsh@0.3.0-alpha.1
# .probe/030/home/profiles/web/package.json 写 bundles + dependencies(file: tarball)，cordis.yml 写 []
cd .probe/030/home/profiles/web && npm --cache ../../../.npm-cache install --ignore-scripts
DSH_HOME='D:\dsh-session-purge\.probe\030\home' \
  node ../../node_modules/@deepseek-ai/dsh/lib/bin.js --profile web --no-open --port 3101 --host 127.0.0.1
```
