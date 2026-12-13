# dsh-session-purge × DSH 0.3.0-rc.1 兼容性核查

日期：2026-12-13
插件：`dsh-session-purge@0.5.10`（本轮**只有打包/冒烟两处落码**，产品运行时逻辑未改，见「本轮落码修复」）
目标 DSH：`0.3.0-rc.1`（标签 `dsh-v0.3.0-rc.1`，`bb6cdc38265d`，2026-12-12 18:18，merge #10360）
基线：`0.3.0-alpha.1`（标签 `dsh-v0.3.0-alpha.1`，`741a7ae1a55f`，2026-12-11 20:59，merge #10340）
取证方式：**源码级 git 标签 diff + 把当前工作树装进隔离的 rc.1 实例实跑 + 服务端 boot graph + 浏览器契约复核**。

## 结论

**无兼容性阻断项。插件在 0.3.0-rc.1 上可正常装载并工作：版本门接受本插件，9 类端点与回收站闭环
实跑通过，客户端 bundle 与 `dsh.client.inject` 依赖边在 boot graph 中正常下发；13 项 Host 契约与
18 项浏览器锚点全部不变。产品运行时逻辑零改动。**

rc.1 是 0.3.0 线的**收尾候选**：相对 alpha.1 累计 **693 个文件、`+3342 / −3647`、21 个 commit**。
改动集中在 `packages/experimental`（206 个文件，`+1999/−2763`，其中 `client-ui-rewind` 整体移除、
`agent-team`/`browser-use` 收缩）与 `packages/client`（103 个文件，`+611/−154`，新增
`ui-session-panel` 活动项操作槽、`ui-subagent` 行操作、`HoverCard` 重入守卫等，均为**增量**）。
真正承载契约的包（`host`/`session`/`core`/`workspace`/`boot`/`api`）共 65 个文件、`+65/−65`，
**全部是 `package.json` 的版本号**；`packages/client` 下插件依赖的六个包
（`ui-sidebar`/`ui-settings`/`ui-workspace`/`ui-context-menu`/`ui-theme`/`client-locale`）
同样只改 `package.json`。去掉所有 `package.json` 后，rc.1 只剩 **223 行**真实改动，且全部落在
vendor 依赖升级与上述新增 UI 文件里。

同时 rc.1 把 vendored 基础库升了一档（`cordis 4.2.0`、`cosmokit 1.10.0`、`schemastery 3.20.0`、
`loader 1.2.0`、`http 1.6.1` 等），但只改了各 vendored 包的 `package.json`，**没有改这些库的源码**，
对插件使用的上下文装饰、服务注册、`ctx.effect`/`ctx.provide` 语义没有影响——实机装载与端点闭环
已直接证明这一点。

> 一句话：`0.3.0-alpha.1` 那份「结构大改、契约不动」的结论在 rc.1 上继续成立，且证据更强——
> rc.1 的契约包连一行源码都没动。本插件可以按 `0.3.0-rc.1` 作为当前支持面的上界。

## 核查方法

- 差异规模：`git diff --shortstat dsh-v0.3.0-alpha.1..dsh-v0.3.0-rc.1` → 693 files，
  `3342 insertions(+)`，`3647 deletions(-)`；`git rev-list --count` → **21** 个 commit。
- 去掉版本号：`git diff --name-status … | grep -vc 'package\.json$'` → **223 行**。
- 契约面：`-- packages/host packages/session packages/core packages/workspace packages/boot packages/api`
  → **65 个文件，`+65/−65`**，逐文件确认全是 `package.json`。
- 客户端面：`packages/client` → 103 files `+611/−154`；其中插件依赖的六个包 `git diff` 为空
  （只有 `package.json`），锚点行号可直接沿用 `docs/compat-0.3.0-alpha.1.md` 并已在 rc.1 源码上复核。
- 升级指引：`docs/upgrade-guide` 仍没有 0.3.0 的条目（最新只到 `v0.2.3-alpha.4`），本轮无官方迁移要求。
- 版本门语义：`packages/boot/app-boot/src/plugin-compatibility.ts:52` 仍是
  `semver.satisfies(range, version, { includePrerelease: true })`，且 `engines.dsh` 优先于
  peerDependencies——本轮首次给插件补上 `engines.dsh`，用 rc.1 自带的 semver 做了真值表验证（见下）。
- 实机：把当前工作树以 `file:D:/dsh-session-purge` 依赖装进 `.probe/030` 的 rc.1 profile
  （pnpm lock 不可写，仍走手写 profile + npm link 的方式），起 `--port 3102` 的隔离实例；
  用 token 换 cookie 后跑 state/trash/restore/empty/sweep，并解析页面里的 `__DSH_BOOT__`。

## 契约复核

### Host 半（13 项，全部「不变」）

承载包在 `alpha.1..rc.1` 间只改 `package.json`，因此 0.3.0-alpha.1 文档中的行号在 rc.1 上仍然成立；
下表只列 rc.1 的复核入口：

| # | 契约 | rc.1 证据 | 判定 |
|---|---|---|---|
| 1 | `webServer.register` 形状（5 处调用，默认 `required`） | `host/webserver` 只改 `package.json`；`WebRoute.auth`（`:124`）注释仍是 “Defaults to required” | 不变；默认仍需认证 |
| 2 | `sessionPersistence` 注入 + `locate()` | `session-persistence` 包源码不变 | 不变 |
| 3 | 会话格式版本 4 与落盘布局 | `SESSION_FORMAT_VERSION = 4`、`header.cwd?` 不变 | 不变 |
| 4 | `sessions` 服务（`store`/`flush`/`get`/`list`/`detachEntered`） | `core/session-store` 源码不变 | 不变 |
| 5 | `agents`（`enter`/`get`/`list`、`phase.kind`） | `core/agent/src/index.ts:542` 仍是 `enter(agent: Agent): () => void`，`AgentEntry` 仍无 `owner` | 不变（遗留仍在） |
| 6 | `workspaceRegistry` / `archiveSession` / `unarchiveSession` / `archivedSessionIds` | `workspace/workspace/src/index.ts:549` 仍是 `await this.ctx.parallel('workspace/session-unarchiving', …)`，**无 try/catch** | 不变（条件性风险仍在） |
| 7 | `ctx.get('dshHomePath')` 是函数 | `boot/app-boot/src/index.ts:1376` `ctx.provide('dshHomePath', dshHomePath)` | 不变 |
| 8 | profile + `cordis.patch.yml`（`- insert:`） | `config-schema` 与 `app-boot/profile.ts` 不变；实机 patch 生效 | 不变 |
| 9 | 插件装载预检 / 版本门 | `plugin-compatibility.ts:52` 仍 `includePrerelease: true`，`engines.dsh` 优先；本轮已声明 `engines.dsh`，实机装载成功 | 不变，且现在受门保护 |
| 10 | 客户端 bundle + `dsh.client.inject` | boot graph 94 entries、rev `38b393e5e248`；插件行 `inject:["@deepseek-ai/dsh-client-locale"]`；bundle 200 / 168610 B；首行仍是 `window.__ModuleLoader__.load({…})` | 不变 |
| 11 | 平台模块表 / `require('@deepseek-ai/dsh-client-ui-primitives')` | `client/web/src/platform.ts` 与 `client/modules` 源码不变 | 不变 |
| 12 | `dsh plugin add` 安装 spec 语法 | `plugin-manager/src/install-spec.ts` 不变 | 不变 |
| 13 | 认证服务（`connection.authentication`） | `host/authentication-token` 源码不变；token 查询参数仍只对 `GET /` 生效（`browser-auth.ts:412` 一带） | 不变 |

### 浏览器半（18 项锚点，全部「不变」）

`ui-sidebar`/`ui-settings`/`ui-workspace`/`ui-context-menu`/`ui-theme`/`client-locale` 在
`alpha.1..rc.1` 间只有 `package.json` 变化。已在 rc.1 源码上逐条复核：

- **会话右键菜单归档仍是最后一项**：`ui-workspace/src/client/session-actions/context-menus.tsx`
  `register('pin',100)` `:44`、`('rename',200)` `:52`、`('read-state',250)` `:56`（归档行不出）、
  `('fork',300)` `:68`、`('id',450)` `:76`、`('archive',600)` `:81`
  （`separatorBefore:true, afterContent:true` `:86`）。插件的「重命名 → 分叉会话 → 归档」有序
  子序列仍命中。
- **行锚点**：`ui-workspace/src/client/rows/Rows.tsx:677` `span.rowActions`、`:678`
  `renderFactorySlot('contextMenu.button', …)`；`ui-context-menu/Button.tsx` 的
  `data-context-menu-trigger`、`MenuRow.tsx` 的 `itemWrap`/`role="separator"`/`role="menuitem"`/
  `span.shortcut` 均未变。
- **设置页**：`ui-settings-general/src/client/SettingsRoot.tsx:77` `role="dialog" aria-modal`、
  `:95` `span.navIcon`（`aria-hidden`）、`:97` `navIcon(row.id)` 兜底、`:100` `span.navLabel`。
  `settings.section.icon`（`ui-settings/src/client/contract/slots.ts:88`）仍是既有槽。
- **侧栏面板**：`ui-sidebar/src/client/PanelIcon.tsx:11` `renderSlot('sidebar.panellist', …)`、
  `SidebarRoot.tsx:395` `nav.panelList` 不变；工作区行 `.headerActions` 仍是垃圾桶挂点。
- **主面板**：`ui-layout/src/client/index.ts:77/:210` `'main': { kind: 'keyed', scope: 'root' }`；
  `AppFrame.tsx:62` `entryKey: panelId ?? 'conversation'` 不变。
- **会话模型**：`SessionSummary`/`SessionListState` 只增字段；`getLocale().active` 不变。
- **UI 原语**：`ui-primitives` 在 rc.1 只新增 `HoverCard` 重入守卫（+测试），插件使用的
  `Input`/`Modal`/`SegmentedControl`/`Switch`/`Tooltip` 导出与 `IconTrashOutlineRegular` 均未变。

**rc.1 新增的两处客户端扩展点与本插件无关**：`ui-session-panel` 的会话活动项 `actions` 槽
（`ActivitySection.tsx`），以及 `ui-subagent` 的行操作槽。二者都是新槽位/新组件，不改会话行菜单、
设置对话框和面板 key，因此不改变插件的 DOM 识别与挂载点。

## 问题清单

| 严重度 | 问题 | 本轮处理 |
|---|---|---|
| 中（既有） | 5 处路由默认 `required`：裸脚本/curl 无 cookie 会 401、跨源 403 | 本轮把 `tools/smoke-install.mjs` 改成先取 `/?token=` 的 cookie 再请求插件路由；路由本身未改 |
| 低（本轮修复） | 插件原先无 `engines.dsh`，既不被版本门拦、也不受保护 | 已声明 `"dsh": ">=0.2.0-rc.2 <0.4.0-0"`，真值表验证通过（含 prerelease），rc.1 实机装载通过 |
| 低（既有） | `agents.enter()` 单参 → `AgentEntry.owner` 恒 `undefined` | 判定交上游（0.3.0 仍无 owner 字段） |
| 中·条件（既有） | `unarchiveSession` 钩子无 try/catch → 监听器抛错会「复原成功但仍归档」 | 插件侧已 try/catch；根治需上游加保护 |
| 低（既有） | `SessionOrigin 'rewind'` 使 rewind 子会话成为新侧栏行，标题匹配回退遇重名返回 null | 运行时边界；fiber 捕获路径不受影响 |
| 低（既有） | 非中英界面功能失效；未迁移到 `contextMenus.register`；`settings.section.icon` 未接入 | 与 0.3.0 无关，维持现状 |

## 本轮落码修复

1. `package.json` 增加 `"engines": { "dsh": ">=0.2.0-rc.2 <0.4.0-0" }`（`node` 约束不变）。
   用 rc.1 自带 semver + `includePrerelease:true` 验证：`0.2.0-rc.2`、`0.2.1-rc.2`、`0.2.2-rc.5`、
   `0.2.3-alpha.4`、`0.3.0-alpha.1`、`0.3.0-rc.1` 全为 true；`0.2.0-rc.1`、`0.4.0-alpha.1`、
   `0.4.0`、`0.5.0`、`0.1.9` 全为 false。范围上界留到 `<0.4.0-0`，因为契约面在 0.3 线保持稳定，
   下一个可能破坏面的是 0.4；下界取 `0.2.0-rc.2` 以覆盖 DEVELOPING 记录的支持面。
2. `tools/smoke-install.mjs`：新增 `signIn(output)`，从 `dsh web` 启动输出里抓
   `http://127.0.0.1:<port>/?token=…`，用 `redirect:'manual'` 拿 303，再从 `getSetCookie()` 取
   `dsh-auth-…` cookie；main 在「已启动」后先换 cookie，state 请求带 `cookie` 头，401 单独报
   「登录 cookie 未被接受」。旧版 DSH 不打印 token 时 `signIn` 返回 `undefined`，行为退回原样。

产品运行时逻辑（`lib/index.js`、`client/client.js`）零改动。

## 实机证据（2026-12-13，端口 3102）

隔离 profile：`.probe/030/home/profiles/web`，依赖 `"dsh-session-purge": "file:D:/dsh-session-purge"`
（npm 建 junction 指向当前工作树），bundles 仍为 `dsh-base`/`dsh-web-app`/`dsh-session-purge`。
启动输出 `dsh web: http://127.0.0.1:3102/?token=…`。

认证与端点：

| 请求 | 结果 |
|---|---|
| `GET /?token=…`（无 cookie） | **303** + `set-cookie: dsh-auth-<hash>` |
| 带 cookie `GET /session-purge/state` | **200**，`persistence:true`，sessions 9，trash 0 |
| 无 cookie `GET /session-purge/state` | 401 `unauthorized` |
| `PUT /session-purge/state` | 405 |
| 跨源 `POST /session-purge/settings`（`Origin: evil`） | 403 `forbidden`（Host 认证层先于插件） |
| `POST /trash` → `POST /restore` | 200；trashId `t-20261213T032549-662af5`，restore 回原 sessions 路径 |
| `POST /empty`（无 confirm） | 400 `confirm must be true` |
| `POST /empty {confirm:true}` → `POST /sweep` | 200；removed 0（已在上一步清空） |

客户端装载（解析页面内联 `globalThis["__DSH_BOOT__"]`）：

- **94 entries**，`rev:"38b393e5e248"`，`release:{"version":"0.3.0-rc.1","commit":"644b8bf"}`。
- 插件行（链接当前树）：`rev:"7fe67247014e"`（内容哈希随 `package.json` 变化），
  `inject:["@deepseek-ai/dsh-client-locale"]`；tarball 版为 `513db2552359`。
- locale 行 `immediately:true`，`inject` 边按包名解析成功，locale 先于插件工厂送达。
- 插件 bundle：`GET /plugins/??dsh-session-purge/client.js&rev=7fe67247014e`（带 cookie）→
  200、**168610 B**；与本地 `client/client.js`（168536 B）逐字节比对，服务端内容 = 本地全文 +
  74 B 的 `;\n//# sourceMappingURL=…client.js.map&rev=…\n` 包装；SHA256
  `F4228F2C24821D290F08D6BAC4CF97AEDCA79A132DFFB855E8F84B4704EA24E4`。

回归测试（本机可直接跑）：

- `node tools/client-bin.test.mjs` → 46 pass；`node tools/helpers.test.mjs` → 55 pass；
  `node tools/trash.test.mjs` → 34 pass（合计 **135**，全过）。
- `node --test tools/*.test.mjs` 仍因 node:test 要 spawn 子进程被沙箱拒（EPERM）；
  改用上面的逐文件进程内直跑。
- `tools/smoke-install.mjs` 的**端到端**仍无法在本会话跑（它自己会 spawn `dsh`，同样 EPERM）；
  登录逻辑已用等价 Node `fetch` 对上面这个活实例验证（303 → cookie → state 200）。

## 取证局限

- 浏览器 DOM 行为未实跑（沙箱阻止 spawn Chromium/Playwright）；菜单注入、设置图标、面板渲染仍是
  「rc.1 源码逐锚点 + 服务端 boot graph」证据，与此前各轮同一限制。
- `dsh plugin add` 仍未实跑（pnpm store lock 不可写），用手写 profile + `file:` 依赖绕过；
  `install-spec.ts` 零改动，只做源码比对。
- `--test` 聚合入口与 smoke 脚本受同一 spawn 限制；已分别用逐文件直跑与等价 fetch 覆盖。
- 未实跑的分支与上一轮相同：`wasArchived:true` 的 restore、jobs owner 过滤、rewind 子会话行。

## 复现命令

```sh
# 差异规模（读标签，不读工作树）
cd <deepseek-harness>
git diff --shortstat dsh-v0.3.0-alpha.1..dsh-v0.3.0-rc.1        # 693 files, +3342/-3647
git rev-list --count dsh-v0.3.0-alpha.1..dsh-v0.3.0-rc.1       # 21
git diff --name-status dsh-v0.3.0-alpha.1..dsh-v0.3.0-rc.1 | grep -vc 'package\.json$'   # 223
git diff --shortstat dsh-v0.3.0-alpha.1..dsh-v0.3.0-rc.1 \
  -- packages/host packages/session packages/core packages/workspace packages/boot packages/api   # 65 files, +65/-65
git diff --shortstat dsh-v0.3.0-alpha.1..dsh-v0.3.0-rc.1 -- packages/client                      # 103 files, +611/-154

# 隔离实机（rc.1 已在 .probe/030；profile 依赖 file:D:/dsh-session-purge 的 junction）
cd <本仓库>
DSH_HOME='D:\dsh-session-purge\.probe\030\home' \
  node <dsh>/lib/bin.js --profile web --no-open --port 3102 --host 127.0.0.1
# 浏览器打开输出的 /?token=… URL，再 GET /session-purge/state（应 200）
```
