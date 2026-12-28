# DSH 兼容审计记录

本文件按 DSH 版本记录插件的实测结论与遗留契约漂移，供下次升级直接取用精确起始版本。

## 0.2.2-rc.5 → 0.2.3-alpha.2（2026-11-23）

- 目标版本：`0.2.3-alpha.2`（`Runtime.getVersion`，安装时间 2026-11-23 11:02）
- 起始版本：`0.2.2-rc.5`
- 所读版本段：`v0.2.2-rc.5`（14 条）、`v0.2.3-alpha.1`（1 条），共 15 条
- 结论：**兼容**。指南条目 0 命中，且全套功能在当前实例上实跑通过。

### 实测证据（均在 0.2.3-alpha.2 进程内）

| 项 | 结果 | 依据 |
|---|---|---|
| Host 挂载 | 通过 | `workspace-integrity.log` 05:23Z、05:49Z（本地 13:23、13:49）两轮 `plugin mounted` + `panel routes registered` |
| 自动清理链路 | 通过 | 05:25Z（本地 13:25）`sandbox/mode: full access on E:\dsh\dsh` → `clean finished … Low=0` |
| 面板 HTTP 路由 | 通过 | `GET /workspace-integrity/api/state` 返回 401（路由已注册，被准入层拦截） |
| Client 槽位 | 通过 | `conversation.view` occupant `workspace-integrity`，`order: 40`，`active: true` |
| Agent 工具 | 通过 | `Tool.listTools` 含 `workspace_integrity`，`parameters` 与 `output.schema` 原样投影 |
| 服务契约 | 通过 | `tools`、`webServer`、`connection`、`sandboxPolicy`、`workingDirectory`、`workspaceRegistry`、`agents`、`sessions`、`locale` 全部在位，签名未变 |
| 会话事件 | 通过 | `session/event` 签名 `(session, event)` 未变；`sandbox/mode` 的 data 仍为 `{ mode, source? }` |
| 模式值域 | 通过 | `SandboxMode = 'read-only' \| 'workspace-write' \| 'danger-full-access'` 未变 |

### 指南条目对照

15 条中与插件表面相关的疑似项全部排除：

- `list_agents` 结构改为 `{ running, limit, agents }` —— 插件不消费该工具结果，只用 `ctx.get('agents').get()`。
- 移除 `ctx.sessionQuery.inspectSession` —— 插件未使用 `sessionQuery`。
- 压缩摘要预览移除视图 `summary` 字段 —— 插件自渲染面板，不读聊天视图数据。
- 其余条目（归档 worktree、CUA、office 单技能、个性化推荐、图片字节上限、PTC 默认 scoped REPL、SDK 时区、系统消息章节）均不涉及插件表面。

### 遗留契约漂移及处理（2026-11-23）

1. **`ctx.connection.requestRejection` 已移除**（移除发生在 `v0.2.2-rc.2` 段）。原先 `routes.js` 的 `gate()` 对它做了存在性判断，因此静默变成空操作，面板只剩 `webServer` 的默认准入兜底。
   - **已处理**：删除 `gate()`，六条路由改为声明 `auth: 'required'`，由 `webServer` 在 HTTP 准入层执行登录与 Host/Origin 校验；`registerRoutes(webServer, service)` 不再接收 `connection`，`index.js` 同步去掉 `connection` 注入。
   - 没有采用指南建议的 `connection.admit`：载体已经准入过一次，handler 内再 `admit` 会重复校验，并产生需要 `dispose` 的 Peer；`auth` 策略是同一道闸的声明式写法。
2. **`engines.node: ">=20"` 过时**（DSH 自 `0.2.3-alpha.1` 起要求 `^24.22.3 || >=26.13.1`）。
   - **已处理**：`package.json` 的 `engines.node` 改为 `^24.22.3 || >=26.13.1`。当时插件未声明 `engines.dsh`，DSH 因此不做范围校验；2026-12-24 已补充声明，见 [DSH 兼容矩阵](COMPAT-MATRIX.md)。
3. **`0.2.3-alpha.2` 无独立升级指南段**（索引停在 `v0.2.3-alpha.1`）。alpha.1 → alpha.2 之间的变更不在文档覆盖范围，如需彻底确认须比对两版产物（成本高，未做）。

### 本次改动的验证

- `node --check`：`index.js`、`client.js`、`routes.js` 全部通过；`package.json` 可解析。
- 用假 `webServer` 驱动 `registerRoutes`：6 条 `exact` 路由、`auth` 均为 `required`、`handler` 均为函数；`GET /state` 与 `POST /scan|/rollback` 返回 200，`DELETE /fix` 返回 405，空 body 按 `{}` 处理；`dispose()` 撤销 6 条。
- `grep` 确认仓库内已无 `requestRejection` 与 `connection` 引用（文档已同步）。
- 尚未在重启后的宿主进程里复测：宿主插件代码改动需要重启 DSH 才能生效，重启后应出现新的 `plugin mounted` + `panel routes registered`，且未登录请求仍为 401。

## 0.4.0-rc.1（2026-12-28）

- 目标版本：`0.4.0-rc.1`（`Runtime.getVersion` 与隔离实例 Web boot 的 `release.version` 均为 `0.4.0-rc.1`）
- 起始版本：插件 0.5.0 的声明覆盖到 `0.3.x`，没有精确的旧实跑版本。0.3.x 段此前已核对；本次从 `0.4.0-alpha.1` 破坏性段起逐条对照，并复扫整个升级指南索引（485 行）。
- 所读指南：
  - `v0.4.0-alpha.1/workspace-environment`（`Workspace.path` 与 `Workspace.status()` 移除，改读默认环境主目录）：**命中，已迁移**
  - `v0.4.0-alpha.1/workspace-client-environments`（`workspace/follow`、`IWorkspaces`、Workspace UI 注入接口携带环境）：核对，插件不消费 `workspace/follow`、不实现 `IWorkspaces`、不注册 Workspace 右键 action，不受影响
  - `v0.4.0-alpha.1/workspace-identity-by-id`（定时任务与 webhook 改用 `workspaceId`）：核对，插件不涉及定时任务、webhook、`workspace.rename`
  - `v0.4.0-alpha.1` 其余条目（`agent-carrier`、`auxiliary-models`、`compaction-pressure-trigger`、`cordis-associate-colon`、`cordis-event-options`、`job-registry-detach`、`new-file-preview-removal`、`pi-ai-1-11-model-catalog`、`subagent-parent-options`）：按索引摘要对照插件表面，均不命中（插件不导出/不导入这些包，`ctx.on('session/event', fn)` 未使用布尔选项简写，也不使用关联服务键字符串）
  - `v0.4.0-alpha.2` 全部 15 条（agents、client-commands、滚动标记、timer、CUA helper、Workspace Files RPC、forge、输入触发、PTC、会话搜索流与服务、fork、团队默认、转录宽度变量、会话停止）与 `v0.4.0-alpha.3` 的 LLM 类型映射条目：按索引摘要对照，均不涉及插件表面
- 结论：**兼容**。唯一命中的破坏性变更是 `Workspace.path` 移除，已迁移并保留旧版本兼容分支。

### 本次改动

1. `index.js` 新增 `workspaceDirectory(registry, workspace)`：优先读取旧版 `workspace.path`，否则用 `workspaceRegistry.environments.mainDirectory(workspace.defaultEnvironmentId)`；没有 `mainDirectory` 时退回 `environments.get(id).resources[0].path`；单个环境缺失或损坏只跳过该工作区，不让整个列表失败。`state()` 的工作区列表改用该函数，`title` 的兜底也改用解析出的路径。
2. `index.js` 的 `workspace_integrity` 工具 `parameters` 由 author-schema 简写改为标准 JSON Schema（`type: 'object'`、`properties`、`required: ['action']`、`additionalProperties: false`），与 DSH 0.4.0 `ToolDefinition.parameters` 的约定一致（author 简写只有在经 `defineTool` 调用时才会转换；插件直接调用 `ctx.tools.register`）。
3. `package.json`：版本 `0.5.0` → `0.5.1`；`engines.dsh` 由 `^0.2.3-alpha.2 || ^0.3.0-0` 放宽为 `^0.2.3-alpha.2 || ^0.3.0-0 || ^0.4.0-0`。
4. `client.js`：补齐设置页 `scanAllFiles` 标签的中英文文案（原先缺键，界面显示英文 key）。

### 其余表面核对（均在 0.4.0-rc.1 安装源码与 README 中确认）

| 表面 | 结论 |
|---|---|
| `ctx.tools.register` | 仍在；要求 `output.render` 为函数、`output.schema` 为受支持的 JSON Schema，插件满足；`ToolExecutionInput.agent?: Agent`，`exec.agent.session` 仍可用 |
| `ctx.webServer.register` | 仍为 `register({ kind: 'exact', path, handler, auth: 'required' })`，返回 disposer；默认即 `required` |
| `ctx.locale.register(ns, { zh, en })` | 未变 |
| `conversation.view` slot | 仍为 session 作用域的 list slot，`id/order/label` 注册字段仍在，session 作用域会注入 `sessionId` |
| `plugins.bundle.config` slot | 仍为 keyed slot，`PluginConfigViewProps.view` 仍为 `'summary' \| 'page'` |
| `dsh.client` 清单 | `platform`、`inject`、`immediately` 仍被 `DshClientManifest` 支持 |
| `ctx.workingDirectory.get(session)` 与 `.defaultDirectory` | 签名未变 |
| `ctx.sandboxPolicy.resolve({ session })` | 签名未变，仍返回含 `mode` 的完整策略 |
| `ctx.agents.get(id)` | 仍返回带 `.session` 的裸 `Agent`；`ctx.sessions.get(id)` 仍在 |
| `session/event` | 仍为 `(session, event)` 回调 |
| 工作区存储 | 隔离实例已写出 v3 的 `workspace.json`（`defaultEnvironmentId` 与 `environments` 表） |

### 实测证据（DSH 0.4.0-rc.1）

| 项 | 结果 | 依据 |
|---|---|---|
| Host 挂载 | 通过 | 隔离 home 日志：`plugin mounted (autoClean=true, …)`、`panel routes registered` |
| Client bundle | 通过 | `window.__DSH_BOOT__.entries` 含 `@xia-sc/dsh-workspace-integrity`，`release.version` 为 `0.4.0-rc.1` |
| 工作区列表 | 通过 | 已登录页面 `GET /workspace-integrity/api/state` 返回 `default-workspace` 与主目录 `C:\Users\sc\Documents\deepseek-harness\default-workspace`（来自 v3 存储的默认环境） |
| 面板 | 通过 | 会话标签行出现「完整性」；点击后渲染当前会话工作区、模式提示、操作按钮与回滚目录；「换个目录」下拉框列出新版工作区的标题与路径 |
| Agent 工具 | 通过 | 隔离会话中模型按指令调用 `workspace_integrity action=scan path=…\.tmp-verify\sample-ws`，返回「Low 对象的数量是 1」 |
| 引擎链路 | 通过 | 经已登录页面调用 `/fix`（`whatIf: true`）返回 `low=1`、`backupDir=null`、无失败项；真实 `/fix`（`force: true`，仅临时目录）返回 `low=0`、`backupDir=backup-20261228-175925-4688b9`、无失败项；`/verify` 返回 `low=0`；`/rollback` 返回 `restored=2`、`remainingLow=1`、无失败项；再次 `/verify` 回到 `low=1`（恢复原状） |
| 插件设置页 | 通过 | Plugins → 工作区完整性修复显示 `v0.5.1`、运行中；设置表单渲染；修改排除目录并保存后界面显示「已保存到 config.json」，隔离 `config.json` 含 `.tmp-verify`，日志记录 `config saved` |
| 浏览器控制台 | 通过 | 控制台错误 0 条 |
| profile 接受与重载 | 通过 | 用户当前桌面实例（0.4.0-rc.1）的 `list_bundles` 显示本 bundle 为 `0.5.1`、`enabled: true`、`installed: true`、`source: link:E:\dsh\plugin\dsh-workspace-integrity`；`list_plugins` 的 `include:workspace-integrity` 为 `enabled: true`、`fiberPhase: active`；`~/.dsh` 插件日志 09:58Z 记录两次 `plugin mounted` 与 `panel routes registered`（修复后重载） |
| 自动清理 | 通过 | 用户桌面实例日志：`sandbox/mode: full access on E:\dsh\plugin\dsh-workspace-integrity` → `clean finished for E:\dsh\plugin\dsh-workspace-integrity: Low=0`（用户切到完全权限时触发） |

- 隔离测试只作用于隔离 DSH_HOME 与临时目录 `.tmp-verify/sample-ws`；测试产生的回滚记录 `backup-20261228-175925-4688b9` 与临时目录均已清理。用户当前 GUI 未被用于测试；其重载与自动清理记录来自用户自身的模式切换。

### 验证命令

- `node --check index.js client.js routes.js`：全部通过。
- DSH 自带 `semver@7.8.6` 校验新 `engines.dsh`：0.2.3-alpha.2、0.2.3、0.2.9、0.3.0-alpha.1、0.3.0-rc.5、0.3.0、0.3.9、0.4.0-alpha.1、0.4.0-alpha.2、0.4.0-alpha.3、0.4.0-rc.1、0.4.0、0.4.9 为「是」；0.2.3-alpha.1、0.5.0、0.5.1 为「否」。
- Mock Host 脚本验证：旧式 `{ path }`、新式 `{ defaultEnvironmentId }`、缺失环境、无环境字段四种工作区分别得到预期结果（新路径解析成功、旧路径保留、无效项被过滤）；工具参数为原始 JSON Schema；7 条 exact 且 `auth: 'required'` 的路由与 `session/event` 监听注册正常。
