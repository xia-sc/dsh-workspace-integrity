# @xia-sc/dsh-workspace-integrity

Windows 专用的 DSH 插件包：修复 DSH `workspace-write` 沙箱遗留在工作区上的 **Low 完整性标签**，并提供一个中文的「完整性」面板、`workspace_integrity` agent 工具、回滚记录与自动清理。

- npm 包名：`@xia-sc/dsh-workspace-integrity`
- 插件注册名：`@xia-sc/dsh-workspace-integrity`
- 界面语言：默认中文
- 平台：仅 Windows

## 它解决什么问题

在 Windows 上，DSH 的 `workspace-write` 沙箱会把工作区根目录（以及整棵树）的强制完整性标签设为 **Low**。会话结束后标签仍留在文件系统上，从该目录启动的程序会以 Low 完整性运行，常见表现为：

- 配置目录写不进去、托盘图标不显示；
- SmartScreen 弹窗、Electron 应用启动崩溃；
- 沙箱结束后仍有 `S-1-4-*` 沙箱权限项与 Everyone 删除拒绝项残留，导致删除工作区文件被拒。

插件把同一套修复操作放在三个入口：自动清理、界面面板、agent 工具，三者共用一份宿主实现，行为一致。

## 功能一览

| 能力 | 说明 |
|---|---|
| 自动清理 | 会话切到 `danger-full-access` 时，对会话**当前**工作区执行一次标签恢复；根已是 Medium 时幂等跳过 |
| 完整性面板 | 会话头部 View 标签行里的「完整性」，直接扫描 / 修复 / 校验 / 回滚，默认中文 |
| agent 工具 | `workspace_integrity`，支持 `scan` / `fix` / `verify` / `rollback` / `records` |
| 回滚记录 | 修复前保存根目录 DACL 与命中对象，可整条回滚；记录标注来源（自动 / 手动 / 工具）与是否预扫 |
| 安全门禁 | 调用方会话仍是 `workspace-write` 时拒绝修复，除非显式 `force` |
| 并发保护 | 同一工作区在进程内与跨进程都只允许一个修复（独占锁文件） |
| 状态可查 | 面板显示该工作区「上次清理」时间与来源，自动清理后不再显示「未扫描」 |
| 冷却持久化 | 60 秒清理冷却写入 `%DSH_HOME%\dsh-workspace-integrity\workspace-integrity.state.json`，插件重载后不重复触发 |
| 预演 | 工具 `whatIf: true` / 脚本 `-WhatIf`：只返回计划，不写记录、不改任何 ACL |
| 对象 DACL 回滚 | `removeAces` 在删除前保存每个受影响对象的 DACL，回滚时逐对象恢复 |
| 危险路径防护 | 拒绝盘根、`%SystemRoot%`、`%ProgramFiles%`、`%ProgramData%`、用户目录根；脚本侧同样拒绝 |
| 扫描范围排除 | 默认跳过 `.git`/`.hg`/`.svn`，可按目录名或相对路径前缀配置；被排除目录在结果与记录中计数 |
| 插件详情页设置 | 在 **Plugins** 页本插件的详情页里编辑自动清理、扫描范围与排除目录，保存后写入 `config.json` 并立即生效 |

## 兼容性

DSH 兼容范围由 `package.json` 的 `engines.dsh` 声明：`^0.2.3-alpha.2 || ^0.3.0-0 || ^0.4.0-0`，覆盖 0.2.3、0.3.x 与 0.4.x。0.4.0 起 DSH 移除了 `Workspace.path`，插件改为读取工作区默认环境的主目录（`workspaceRegistry.environments.mainDirectory`），旧版 DSH 继续走 `Workspace.path`。0.4.0-rc.1 已实跑验证插件挂载、`/state` 工作区列表、完整性面板、插件设置页、`workspace_integrity` 工具以及修复/校验/回滚引擎。DSH 会在安装或启动时拒绝加载不满足该范围的插件；各版本段的验证状态与依据见 [DSH 兼容矩阵](docs/COMPAT-MATRIX.md)。

## 安装

### 从 npm 安装（推荐）

DSH 已连接 npm 时，直接以包名安装：

```js
plugin_manager({ action: 'install_bundle', target: '@xia-sc/dsh-workspace-integrity' })
```

也可以在 **Plugins → 添加插件** 中填入同样的包名。

### 从本地目录安装（开发）

```js
plugin_manager({ action: 'install_bundle', target: 'E:\\path\\to\\dsh-workspace-integrity' })
```

本地目录安装会链接整个目录，修改后需要重启 `dsh`（或让插件管理器重载）才能加载新的宿主模块与浏览器端 bundle。

### 启用与语言

安装后插件默认启用。面板与插件详情使用包内 `locale/zh.json`、`locale/en.json` 的元数据；**面板正文固定使用中文**，不随宿主或浏览器语言切换。

## 使用

### 完整性面板

1. 打开任意会话，在头部标签行（对话 / 轨迹 / …）选择 **完整性**。
2. 面板默认打开**当前会话的工作区**（跟随 `working_directory` 的切换）。
3. 点击 **扫描**（只读）查看 Low 对象、`S-1-4` 沙箱权限项与 Everyone 删除拒绝项。
4. 点击 **修复** 需要二次确认（4 秒内再次点击）；修复前若会话仍是 `workspace-write`，按钮会变成「仍要修复（会中断本会话写入）」，需要第三次确认。
5. **回滚记录** 列出 `%LOCALAPPDATA%\dsh-workspace-integrity\backup-*`，按记录恢复根 DACL 与 Low 标签。

面板会显示该工作区最近一次清理：`上次清理 · <时间> · 自动清理 / 手动修复 / 工具修复`。自动清理过的记录在列表中显示「自动清理（未预扫）」，其 Low 数量是未知（`null`）而不是 0。

### agent 工具

```text
workspace_integrity action=scan    path=E:\my-workspace
workspace_integrity action=fix     path=E:\my-workspace
workspace_integrity action=verify  path=E:\my-workspace
workspace_integrity action=records
workspace_integrity action=rollback backupDir=C:\Users\me\AppData\Local\dsh-workspace-integrity\backup-...
```

参数说明：

| 参数 | 说明 |
|---|---|
| `path` | 绝对工作区路径；省略时取调用会话的当前工作区 |
| `removeAces` | 同时删除非继承的 `S-1-4-*` ACE 与 Everyone 删除拒绝项；默认取插件配置 |
| `allFiles` | 扫描所有文件，而不只是常见可执行扩展名 |
| `excludeDirs` | 本次跳过的目录名（任意层级）或相对路径前缀数组；默认取插件配置 |
| `fast` | 跳过预扫，只递归重置根标签；自动清理使用，**不会删除 ACE** |
| `force` | 会话仍是 `workspace-write` 时强制修复；会让该会话失去工作区写权限且 DSH 不会恢复 |
| `whatIf` | 只返回计划，不写回滚记录、不改 ACL |

### 插件设置（插件详情页）

打开 **Plugins** 页，点开 **工作区完整性** 的详情页：描述与插件行之间就是设置表单，可以开关自动清理、扫描所有文件、修复时删除沙箱权限项，并编辑排除目录（逗号或换行分隔）。点 **保存设置** 写入 `%DSH_HOME%\dsh-workspace-integrity\config.json`，自动清理、完整性面板与 `workspace_integrity` 工具立即使用新值，不需要重启。表单底部显示当前生效的配置文件路径。

### 回滚记录与状态文件

- 回滚记录：`%LOCALAPPDATA%\dsh-workspace-integrity\backup-*`
- 跨进程锁：`%LOCALAPPDATA%\dsh-workspace-integrity\locks\*.lock`（陈旧锁 10 分钟后可被抢占）
- 插件数据目录：`%DSH_HOME%\dsh-workspace-integrity\`
  - 配置：`config.json`（不存在时首次挂载自动生成默认值）
  - 冷却状态：`workspace-integrity.state.json`
  - 日志：`workspace-integrity.log`

## 配置项

插件配置放在 `%DSH_HOME%\dsh-workspace-integrity\config.json`，首次挂载时自动生成：

```json
{
  "autoClean": true,
  "removeAces": false,
  "scanAllFiles": false,
  "excludeDirs": [".git", ".hg", ".svn"]
}
```

配置优先级从低到高：内置默认值 → profile 里 `cordis.patch.yml` 的插件 `config` → 数据目录的 `config.json`。平时在插件详情页修改，或直接编辑 `config.json`；`cordis.patch.yml` 只负责把插件插入 loader 树，不再写 `config`，避免两处配置互相覆盖。在详情页保存立即生效；手工改文件后重启 DSH（或重载插件）生效。

| 配置项 | 默认 | 说明 |
|---|---|---|
| `autoClean` | `true` | 会话切到 `danger-full-access` 时自动清理当前工作区 |
| `removeAces` | `false` | 修复时同时删除非继承的 `S-1-4-*` ACE 与 Everyone 删除拒绝项；会削弱仍在使用的沙箱 |
| `scanAllFiles` | `false` | 扫描所有文件，而不是只扫描常见可执行扩展名 |
| `excludeDirs` | `['.git', '.hg', '.svn']` | 跳过这些目录（按目录名匹配任意层级，或按相对根的路径前缀匹配）；根目录仍会检查 |

面板会以这些值作为初始勾选状态，单次操作可以覆盖，但不会写回配置；面板底部会显示当前生效的配置文件路径。

## 行为与设计

- **自动清理**：监听 `sandbox/mode` 事件；根标签已是 Medium 时幂等跳过，不扫描、不写记录、不遍历整棵树。
- **目录一致**：自动清理、面板、工具都通过同一个 `sessionWorkspace()` 取目录（`working_directory` 优先，回退会话启动目录）。
- **幂等**：手动修复在「不删 ACE 且根非 Low」时直接返回「未改动」；`-Fast` 与 `-RemoveAces` 不能组合（fast 不预扫），脚本直接拒绝，宿主会把 fast 路径的 `removeAces` 显式降级并给出 warning。
- **模式门禁**：`fix` 在调用方会话为 `workspace-write` 且未传 `force` 时被宿主拒绝，面板的「仍要修复」正是知情覆盖。
- **锁**：`fix`、`rollback`、自动清理共用按工作区的锁（进程内 Map + 跨进程锁文件）；直接运行脚本时另有独立的 `.lock` 互斥。
- **失败即停**：标签恢复失败或根仍为 Low 时不会继续删除 ACE，并把 `acesSkipped` 写进结果与记录。
- **复扫判定**：非 fast 修复只有在复扫 `low`、`sandboxSid`、`everyoneDeny` 都为 0 时才报成功；扫描截断也会判为未完成。
- **记录诚实**：回滚记录写入 `requestedRemoveAces`/`removeAces`/`fast`/`trigger`/`truncated`/`removedAces`/`acesSkipped`/`ok`，删除前保存每个受影响对象的 DACL。
- **扫描范围**：`excludeDirs` 在进入子树前生效，被排除目录不计数、不入命中、也不会被删除；scan/verify/fix 的结果与 manifest 记录 `excluded` 数量与前 20 条样本。根目录自身始终检查。
- **截断与显示**：`MaxObjects` 只统计实际扫描对象；截断时 `truncated=true`，`verify`/`fix` 判为未完成。面板命中列表最多渲染 500 条，超出时提示「仅显示前 N 条」，与引擎截断区分。

## 已知限制

- **仅 Windows**：修改强制标签需要 `WRITE_OWNER` 或 `SeRelabelPrivilege`；属主是 Administrators 的盘根目录会返回 Access denied，需要管理员 shell。
- **不要在 `workspace-write` 会话仍在写工作区时修复**：沙箱内的 Low 令牌需要 Low 标签才能写，提前改成 Medium 会让该会话失去写权限；自动清理只在切到 `danger-full-access` 后触发。
- **DSH 不会重新打标**：工作区授权按 provider 生命周期缓存，修复后继续用 `workspace-write` 的会话会一直写失败，直到重启 DSH 或换工作区。
- **幂等跳过**：手动修复会先扫描子树，只有整树都没有 Low 时才跳过；根是 Medium 但子对象仍有 Low 时会继续修复。`fast` 自动清理不预扫，只按根判断，子对象残留需要手动修复。
- **`removeAces` 会改 DACL**：只删除符合 DSH 沙箱形状的显式 ACE（`S-1-4-x-y` / `S-1-4-x-y-1` allow，`GRANT_MASK`，OI|CI；Everyone 的 `FILE_DELETE_CHILD` deny，CI），继承项留给父级。删除前保存对象 DACL，回滚可恢复；仍可能让受限进程恢复删除工作区外文件的能力，只在确实要交还目录时使用。
- **回滚记录**：保存根 DACL，并在删除 ACE 前保存每个受影响对象的 DACL；`rollback` 恢复两者并复扫 `remainingLow`。0.4.0 之前的旧记录没有对象 DACL，那些删除无法回滚。
- **自动清理不会删 ACE**：自动路径固定 `removeAces: false`；即使配置开了 `removeAces`，fast 也不会删除，日志会说明。
- **排除目录不会被清理**：`excludeDirs` 中的目录既不扫描也不删除，结果与记录用 `excluded` 标记；不要把「被跳过」当成「已修复」。
- **截断与失败**：`MaxObjects` 截断时结果标记 `truncated` 且 `ok=false`，只修复已扫描对象；标签恢复失败、根仍 Low、DACL 不可读都会让本次修复不报成功。
- **危险路径**：盘根、`%SystemRoot%`、`%ProgramFiles%`、`%ProgramData%`、用户目录根默认拒绝；脚本侧只有显式 `-AllowDangerousRoot` 才能越过。
- **编码**：脚本保存为 UTF-8 with BOM，并去除了依赖本地代码页的中文文本匹配；`icacls` 失败只按退出码判断。
- **权限**：插件自身不提权，也不会关闭沙箱。

## 开发

### 目录结构

```text
.
├── index.js                 # 宿主插件：工具、共享操作、自动清理、路由挂载
├── routes.js                # 面板使用的同源 JSON 路由
├── client.js                # 浏览器端：完整性面板（默认中文）
├── cordis.patch.yml         # bundle 的 Loader patch（只插入插件，配置在 config.json）
├── scripts/Repair.ps1       # ACL 引擎（扫描 / 修复 / 校验 / 回滚 / 记录）
├── locale/{zh,en}.json      # 插件显示名与描述
├── docs/DETAIL.md           # 行为细节文档
├── icon.svg
├── RISKS.md                 # 风险清单与修复记录
└── .github/workflows/publish.yml  # npm OIDC 发布
```

### 本地校验

```powershell
node --check index.js
node --check client.js
node --check routes.js
npm pack --dry-run
```

`npm pack --dry-run` 会列出实际发布内容，确认 `scripts`、`locale`、`docs`、`icon.svg`、`LICENSE` 与宿主文件都在 `files` 里。

### 发布（GitHub Actions + npm OIDC）

发布流水线：`.github/workflows/publish.yml`，触发条件为 **GitHub Release published** 或手动 `workflow_dispatch`。整个流程不使用 `NPM_TOKEN` 或任何 npm 凭据，只通过 npm Trusted Publishing（OIDC）换取短期发布权限。

workflow 的关键设置：

```yaml
permissions:
  contents: read
  id-token: write
```

npm 端（需要你本人配置）填写：

| 字段 | 值 |
|---|---|
| Package name | `@xia-sc/dsh-workspace-integrity` |
| Repository | `xia-sc/dsh-workspace-integrity` |
| Workflow filename | `publish.yml` |
| Environment | 留空（workflow 未指定 environment） |

配置位置：npm 包页面 → **Settings → Publishing access → Trusted publishers → Add a publisher → GitHub Actions**。

首次发布提示：如果 npm 上还没有这个包，Trusted Publisher 设置页可能不存在，需要先用 `npm publish --access public` 手动发布一次（本地 `npm login`），或先创建一个同名占位包，再切换到 OIDC。

发布前在本地确认：

1. `package.json` 的 `name` 是 `@xia-sc/dsh-workspace-integrity`；
2. `package.json` 的 `version` 已递增；
3. `node --check` 与 `npm pack --dry-run` 通过；
4. 在 GitHub 上创建 Release（tag 与版本一致）。

## 许可证

MIT，见 [LICENSE](LICENSE)。
