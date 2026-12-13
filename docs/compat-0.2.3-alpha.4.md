# dsh-session-purge × DSH 0.2.3-alpha.4 兼容性核查

日期：2026-12-11
插件：`dsh-session-purge@0.5.10`（本轮**无产品代码改动**，见 CHANGELOG「未发布」）
目标 DSH：`0.2.3-alpha.4`（标签 `dsh-v0.2.3-alpha.4`，`da0d9842537f`，2026-12-05 20:54）
基线：`0.2.2-rc.5`（标签 `dsh-v0.2.2-rc.5`，`9c2670d3bce5`，2026-11-18 17:45）
取证方式：**源码级 diff（按 git 标签）+ npm 安装的 alpha.4 隔离实例实机 + 浏览器契约静态审计**。
本机已安装的 dsh 程序仍是 `0.2.2-rc.5`；本轮只把 `@deepseek-ai/dsh@0.2.3-alpha.4` 装进仓库下的
`.probe`（已 gitignore）做隔离验证，没有升级宿主环境。

## 结论

**无兼容性阻断项。插件在 alpha.4 上可正常装载：Host 半 5 处路由、9 类端点与回收站闭环全部实跑通过，
客户端 bundle 与 `dsh.client.inject` 依赖边在服务端 boot graph 中正常下发。产品代码零改动。**

但这**不是 rc 级小改**：`rc.5..alpha.4` 是 4235 个 commit、12029 个文件、`+709760 / −162734` 的
0.2.3 首个 alpha，承载契约的包（`packages/host` `session` `core` `workspace` `boot` `api`）
去掉 `package.json` 后仍有 **917 个文件**的真源码变化。结构上有四件事与本插件相关：

1. **WebServer 引入路由认证（行为变化，直接影响运维方式）。** 新增
   `WebAuthPolicy = 'anonymous' | 'required' | 'deny'`、`WebAuthenticationRule`，`WebRoute.auth`
   **默认 `required`**（`packages/host/webserver/src/index.ts:94-95`、`:117-125`、`authPolicy` `:780-782`）。
   插件 5 处 `webServer.register`（`lib/index.js:1998/2034/2076/2135/2200`）都没有声明 `auth`，
   因此升级后按 `required` 走：**浏览器（带 token cookie）200；裸脚本 / curl 401 `unauthorized`；
   跨源请求 403 `forbidden`**（Host 在插件的 `sameOrigin` 守卫之前就拒了，body 是纯文本而不是插件的
   `{"code":"origin"}`）。rc.5 的 `WebRoute` 没有任何 auth 字段，路由是公开的——这正是
   `tools/smoke-install.mjs` 的裸 `fetch` 在 alpha.4 下会失败的原因。
2. **新增插件版本门。** `evaluatePluginCompatibility`（`packages/boot/app-boot/src/plugin-compatibility.ts:55-73`）
   只读插件的 `engines.dsh`（优先）或 `@deepseek-ai/dsh[-*]` 的 `peerDependencies`，不满足就跳过该 bundle，
   并提示用 `dsh plugin allow-version` 做精确豁免。本插件两者都没写，**不会被拦**；
   代价是未来破坏性版本也不会被拦住（见「问题清单」）。
3. **`sessions` 服务拆到新包 `packages/core/session-store`。** 原 `core/session/src/index.ts` 减了 1440 行。
   `ctx.sessions` 的服务名与 `store` / `detachEntered` / `flush` / `get` / `list` 语义不变
   （`session-store/src/index.ts` 的 `:594` / `:642` / `:735` / `:763` / `:767`，`private` 只在编译期）。
4. **`WebServer` 的认证拆成 `packages/host/authentication-token`**（BrowserAuth cookie、`/connect`、
   socket claims 都迁进去了），由 web bundle 装配 `webserver/authorize` 监听。

三处既有事项原样继承，alpha.4 没有加重任何一处（详见 rc.3 文档「问题清单」）：

1. `agents.enter()` 只收一个参数，回滚分支读到的 `AgentEntry.owner` 恒 `undefined`（低）。
2. `unarchiveSession` 的 `workspace/session-unarchiving` 钩子无 `try/catch`（中·条件）。
3. 非中英界面功能失效；`contextMenus.register` / `settings.section.icon` 迁移未做（既有）。

> 另外观察到一件**与插件无关但影响升级决策**的事：本机真实 profile（`~\.dsh\profiles\web`）里的
> `dsh-better-display@0.4.1` 与 `dsh-ops@0.5.7` 都声明了 `engines.dsh`，且范围都排除 0.2.3-alpha.4，
> 升级后会被上面的版本门**跳过**（需要更新插件或 `allow-version` 豁免）。本插件不声明 `engines.dsh`，
> 所以不受这条影响。

## 核查方法

- 差异规模：`git diff --shortstat dsh-v0.2.2-rc.5..dsh-v0.2.3-alpha.4` → 12029 files，
  `709760 insertions(+)`，`162734 deletions(-)`；`git rev-list --count` → 4235 个 commit。
- 去掉版本号：`git diff --name-status … | grep -vc 'package\.json$'` → **11534 行**（不是 rc 轮的 53 行）。
- 契约面：`-- packages/host packages/session packages/core packages/workspace packages/boot packages/api`
  → 981 files，`54874 / 15770`，去掉 `package.json` 仍 **917 文件**。`packages/client` → 2275 files，
  `82961 / 26274`。因此本轮不能再靠「契约包只有版本号」举证，必须逐锚点复核（下表）。
- 结构变化定位：`core/session/src/index.ts +20/−1440` 是拆包；新增 `core/session-store`、
  `host/authentication-token`；`client/ui-primitives` 由 `src/` 迁到 `src/client/`；
  `boot/plugin-manager` 新增 `catalog.ts` / `grammar.ts` / `plugin-reference.ts` / `error.ts`
  （其中 `install-spec.ts` **零改动**，`dsh plugin add` 的安装 spec 语法不变）。
- 升级指引：`docs/upgrade-guide/v0.2.2-rc.2/connection-page-peer/guide.md`（Token Provider and route
  admission migration）描述的正是第 1 条变化。注意该指引目录名误导：文件与代码都出自
  commit `71753fdf91`（2026-11-12，`refactor(connection): add connection auth provider`），
  **rc.5 标签下不存在**（`git cat-file` → NO），属于 0.2.3 线。
- 实机：`npm install --ignore-scripts @deepseek-ai/dsh@0.2.3-alpha.4` 到 `.probe`（652 个包），
  手写 profile（`dsh plugin add` 在本机沙箱里因 pnpm 12 的 store operation lock 落在
  `%LOCALAPPDATA%\pnpm-store-operation-locks\all-stores.lock` 不可写而失败，与 alpha.4 无关），
  以 `file:` tarball 装入 `dsh-session-purge-0.5.10.tgz`，再起
  `dsh --profile web --no-open --port 3100 --host 127.0.0.1`。
- 浏览器半：子代理对照 alpha.4 工作树逐条复核 18 项锚点；本机再用服务端 boot graph 验证客户端装载
  （见「实机证据」）。DOM 行为仍未实跑（沙箱限制，见「取证局限」）。

## 契约复核

### Host 半（12 项）

| # | 契约 | alpha.4 证据 | 判定 |
|---|---|---|---|
| 1 | `webServer.register` 形状（5 处调用，`lib/index.js:1998/2034/2076/2135/2200`） | `WebRoute` 增 `auth?: WebAuthenticationRule`（默认 `required`）与 handler 的 `peer?` 尾参（`webserver/src/index.ts:117-125`）；插件不传 `auth` 仍合法 | 兼容；**行为变化**：默认需认证 |
| 2 | `sessionPersistence` 注入 + `locate()`（`lib/index.js:1977`、`:554`） | 抽象类方法 `create/open/flush/stat/list`（`session-persistence/src/index.ts:160+`）；jsonl 的 `locate` 仍是 `private`（`session-persistence-jsonl/src/index.ts:417`，rc.5 为 `:345`），运行时照旧可调；`SessionPersistenceSnapshot` 新增 `location?`。实机 `persistence:true`，trash/restore 均走通 | 不变 |
| 3 | 会话格式版本 4 与落盘布局 | `SESSION_FORMAT_VERSION = 4`（`core/session/src/types.ts:92`）；`format.ts:43` 仍是 `.jsonl.zstd` / `.jsonl` | 不变 |
| 4 | `sessions` 服务（`store.get` / `detachEntered` / `flush` / `list`，`lib/index.js:643-767`） | 迁到 `core/session-store`：`super(ctx,'sessions')` `session-store/src/index.ts:612`、`store` `:594`、`enter` `:642`、`flush` `:735`、`get` `:763`、`list` `:767`、`detachEntered` `:678`；实机 trash 时 `detachEntered`+`flush` 生效（state 里会话消失、目录移走） | 不变（包名变化，`ctx.sessions` 不变） |
| 5 | `agents`（`enter` / `get` / `list`、`agent.status` / `phase.kind`、`scope.dispose`） | `AgentRegistry` `enter(agent)` `:543` 仍单参；`get` `:649`、`list` `:657`；`agent-loop/src/agent.ts:155` 的 `status` getter 仍基于 `phase.kind`；`scope.dispose()` `core/scope/src/index.ts:111` | 不变（`owner` 遗留仍在） |
| 6 | `workspaceRegistry` / `archiveSession` / `unarchiveSession` / `archivedSessionIds` / `attachSession` | `workspace/src/index.ts:395/447/468/543` 签名不变；`entity.ts:123` `attachSession(sessionId)` 不变；实机 restore 回 `wasArchived:false`、`cwdMissing:false` | 不变 |
| 7 | `ctx.get('dshHomePath')` 是函数（`lib/index.js:156`） | `plugin.index.ts` 仍 `ctx.provide('dshHomePath', dshHomePath)`（`boot/app-boot/src/index.ts:1376`）；实机 trash/restore 落到 `<DSH_HOME>/session-purge/` 与 `sessions/` | 不变 |
| 8 | profile + `cordis.patch.yml`（`- insert:`） | `config-schema/document.ts:28` `properties: { insert: ref('entryList') }` 未变；`dsh.profile.bundles` 仍在 `boot/app-boot/src/profile.ts:56-58`；实机插件能起来 = patch 已生效 | 不变 |
| 9 | 插件装载预检 | `plugin-compatibility.ts:55-73`：只读 `engines.dsh` / `@deepseek-ai/dsh[-*]` peerDeps；插件二者皆无 → 不拦。`bundle-platform.ts` 只在声明 `platforms` 时校验，插件未声明 | 新增机制，不拦本插件 |
| 10 | 客户端 bundle 装载 + `dsh.client.inject` | boot graph 91 个 entry；插件行 `{"id":"dsh-session-purge","url":"plugins/??dsh-session-purge/client.js&rev=0d8c3b904962","inject":["@deepseek-ai/dsh-client-locale"]}`；locale 行 `immediately:true` 存在；bundle 取回 200 / 168610 B，首行仍是 `window.__ModuleLoader__.load({ id: "dsh-session-purge", factory: (require) => {` | 不变 |
| 11 | 平台模块表 / `require('@deepseek-ai/dsh-client-ui-primitives')`（`client/client.js:16`） | `PLATFORM_MODULES` 与 rc.5 逐项相同（`client/web/src/platform.ts:17-24`），`ui-primitives` 仍在末段；它变成 `immediately` 动态包后，裸名仍按包名解析（`client/modules/src/client/manifest.ts:101-104`、`system.ts:433` 按 package 名匹配 row id） | 不变 |
| 12 | jobs `list(owner)` / `JobSnapshot.owner` | `jobs/src/index.ts:121` `abstract list(caller?: SessionId)`；`types.ts:284` `owner?: SessionId` | 不变 |

### 浏览器半（18 项锚点，摘要）

子代理逐条对照 alpha.4 工作树后：**17 项不变，1 项为纯增量变化**。

- 唯一变化 **#7**：会话右键菜单在 rename(200) 与 fork(300) 之间新增 read-state（250，
  `menu.markRead` / `menu.markUnread`，`session-actions/context-menus.tsx:56`）。插件用
  「重命名 → 分叉会话 → 归档」的**有序子序列**识别会话菜单（`client/client.js:1530-1531`），
  并以「归档会话」标签定位后紧插克隆行（`:1659`、`:1741`），归档仍是最后一项 → 仍然命中。
  只有「按绝对序号取项」的写法才会错位，插件没有这样写。
- 其余不变要点：`span.rowActions` / `contextMenu.button`（`ui-workspace/src/client/rows/Rows.tsx:677-683`）、
  `data-context-menu-trigger`（`ui-context-menu/src/client/Button.tsx:37`）、`actions.session.aria` 文案
  （`ui-workspace/src/client/locales.ts:114`）、`MenuRow` 的 `div.itemWrap`/`role="menuitem"`/图标与快捷键
  `aria-hidden`（`ui-primitives/src/client/MenuRow.tsx:40-56`）、设置页 `role="dialog"` + `span.navIcon`
  （`ui-settings-general/src/client/SettingsRoot.tsx:74/92`）、`settings.section` 标签 thunk
  （`ui-settings/src/client/contract/slots.ts:80`）、`sidebar.panellist`（`ui-sidebar/src/client/contract/slots.ts:53`）、
  `main` keyed 面板（`ui-layout/src/client/index.ts:75/206`）、工作区头部两个锚点标签与 `.headerActions`
  的 `max-width:60px`（`WorkspaceBrowser.tsx:199/1352`、`WorkspaceBrowser.module.css:140-145`）、
  `SessionSummary`/`SessionListState` 字段形状（`api/session-controller/src/client/sessions/service.ts:28-66`，
  只增字段；`origin` 放宽为枚举，但插件不读它）、`getLocale().active`（`client/locale/src/client/index.ts:77`）、
  `--dsw-alias-*` 变量仍挂 `:root`（`ui-theme/src/styles/design-platform.css:194+`）。

## 问题清单

| 严重度 | 问题 | 建议 | 状态 |
|---|---|---|---|
| 中·**本轮新增** | 路由默认 `required`：无 cookie 访问插件端点得到 401 `unauthorized`，跨源 403 `forbidden`。浏览器内正常，但 `tools/smoke-install.mjs` 的裸 `fetch` 与任何脚本直连会失败 | 5 处 `register` 显式写 `auth: 'required'`（意图留档）；smoke 改为先取 `/?token=` 的 cookie 再请求 | 未改代码，留待下一轮 |
| 低·**本轮新增** | 插件没有 `engines.dsh`：既不受版本门保护，也不会被门拦住 | 声明如 `"engines": { "dsh": ">=0.2.2-rc.5 <0.3.0-0" }`（需先实机确认 prerelease 匹配），发布前用 `dsh plugin add` 复核 | 未改 |
| 低（rc.2 起） | `agents.enter()` 单参 → `AgentEntry.owner` 恒 `undefined`（`lib/index.js:743`） | 判定交上游 | alpha.4 未改 |
| 中·条件（rc.2 起） | `unarchiveSession` 钩子无 `try/catch` → 监听器抛错会「复原成功但仍归档」 | 加 try/catch | alpha.4 未改 |
| 低（既有） | 非中英界面功能失效；`contextMenus.register` / `settings.section.icon` 迁移未做 | alpha.4 新增 `settings.section.icon` slot，可顺带接入 | 与 alpha.4 无关 |

## 本轮落码修复

**产品代码零改动。** 只新增本文档、CHANGELOG 条目，并把 `.probe/`、`.npm-cache/` 加进 `.gitignore`
（隔离安装与 npm 缓存都落在仓库内，避免下次误提交）。

## 实机证据（2026-12-11，端口 3100）

启动：`node .probe/node_modules/@deepseek-ai/dsh/lib/bin.js --profile web --no-open --port 3100 --host 127.0.0.1`
（`DSH_HOME=D:\dsh-session-purge\.probe\home`）→ `dsh web: http://127.0.0.1:3100/?token=…`；
`curl -c jar http://127.0.0.1:3100/?token=…` → **303**，随后带 cookie 请求 `/` → 200（index 48394 B）。

| 请求 | 结果 |
|---|---|
| `GET /session-purge/state`（带 cookie） | 200，keys `ok/held/pending/persistence/sessions/trash/settings`，`persistence:true`，12 个会话 |
| `GET /session-purge/state`（无 cookie） | **401**，body `unauthorized` |
| `PUT /session-purge/state` | 405 |
| `POST /session-purge/settings {origin: evil}` | **403**，body `forbidden`（Host 认证层拒绝，早于插件的 sameOrigin） |
| `POST /session-purge/settings {"autoClean":false}` | 200，回写后的 settings 六项（`autoClean:false` 生效） |
| `POST /session-purge/trash {sessionId}` | 200 `{"ok":true,"mode":"trashed","trashId":"t-20261211T102919-e20c19","name":null}` |
| `POST /session-purge/restore {sessionId}` | 200 `{"ok":true,"restoredTo":"…\\sessions\\--D-deepseek-harness-.playwright-mcp-ws--\\session-…","wasArchived":false,"cwdMissing":false}` |
| `POST /session-purge/purge {sessionId}` | 200 `{"ok":true,"trashId":"…","id":"…","freedBytes":24262}` |
| `POST /session-purge/empty {confirm:true}` | 200 `{"ok":true,"removed":1,"freedBytes":24382,"failed":[]}` |
| `POST /session-purge/sweep` | 200 `{"ok":true,"removed":0,"failed":[],"skipped":"disabled","reason":"manual"}` |
| `POST /session-purge/purge {trashId}` | 400 `{"ok":false,"code":"invalid"}`（该端点按 `sessionId`，`trashId` 本就非法，符合实现） |

客户端装载（同一次实机，解析页面里的 `globalThis["__DSH_BOOT__"]`）：

- 91 个 entry，`rev:"735079110913"`，`release:{"version":"0.2.3-alpha.4","commit":"a5c80d0"}`。
- 插件行：`{"id":"dsh-session-purge","url":"plugins/??dsh-session-purge/client.js&rev=0d8c3b904962","inject":["@deepseek-ai/dsh-client-locale"]}`。
- locale 行：`{"id":"@deepseek-ai/dsh-client-locale","url":"plugins/??@deepseek-ai/dsh-client-locale/client.js&rev=eafeb3d2cc16","immediately":true}`——
  `inject` 边按包名解析成功，locale 客户端会被先于插件工厂送达。
- 插件 bundle 本体：`GET /plugins/??dsh-session-purge/client.js&rev=…` → 200、**168610 B**（本地
  `client/client.js` 168536 B，差 74 B 是 loader 包装）；裸路径 `/plugins/dsh-session-purge/client.js` → 404（必须带 `??` 前缀）。

## 取证局限

- **浏览器 DOM 未实跑。** 本会话沙箱拒绝 spawn 任何 workspace 外的可执行文件：Playwright 的
  `chromium.launch` 报 `spawn EPERM`，连 `C:\Windows\System32\cmd.exe` 都是 `EPERM`。
  已写好 `.probe/browse.cjs`（检查侧栏回收站槽位、右键菜单克隆行文案、收集 pageerror/console error），
  在有完整权限的会话里可直接复用。菜单注入、设置导航图标、面板渲染目前只有源码级证据 +
  服务端 boot graph + `client-bin.test.mjs` 的纯函数用例。
- **未实跑的分支**：`wasArchived:true` 的 restore（需要先在 UI/Host 里归档会话）、jobs 的 owner 过滤、
  agent 状态判定。这三处只有静态证据。
- **`dsh plugin add` 未实跑**：pnpm 12 的 store operation lock 固定落在
  `C:\Users\Verdana\AppData\Local\pnpm-store-operation-locks\all-stores.lock`，本机不可写；
  设 `npm_config_store_dir` / `npm_config_cache` / `LOCALAPPDATA` 都不改变该路径。因此实机用
  「手写 profile + `file:` tarball」绕过，安装 spec 语法只做了源码比对
  （`plugin-manager/src/install-spec.ts` 在 `rc.5..alpha.4` **零改动**，仍支持 registry / path / tarball / git 四类）。

## 复现命令

```sh
# 差异规模（读标签，不读工作树）
cd <deepseek-harness>
git diff --shortstat dsh-v0.2.2-rc.5..dsh-v0.2.3-alpha.4                 # 12029 files, +709760/-162734
git rev-list --count dsh-v0.2.2-rc.5..dsh-v0.2.3-alpha.4                # 4235
git diff --name-status dsh-v0.2.2-rc.5..dsh-v0.2.3-alpha.4 | grep -vc 'package\.json$'   # 11534
git diff --shortstat dsh-v0.2.2-rc.5..dsh-v0.2.3-alpha.4 \
  -- packages/host packages/session packages/core packages/workspace packages/boot packages/api
# 隔离安装 + 实机（本机 pnpm 锁不可写，故手写 profile）
cd <本仓库>
npm --cache .npm-cache install --ignore-scripts --prefix .probe @deepseek-ai/dsh@0.2.3-alpha.4
# .probe/home/profiles/web/package.json 写 bundles + dependencies(file: tarball)，cordis.yml 写 []
cd .probe/home/profiles/web && npm --cache ../../.npm-cache install --ignore-scripts
DSH_HOME='D:\dsh-session-purge\.probe\home' \
  node ../../node_modules/@deepseek-ai/dsh/lib/bin.js --profile web --no-open --port 3100 --host 127.0.0.1
# 浏览器半（需完整权限的会话）
node .probe/browse.cjs http://127.0.0.1:3100/?token=…
```
