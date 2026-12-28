# 变更记录

每个已发布版本的**用户可见变化**记在这里。这样做是为了让文档里不再出现「当前发布是 X」这类
会腐的陈述——版本号由 npm 承担（见 README 顶部的 badge），历史由本文件承担，两者都不需要
每次发版手工同步。

格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循
[语义化版本](https://semver.org/lang/zh-CN/)。

## [0.5.13] - 2026-12-28

### 变更

- 新增俄语界面：`DICTS.ru` 与 `zh`/`en` 逐键对齐（103 个键），`tr()` 改为按活动语言选词典
  （`ru*` → ru、`en*` → en，其余语言仍回落中文，行为不变；缺键依次回落 en、zh）。同时补上
  DSH `0.2.2` 俄语界面的 DOM 锚点：侧栏 `Добавить рабочую область` / `Посмотреть варианты`、
  账号菜单 `Меню аккаунта`、设置行 `Настройки`、会话行菜单 `Переименовать` /
  `Создать ответвление сеанса` / `Архив сеанса` / `Разархивировать сеанс`，以及 `⋯` 按钮
  aria-label 的 `Действия сеанса для …`。此前俄语界面上会话行菜单一项都匹配不到，菜单项不会
  注入，`tr()` 也只认 `active === "en"`，其余语言一律显示中文。Host 侧 `lib/` 无改动。

### 文档

- 新增 `README.ru.md`：`README.md` 的完整俄文版，章节、表格、命令与链接与中英两版一一对应；
  三版标题行互相链接，`package.json` 的 `files` 加入该文件，随包发布。
- README 中英两版「跟随界面语言」一句改为说明内置中文、英文、俄文三套文案，其余语言回落中文。

## [0.5.12] - 2026-12-27

### 文档

- 完成 DSH `0.3.0-rc.3` 兼容性核查并留档 `docs/compat-0.3.0-rc.3.md`：rc.1→rc.3 是 166 个
  commit、4269 个文件（`+26090/−58207`），体量主要来自 `packages/experimental` 的 CUA /
  frame-forwarding 拆包迁移与 `.agents/notes` 重排。13 项 Host 契约与 18 项浏览器锚点全部
  不变，产品代码零改动。用已安装的 `0.3.0-rc.3` 二进制加隔离 profile（依赖 junction 指向当前
  工作树）实跑：版本门接受 `engines.dsh`，state / trash / restore / empty(缺 confirm 校验) /
  sweep 通过，boot graph 98 entries、release `0.3.0-rc.3`，插件 bundle 200 / 168610 B 且内容
  哈希与 rc.1 时一致；三个测试文件 135 项进程内全过。同步把 README / DEVELOPING 的支持面上界
  写到 `0.3.0-rc.3`。浏览器 DOM 与 smoke 端到端仍受本机 spawn 限制。
- 完成 DSH `0.4.0-rc.1` 兼容性适配并留档 `docs/compat-0.4.0-rc.1.md`：把
  `engines.dsh` 上界扩到 `<0.5.0-0`；读取公开的 `SessionPersistenceSnapshot.location`，
  不再把 JSONL 的私有 `locate()` 当作必需能力；回收站元数据升级为 schema 2，记录所属
  `workspaceId`，复原时按工作区 ID 归位，避免同一目录下有多个工作区时挂错；永久删除驻留
  归档会话时先调 `archiveSession` 再移除日志，避免留下悬空归档 ID；失败回滚按 rc.1 的单参
  形状调用 `agents.enter(agent)`。真实 rc.1 JSONL 后端的永久删除、回收站移入/逐字节复原/
  清除/过期清扫复查通过，四个进程内测试套件 148 项全过。

## [0.5.11] - 2026-12-13

### 文档

- 完成 DSH `0.3.0-rc.1` 兼容性核查并留档 `docs/compat-0.3.0-rc.1.md`：alpha.1→rc.1 是 21 个
  commit、693 个文件（去掉 `package.json` 只剩 223 行），承载契约的 65 个文件 `+65/−65` 全是
  版本号，插件依赖的六个浏览器包也只有 `package.json` 变化，因此**结论是无阻断项**。13 项 Host
  契约与 18 项浏览器锚点逐一复核后全部不变（右键菜单归档仍是最后一项 order 600，设置/侧栏/
  主面板锚点行号不变）。本轮落了两处码：`package.json` 补 `"engines": { "dsh":
  ">=0.2.0-rc.2 <0.4.0-0" }`（用 rc.1 自带 semver + includePrerelease 做了真值表验证），
  `tools/smoke-install.mjs` 改为先用 `/?token=` 换 cookie 再请求插件路由（默认 `required`
  认证下 401 曾让门超时）。把当前工作树装进隔离 rc.1 实例后实跑 state/trash/restore/empty/sweep，
  客户端 boot graph 94 entries、bundle 168610 B、`inject` 边解析成功，三个测试文件 135 项在
  进程内全过；浏览器 DOM 与 smoke 端到端仍受本机 spawn 限制（登录逻辑已用等价 fetch 验证）。
- 完成 DSH `0.2.3-alpha.4` 兼容性核查并留档 `docs/compat-0.2.3-alpha.4.md`：rc.5→alpha.4 是 0.2.3
  的首个 alpha，4235 个 commit、12029 个文件（去掉 `package.json` 仍有 11534 个），承载契约的包去掉
  版本号后仍有 917 个文件是真源码变化，因此这轮不能按「只有版本号」举证，改为逐锚点复核 12 项 Host
  契约与 18 项浏览器锚点。结论：**无阻断项，产品代码零改动**；两处行为变化需要跟——WebServer 路由
  新增 `auth` 且**默认 `required`**（插件 5 处 `register` 未声明，浏览器带 cookie 正常，裸脚本/curl
  得到 401、跨源 403），以及新增的插件版本门只读 `engines.dsh` / peerDependencies（本插件未声明，
  故不被拦，但也失去保护）。隔离安装 alpha.4 后实跑 9 类端点、trash→restore/purge/empty/sweep 闭环
  与客户端 bundle 下发（`__DSH_BOOT__` 91 条 entry，`inject` 边解析成功）。浏览器 DOM 未实跑：本机
  沙箱禁止 spawn 任何外部可执行文件。
- 完成 DSH `0.3.0-alpha.1` 兼容性核查并留档 `docs/compat-0.3.0-alpha.1.md`：alpha.4→0.3.0-alpha.1 是
  744 个 commit、3763 个文件（去掉 `package.json` 仍有 3291 个），但改动重心在新实验包组
  `packages/experimental`（1121 个文件）与 `host/device-hub`，承载契约的包去掉版本号后只剩 346 个文件
  变化。结论：**无阻断项，产品代码零改动**；WebServer 认证模型逐字未变（插件 5 处路由仍默认
  `required`：带 cookie 200、裸请求 401、跨源 403），`sessions`/`agents`/`workspaceRegistry` 对外面
  不变（`session-store` 内部改 `sessionData` state，`agents.enter()` 仍单参、`unarchiveSession` 钩子
  仍无 try/catch）。唯一相关新增是 `SessionOrigin 'rewind'`：不新增菜单项、归档仍是最后一项
  （order 600），但 rewind 子会话可能让插件「按标题唯一匹配」的回退遇到重名。隔离安装
  0.3.0-alpha.1 后实跑 9 类端点、trash→restore/empty/sweep 闭环与客户端 bundle 下发
  （`__DSH_BOOT__` 94 条 entry、bundle 168610 B，`inject` 边解析成功）。18 项浏览器锚点全部不变
  （`ui-sidebar`/`ui-settings`/`ui-workspace`/`ui-context-menu`/`ui-theme`/`client-locale` 只改
  `package.json`）。浏览器 DOM 与插件测试套件仍未实跑：本机沙箱禁止 spawn 外部可执行文件。
- 完成 DSH `0.2.2-rc.4` 兼容性核查并留档 `docs/compat-0.2.2-rc.4.md`：rc.3→rc.4 的 395 个
  文件里 379 个是 `package.json` 的版本号，去掉后只剩 16 个（llm-deepseek 内容安全/拒答、
  liveshare tunnel worker、升级指引、会话快照）；承载 Host 16 项与浏览器 18 项契约的包
  **零源码变化**，因此本轮**无产品代码改动**。隔离 profile 实机复跑 8 条路由与
  trash→restore 闭环。
- 完成 DSH `0.2.2-rc.5` 兼容性核查并留档 `docs/compat-0.2.2-rc.5.md`：rc.4→rc.5 的 433 个
  文件里去掉版本号剩 53 个，内容只有两件事——网页搜索默认提供方改为按模型路由自动选择
  （base patch 删掉 `searchProvider`，`deepseek-official`/`deepseek-account` 路由改走 legacy
  Messages 搜索），以及设置页搜索卡新增 Automatic。`packages/host`/`session`/`core`/
  `workspace`/`boot`/`api` 的 57 个文件全是版本号，`packages/client` 的源码改动只在
  `ui-settings-web-search`，**零源码变化落在插件调用面上**，因此本轮**无产品代码改动**。
  隔离 profile 实机复跑 9 条路由、trash→restore 闭环与客户端 bundle 下发。

### 测试

- `tools/trash.test.mjs` 的收尾清理改为按链接类型删除（`removeHome`）：两个拒绝用例会在
  回收站里造 Windows junction（`tools/trash.test.mjs:689`、`:725`），`rm(home, { recursive })`
  顺着 junction 走进目标目录去删，随后对 `trash` 目录 `rmdir` 报 `ENOTEMPTY`，被
  `node --test` 记成一条失败。原先按「boot sweep 写 `trash/.state.json` 的竞态」加重试处理，
  实测 40×40ms 仍失败，说明归因不成立；改为自底向上遍历，链接项用 `rmdir` 摘链（不碰目标），
  其余目录最后整体 `rm`。修复后本机连跑 3 次 `pass 34 / fail 0`，四个测试文件合计 141 项全过。
- `tools/helpers.test.mjs` 增加俄语用例：三行纯文本菜单、0.2.2 形态（置顶行 + 快捷键 +
  Session ID 行）、已归档行按 `Разархивировать сеанс` 锚定、工作区菜单（同样以
  `Переименовать` 开头）被拒绝、`parseAnchorTitle` 的俄语 aria-label，以及 `ru` / `ru-RU`
  下的 `tr`（含大小写与未知语言回落）。词典一致性检查从 zh/en 扩到 `ru`，并锁定 103 键。
  合计 147 项全过。

## [0.5.10] - 2026-11-14

### 变更

- 设置页按壳层设置页的版式重排：18px 标题与 13px 摘要行、五条设置统一 14px 标签 / 12px 说明，
  行间用 0.5px 发丝线分隔，动作按钮与版本页脚各自成段，去掉此前的分组标题，主次不再靠密度堆叠。
- 「保留时长」从原生下拉改为与「通用设置」语言菜单同款的自绘 listbox（32px 触发器、16px 圆角
  菜单卡、选中勾），英文界面下触发器约 77px，不再把标签列挤成一条。
- 回收站空状态提示的宽度上限由 `42ch` 放宽到 `64ch`，窄弹窗里长句不再提前折行。
- 删掉 13 条被后置「visual refresh」外观层完全覆盖的重复 CSS 规则（基础层旧定义，以及与后文
  逐字重复的两条），CSS 规则数 249 → 236，无渲染变化。

### 修复

- 深色主题下「保留时长」下拉展开后选项白底白字：原生 `<select>` 的弹层由系统绘制，CSS 只作用到
  收起态，选项文字却继承了浅色的 `--dsw-alias-label-primary`。自绘菜单卡把半透明的
  `--dsw-menu-surface-fill` 叠在不透明底色上，并改用 `--dsw-alias-state-business-primary` 作焦点环，
  深色下不再出现白圈或透出下方开关。

### 文档

- 完成 DSH `0.2.2-rc.3` 兼容性核查并留档 `docs/compat-0.2.2-rc.3.md`：承载 Host 契约的包在
  rc.3 里只改了 `package.json`，浏览器半被依赖的菜单 / 设置 / 侧栏 header DOM 零改动，因此本轮
  **无代码改动**；rc.2 的两处语义变化（`agents.enter()` 单参、`unarchiveSession` 钩子无
  try/catch）仍在，均非阻断。

## [0.5.9] - 2026-11-12

### 性能

- 移入回收站不再为驻留会话的 scope 拆除等满 5 秒：该等待本身就是兜底（超时只记日志并继续
  detach），实测常态 80-140ms、偶发约 2 秒，现在上限收到 500ms。被截断的后台拆除若仍占着
  会话目录的句柄，移动会等 250ms 重试一次，仍失败才报 `rm`。
- 定位会话目录的只读扫描与驻留拆除并行，常规路径省掉约 25-30ms。

### 变更

- 清理 0.1.x 兼容代码：会话行识别不再接受 `onRename` / `onFork` / `onArchive` 三个旧
  props，兼容表、README 与测试用例一并去掉 0.1.5 / 0.1.7。支持面为 0.2.x
  （0.2.0-rc.2 起）；0.2.1 / 0.2.2 的 DOM 识别与降级行为不变。

### 修复

- 右键会话行打开菜单时，「移入回收站」不再报「无法定位该会话」：菜单是 shell 的行级
  右键触发器打开的，不经过 ⋯ 按钮的 click，插件此前只在那个 click 里记录目标会话，
  所以刷新或新开页面后直接右键必然拿不到会话。现在在捕获阶段直接右键目标解析会话，
  同一处也修掉了「先点 A 的 ⋯ 再右键 B 会用 A 删」的误删隐患。
- 适配 DSH 0.2.2-rc.2 的菜单行克隆：归档行带 `separatorBefore` 分隔线与权限属性，
  克隆后会在「移入回收站」上方多出一条分割线，并可能继承 `aria-disabled` /
  `aria-describedby`（重复 DOM id）。现在克隆后删除分隔线并清掉这两个属性。
- 确认弹窗按钮 hover 态的边框色 token 拼写改为 `--dsw-alias-label-secondary`（原写
  `--dsh-`，恒取 fallback 色）。

### 文档

- 新增 `docs/compat-0.2.2-rc.2.md`：rc.2 相对 rc.1 的契约面核查（Host 16 项 / 浏览器 18 项），
  结论无阻断；记录 `agents.enter()` 所有权语义删除与 `unarchiveSession` 新钩子无 try/catch
  两个语义变化。
- `DEVELOPING.md` 兼容表新增 0.2.2-rc.2 列与「0.2.2 起的两个语义变化」小节，并把
  `docs/compat-0.2.2-rc.1.md` / `rc.2` 补进 compat 文档列表。
- 在 DSH 0.2.2-rc.2 实机上复验通过：隔离实例里回收站删除/复原逐字节一致、设置与回收站跨重启存活、
  插件浏览器半被 rc.2 的 client-modules 正常组合下发。结果写入 `docs/compat-0.2.2-rc.2.md`「rc.2 实机证据」。

## [0.5.8] - 2026-11-06

### 修复

- 适配 DSH 0.2.2 的两处视觉回归：0.2.2 起会话菜单的图标容器与设置导航的图标容器都带
  `aria-hidden="true"`，此前「移入回收站」菜单项的图标会被当快捷键键帽一并删掉（标签左移 20px）、
  设置导航会齿轮与垃圾桶并排。现在键帽清理会保留含 svg 的 `aria-hidden` 元素，设置导航的
  图标隐藏规则同时覆盖直挂 `<svg>`（0.2.1 及更早）与 `span` 包裹（0.2.2 起）两种结构，
  不按版本分支。详见 `docs/compat-0.2.2-rc.1.md`。

## [0.5.7] - 2026-11-03

### 修复

- 修复「会话移入回收站 → 重启 `dsh` → 复原」后落进「未分组」的问题：复原时先把工作区注册表
  的 header 索引从复原后的磁盘刷新（`sessionKnown`），再 `attachSession` 补归属；此前索引是启动时
  建的、看不见回收站里的目录，`attachSession` 对仍在记录里的 id 会短路，随后它触发的 workspace
  写入反而按陈旧索引把该 id 剪掉。复原后还会校验归属是否真的补上，失败时 `warn`（原来只进
  `debugLog`，用户完全看不到）。
- 修复复原后页面仍显示「未分组」、必须刷新才归位的问题：`attachSession` 对「记录里已有该 id」的
  调用是无写入的 no-op，注册表按设计不发布没有变化的记录，已连接页面便一直用启动时的旧投影。
  复原时若检测到「刷新索引前不可见、刷新后可见」，会以重设同一标题的方式重新发布该工作区投影，
  让会话立即归组；同一进程内的普通复原（投影本来就正确）不会产生这次多余写入。

### 变更

- 回收站整页重新排版：标题去掉图标（图标只留在弹窗里），条目数改成标题旁的胶囊；每条记录分成
  标题（15px / 600）、元信息（12px，`删除于… · 目录 · 大小`）、完整会话 ID（11px 等宽，带 `ID`
  标签）三层，ID 不再省略；整页按可用宽度自适应，窄于 780px 时退化为单列。行内「真实删除」在
  整页里改成红字按钮（hover 才上底色），避免一屏几十个实心红块压过标题。

## [0.5.6] - 2026-10-31

### 新增

- 设置页新增「入口位置」：**图标**（默认，工作区行的小图标 + 弹窗）或**菜单**（与「插件 /
  自动化任务」并列的一行 + 整页）。两种形态随时切换、立即生效，不用重启 `dsh web`，也不用刷新页面。
  菜单形态下点开的是中间栏的整页——列表更宽、行信息不挤，底部的策略行与「清空回收站」留在页面底部；
  会话行删除后的 toast、设置页的「打开回收站」都跟随形态（菜单跳页面，图标开弹窗）。
  页面标题与「插件 / 自动化任务」同字号（20px），列表用页面自身的滚动条，不再套一层内部滚动。
  老版本 shell 没有全局面板列的，自动退回图标形态。

### 变更

- 复原会话后也弹出顶部 toast（`已复原「X」`），与移入回收站保持一致；面板内不再重复同一句，
  「原始目录已不存在」「刷新页面后可见」这类补充信息并入 toast 文案。

### 文档

- 兼容性说明更新到 DSH `0.2.1-rc.5`：`rc.4 → rc.5` 之间上游只改了思考块（reasoning）渲染，
  插件依赖的契约面未变，实机复验通过，无需改动代码（见
  [docs/compat-0.2.1-rc.5.md](https://github.com/verdana/dsh-session-purge/blob/main/docs/compat-0.2.1-rc.5.md)）。

## [0.5.5] - 2026-10-28

### 文档

- 兼容性说明更新到 DSH `0.2.1-rc.4`：`rc.2 → rc.4` 之间插件依赖的契约面未变，实机复验通过，
  无需改动代码（见 [docs/compat-0.2.1-rc.4.md](https://github.com/verdana/dsh-session-purge/blob/main/docs/compat-0.2.1-rc.4.md)）。

### 修复

- 回收站面板的会话列表不再在条目超过一屏时失去滚动：列表成为面板里唯一的滚动区，末尾几条
  可见也可点，底栏的「清空回收站」与策略提示保持原位
  （[#1](https://github.com/verdana/dsh-session-purge/issues/1)）。

## [0.5.4] - 2026-10-25

### 修复

- 重启后「移入回收站」的队列不再吞掉仍需重试的删除（`fix(queue)`）。
- 清空回收站部分失败时保留失败行并在行内标注原因，不再当作全部成功（`fix(bin)`）。
- 请求体超限返回 413、JSON 畸形返回 400，与其他路由一致（`fix(http)`）。
- 关闭自动清理后不再改写「最近清理」时间，禁用即纯 no-op（`fix(sweep)`）。
- 跨卷移动窗口留下的重复会话有了名字，残留的暂存目录不再无人清理（`fix(trash)`）。

### 变更

- 「移入回收站」成功后改为顶部 toast 提示（带「打开回收站」动作），不再多要一次点击。

## [0.5.3] - 2026-10-21

### 新增

- 设置页导航项使用垃圾桶图标（DOM 标记 + CSS mask，不依赖槽位参数）。
- 设置页页脚显示正在运行的插件版本，并向 npm 查一次新版本：有新版本给可点击提示，已是最新
  则注明；离线或被网络策略阻断时静默跳过。

## [0.5.2] - 2026-10-18

### 变更

- `package.json` 的 description 改为回收站口径，并补上 `repository` 字段（npm 页面上的
  README 相对链接因此可用）。
- 市场提交材料（`market/`）随仓库状态同步。

无功能变更。

## [0.5.1] - 2026-10-18

### 修复

- 兼容 DSH 0.2.1：设置入口改走账号菜单、后端导出形态、`dshHomePath` 探测改为调用函数。

## [0.5.0] - 2026-10-14

### 新增

- 会话回收站：删除不再是永久删除，而是把会话目录原样移入回收站，可复原（逐字节还原）、
  可真实删除、可清空。
- 保留期自动清理：默认保留 30 天，启动时与每 6 小时各扫一次。
- 侧边栏「工作区」行的回收站入口、回收站面板、设置页（`settings.section`）与自动清理设置。

[未发布]: https://github.com/verdana/dsh-session-purge/compare/v0.5.13...HEAD
[0.5.13]: https://github.com/verdana/dsh-session-purge/compare/v0.5.12...v0.5.13
[0.5.12]: https://github.com/verdana/dsh-session-purge/compare/v0.5.11...v0.5.12
[0.5.11]: https://github.com/verdana/dsh-session-purge/compare/v0.5.10...v0.5.11
[0.5.10]: https://github.com/verdana/dsh-session-purge/compare/v0.5.9...v0.5.10
[0.5.9]: https://github.com/verdana/dsh-session-purge/compare/v0.5.8...v0.5.9
[0.5.8]: https://github.com/verdana/dsh-session-purge/compare/v0.5.7...v0.5.8
[0.5.7]: https://github.com/verdana/dsh-session-purge/compare/v0.5.6...v0.5.7
[0.5.6]: https://github.com/verdana/dsh-session-purge/compare/v0.5.5...v0.5.6
[0.5.5]: https://github.com/verdana/dsh-session-purge/compare/v0.5.4...v0.5.5
[0.5.4]: https://github.com/verdana/dsh-session-purge/compare/v0.5.3...v0.5.4
[0.5.3]: https://github.com/verdana/dsh-session-purge/compare/v0.5.2...v0.5.3
[0.5.2]: https://github.com/verdana/dsh-session-purge/compare/v0.5.1...v0.5.2
[0.5.1]: https://github.com/verdana/dsh-session-purge/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/verdana/dsh-session-purge/compare/v0.4.5...v0.5.0
