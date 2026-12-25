# Tess 项目规范

> 适用范围：Tess 语言 L2 插件库项目及其示例工程（如 `Tess.Net`、`Tess.Http`、`Tess.Thread`）。
> 依据：参考工程 [Tess.Http](https://github.com/tess-ai-lang/http) 与 [Tess.Net](https://github.com/tess-ai-lang/net) 的既有结构，以及 `Tess.Thread` 的实施经验整理。
> 语言与工具链：Tess v0.6.7 手册（以本机 `tessc --version` 为准，当前为 0.6.15）。

---

## 一、项目结构规范

### 1.1 标准目录布局

以「包名 `tess_thread`、插件别名 `tess_thread`、产物 `tess.thread.<version>.tlb`」为例：

```text
<repo>/
├── VERSION                     # 版本号（与 tess.toml [package].version 一致，如 0.1.0）
├── tess.toml                   # 仓库根 L2 插件清单
├── build.ps1                   # 仓库根打包脚本：产出 dist/tess.<name>.<version>.tlb
├── README.md                   # 项目说明、构建、宿主接入、完整导出 API 表、平台说明
├── CLAUDE.md                   # 给 AI/开发者的现状、约束、命令与布局速查
├── LICENSE
├── .gitignore                  # 忽略构建/部署产物与敏感文件
├── doc/
│   ├── Tess开发手册-v0.6.7.md   # 语言与工具链参考手册
│   └── Tess项目规范.md          # 本规范
├── src/<name>/                 # L2 插件源码（<name> 为领域短名，如 http、net、thread）
│   ├── tess.<name>.tess        # 插件根模块与扁平导出层（[lib] root 与 .tlb 入口）
│   ├── <domain>.tess           # 纯逻辑层（无 extern，可直接单测）
│   ├── ...                     # 封装层（按职责拆分，如 sync.tess / worker.tess / client.tess）
│   ├── win.tess                # Windows 后端（kernel32 等系统库）
│   └── posix.tess              # POSIX 后端（libc / pthread 等）
├── tests/
│   ├── <name>_logic_test.tess      # 纯逻辑层单元测试（tessc test，直接导入源码）
│   ├── <name>_backend_test.tess    # 封装层 + 宿主后端实测（tessc test）
│   └── <name>_plugin_smoke.tess    # 插件导出层冒烟校验（tessc run，覆盖全部导出）
├── examples/                   # 独立示例工程（自带 tess.toml 与 build.ps1）
│   ├── tess.toml
│   ├── build.ps1
│   ├── README.md
│   ├── src/main.tess           # 单入口 + 子命令切换案例
│   ├── libs/                   # 放置示例引用的 .tlb（不纳入 Git）
│   └── dist/                   # 示例可执行产物（不纳入 Git）
├── dist/                       # 根构建产物 .tlb（不纳入 Git）
├── output/                     # 临时校验输出（不纳入 Git）
├── libs/                       # 外部依赖 .tlb（如需静态合并其他插件，按需提交）
└── .claude/                    # EAZY.RAG 项目协作技能（不随任务修改）
```

### 1.2 分层与依赖方向

- **单向无环依赖**：纯逻辑层 ← 控制块/句柄层 ← 封装层（按职责拆分）← 插件根导出层；平台后端只依赖纯逻辑层。
- **纯逻辑层**（`<domain>.tess`）：只含平台无关逻辑（布局常量、错误消息构造与判定、结果码映射、原生内存/UTF-8 工具等），**不声明 `extern`**，保证无平台依赖即可用 `tessc test` 覆盖。
- **平台后端**（`win.tess` / `posix.tess`）：
  - 两后端必须保持**完全一致的公开 API 签名与语义**；
  - 源码默认 `import "win.tess" as backend;`，POSIX 构建时在暂存目录用 `posix.tess` 覆盖 `win.tess` 并替换平台字面量，仓库不维护重复后端副本；
  - 系统调用全部经 `extern fn` / `extern "库名" fn` 声明，只能在 `unsafe { ... }` 内调用；
  - 签名仅允许 `Int` / `Float64`（返回可为 `Unit`），不可变参、不可传回调/String/结构体。
- **封装层**：按职责拆分（如 `sync.tess` 同步原语、`worker.tess` 线程管理、`client.tess`/`server.tess` 网络角色），统一处理参数校验、句柄校验、错误类别与资源生命周期。
- **插件根导出层**（`tess.<name>.tess`）：
  - 导出函数只用 **FFI 安全类型**：`&String`、`&[UInt8]`、`String`、`[UInt8]`、`Int`、`Bool`、`Unit`、`Result<String|Int|Unit|Bool, Error>`；`Result<[UInt8], Error>` 与结构体/枚举不可导出；
  - `&String` / `&[UInt8]` 参数先复制为本地值再下传；
  - 函数参数名不得与函数名相同；
  - 导出函数 `pub fn` 集合必须与 `tess.toml` 的 `[lib.exports]` **一一对应**。

### 1.3 命名与元数据约定

| 项目 | 约定 | 示例（Tess.Thread） |
| --- | --- | --- |
| 包名 `[package].name` | `tess_<name>`（下划线） | `tess_thread` |
| 插件别名 `[plugins.<alias>]` | `tess_<name>` | `tess_thread` |
| 产物文件名 | `tess.<name>.<version>.tlb`（点分隔） | `tess.thread.0.1.0.tlb` |
| 源码目录 | `src/<name>/` | `src/thread/` |
| 导出符号 | `tess_<name>_<fn>` | `tess_thread_mutex_lock` |
| 根模块 `package_name()` | `tess.<name>`（点分隔） | `tess.thread` |
| 根模块 `package_version()` | 与 `VERSION`、`tess.toml` 一致 | `0.1.0` |
| 根模块 `package_platform()` | `win-x64` / `posix-x64`（POSIX 构建脚本替换字面量） | `win-x64` |
| 测试文件 | `<name>_logic_test.tess` / `<name>_backend_test.tess` / `<name>_plugin_smoke.tess` | 同左 |
| 示例包名 | `<pkg>_examples` | `tess_thread_examples` |

### 1.4 清单（`tess.toml`）规范

```toml
[package]
name = "tess_thread"
version = "0.1.0"

[lib]
kind = "cdylib"
root = "src/thread/tess.thread.tess"
abi = "c"
abi-version = 1

[lib.exports]
mutex_create = { symbol = "tess_thread_mutex_create" }
# ... 每个根模块 pub fn 一项，键名与函数名一致

[build]
plugin-mode = "static"

[plugins.tess_thread]
tlb = "dist/tess.thread.0.1.0.tlb"
```

- `[lib] root` 指向插件根模块；`[lib.exports]` 必须完整覆盖根模块 `pub fn`（增删函数时同步维护）。
- `[plugins.<alias>].tlb` 路径**相对清单目录且不得含 `..`**。
- 依赖其他插件时使用 `[plugins.<dep>]` + `tlb` + `export = "static"`，并把对应 `.tlb` 放在仓库 `libs/` 下；宿主清单与仓库清单的依赖声明需保持一致（参见 Tess.Http 的 `tess_net` 静态合并方案）。
- v0.6.7 起 `[plugins.*]` 已移除 `path` 字段（出现报 `E9004`），改用 `source` 或 `tlb`。

### 1.5 构建脚本（`build.ps1`）规范

- 位于仓库根目录，参数建议：`-SourceDir`（默认 `src/<name>`）、`-OutputDir`（默认 `dist`）、`-Platform`（`win|posix`，默认宿主平台）。
- 从 `tess.toml` 读取 `[package].version` 生成产物文件名；产物输出目录自动创建。
- 每一步执行前打印原始命令文本（`> ...` 回显），任何失败立即 `throw` 终止。
- Windows 后端：在仓库根直接以 `tessc build --plugin-mode=dynamic -o <tlb> <source>` 构建，路径使用相对仓库根的路径（与清单匹配）。
- POSIX 后端：在系统临时目录暂存源码，复制 `posix.tess` 覆盖 `win.tess`，替换根模块中的平台字面量 `return "win-x64";` → `return "posix-x64";`，改写暂存清单的 `tlb` 后构建，最后移动产物到输出目录；`finally` 中清理暂存目录，**不得把暂存文件写进仓库**。
- 脚本写文件统一使用 **UTF-8 无 BOM**（`New-Object System.Text.UTF8Encoding($false)`）。
- 示例构建脚本 `examples/build.ps1`：校验清单引用的 `.tlb` 存在后，在 `examples/` 目录以 `tessc build --plugin-mode=static` 编译 `src/main.tess`，产物输出到 `examples/dist/<包名>[.exe]`，同样逐步打印命令、失败即退出。
- 示例 `.tlb` 放置约定：仓库根 `build.ps1 -OutputDir examples/libs`，示例清单写 `tlb = "libs/tess.<name>.<version>.tlb"`。

### 1.6 测试规范

- **纯逻辑层测试**（`tests/<name>_logic_test.tess`）：`tessc test`，直接 `import "../src/<name>/<domain>.tess"`，不依赖平台后端与插件清单；覆盖错误消息/谓词、结果码、字符串/字节工具、布局常量不变量等。
- **封装层 + 后端测试**（`tests/<name>_backend_test.tess`）：`tessc test`，直接导入封装层源码（经默认 `win.tess` 后端）；覆盖全部公开 API 的正向行为、边界参数、错误类别、句柄关闭/类型不匹配检测，以及真实 OS 行为（如用 `symbol_address` 解析 `kernel32!Sleep` 启动原生线程验证等待/join）。
- **插件导出层冒烟**（`tests/<name>_plugin_smoke.tess`）：`tessc run`（`tessc test` 不加载宿主插件清单），`import plugin::<alias>;`，必须**覆盖根模块全部导出**（含元数据、错误判定、各功能 API 的成功与错误路径）。
- 测试文件内辅助函数约定命名为 `expect_*` / `expect_err_*`（解包 `Result` 或断言必错并返回错误消息）；成功路径打印一行 `<name> plugin smoke: ok`。
- `tessc test` 环境注意：跨模块 `pub const` 直接参与二元比较可能触发 MIR `E4008`，先绑定为带类型的局部变量（`let x: Int = pure::CONST;`）再比较。

### 1.7 示例工程规范

- `examples/` 持有独立 `tess.toml`（`[package].name = "<pkg>_examples"`、`[build] plugin-mode = "static"`、`[plugins.<alias>] tlb = "libs/..."`）。
- 单入口 `examples/src/main.tess`，通过 `std::cli::args()` 做子命令切换；每个子命令对应一个功能演示，另提供 `demo` 一次跑完全部自检并输出 `<name>: ok`。
- `examples/README.md` 列出子命令表、目录结构、`.tlb` 准备、构建命令、运行命令与 `demo` 预期输出。
- 示例需要平台差异（如线程入口符号 `kernel32!Sleep` vs `libc.so.6!usleep`）时，基于 `package_platform()` 在源码内分支处理。

### 1.8 文档规范

- **README.md**：项目定位与能力清单、**设计边界与已知限制**、与参考工程的关系、目录结构、构建（参数表、平台说明）、宿主接入（`tess.toml` + 示例源码）、测试与示例命令、**完整导出 API 表**（按元数据/错误判定/各功能分组，列出函数签名与语义）、平台与语义说明。
- **CLAUDE.md**：Project overview、Reference documentation、Current state（每个源码文件职责、测试、工具链版本与验证程度）、Important constraints（语言/运行时/FFI/平台坑点）、Commands（可复制执行）、Layout and conventions。
- **examples/README.md**：子命令表、结构、准备 `.tlb`、构建、运行、预期输出、检查/格式化。
- 错误消息统一 `{kind}: {detail}` 前缀，并保证 `is_<kind>` 类判定函数与之一致；时间参数约定（如 `timeout_ms < 0` 无限等待、`0` 立即轮询）必须写进 README。

### 1.9 工具链与验证闭环

每次改动后按顺序执行：

```bash
tessc fmt src tests examples/src                         # 规范化（格式化输出即唯一规范格式）
tessc check --diagnostics=json src/thread tests examples/src   # 静态检查（根清单引用的 .tlb 需已构建）
tessc test --format=json tests/<name>_logic_test.tess
tessc test --format=json tests/<name>_backend_test.tess
powershell -File build.ps1                               # 构建 .tlb
powershell -File build.ps1 -Platform posix               # 校验 POSIX 后端可编译（在 Linux 宿主实测）
tessc run tests/<name>_plugin_smoke.tess                 # 插件导出层冒烟
powershell -File build.ps1 -OutputDir examples/libs && powershell -File examples/build.ps1
examples/dist/<pkg>_examples.exe demo                    # 示例端到端
tessc fmt --check src tests examples/src
```

- 退出码：`0` 成功；`1` 编译错误 / 测试失败；`2` 参数、IO 或工具链错误。
- 诊断按稳定错误码（`E1xxx`–`E9xxx`、`R1xxx`）修复，不靠猜测；`tessc check` 在 `tess.toml` 引用尚未生成的 `.tlb` 时会报 `E9007`，先构建或使用暂存清单校验。
- `tessc build`/`run` 只接受单个文件；`check`/`test`/`fmt`/`doc` 接受文件或目录。

### 1.10 Tess 语言与插件常见坑点

- 语句必须以 `;` 结尾（块语句 `if`/`while`/`match` 的 `}` 之后不加 `;`；`unsafe { ... };` 加 `;`）；条件必须加括号；函数必须有显式 `return`；空块 `{ }` 非法。
- `where` 是保留字（泛型约束），不能用作变量名；无 `format!(...)`，用 `format(...)`。
- 无隐式类型转换；`&T` 只能用于函数参数且只能借用局部变量，字面量需先绑定局部变量。
- 无函数指针 / 闭包；`extern fn` 参数只支持 `Int` / `Float64`。若以「原生函数地址 + Int 参数」回调操作系统（如线程入口），须明确 Tess 运行时单线程边界：**工作线程上不得执行 Tess 代码或触发 Tess 内存分配**。
- Windows 侧 `Interlocked*` 在 kernel32/ntdll/kernelbase 均未导出，不要声明；POSIX 侧 `memset` 是 `unsafe` 内建，不可再 `extern fn memset`。
- 多模块常量运算在 MIR 阶段可能无法推导类型：避免「两个编译期常量做二元运算」（如 `CONST_A | CONST_B`），改用单一常量或带类型局部变量。
- 插件导出层 `tessc build --plugin-mode=dynamic` 的输入路径须与清单 `[lib] root` / `[plugins.<alias>].source` 匹配。

---

## 二、Git 注意事项

### 2.1 分支策略

- **除非用户明确要求，不得自行创建新分支**；提交直接落在当前分支（默认 `main`）。
- 若已有特性分支需要合入：在 `main` 上使用快进合并 `git merge --ff-only <branch>`，合并完成后删除该分支（`git branch -d <branch>`）。
- 合并/提交前先确认工作区干净（`git status --short`）与分支状态（`git branch -vv`）。

### 2.2 提交时机与信息

- 仅在用户要求时提交；不要自动提交或推送。
- 提交前先自检：`tessc fmt --check`、`tessc check`、`tessc test`、插件冒烟与示例 `demo` 均通过；确认 `git status --short --untracked-files=all` 中**没有构建产物与敏感文件**。
- 提交信息使用清晰英文祈使句标题（如 `Implement Tess.Thread multithreading L2 plugin`），正文可用条目说明改动范围。
- 提交信息末尾应保留 AI 协作署名行（如 `Co-Authored-By: Claude Code <noreply@anthropic.com>`）。
- 提交前按文件名显式 `git add`（或确认 `git status` 后 `git add -A`），避免误加入产物目录。

### 2.3 禁止提交的内容（必须被 `.gitignore` 忽略）

| 路径/文件 | 原因 |
| --- | --- |
| `.mcp.json` | 含 EAZY.RAG MCP 鉴权令牌，**绝不提交** |
| `.claude\settings.*.json` | 本地工具链/权限设置 |
| `.vs/` | IDE 本地设置 |
| `dist/`、`examples/dist/` | 构建产物（`.tlb`、可执行文件） |
| `output/` | 临时校验输出 |
| `*.exe`、`demo/**/*.exe` | 可执行产物 |
| `examples/*.tlb`、`examples/libs/*.tlb` | 示例引用的 `.tlb` 副本（由 `build.ps1` 生成） |
| `compiler/target/`、`compiler-tess/build/` | 编译器构建产物 |
| `runtime/prebuilt/` | 运行时预编译归档（按需从发布包获取） |
| `deploy/debain/packages`、`deploy/win64/packages` | 平台部署打包产物 |

- `.gitignore` 中 `deploy/debain/packages` 的拼写按仓库历史原样保留（不是 `debian`），依赖它时保持一致。
- 构建脚本的暂存目录必须位于系统临时目录（`finally` 中清理），不得写入仓库；仓库 `libs/` 只放需被清单引用的依赖 `.tlb`（提交决策见各仓库现状，如 Tess.Http 提交 `libs/tess.net.0.1.0.tlb`，Tess.Thread 无外部依赖）。

### 2.4 协作与修改边界

- `.claude/skills/eazy-rag-*` 与 MCP 配置属于项目协作工具，非任务需要不得修改。
- 不要修改或删除他人/历史文档（`doc/Tess开发手册-v0.6.7.md` 等），新增规范独立成文。
- 新增项目规范或约束变更时，同步更新本文件、`README.md` 与 `CLAUDE.md`，保持三处描述一致。
- Windows 下提交时 Git 可能提示 `LF will be replaced by CRLF`（`core.autocrlf` 行为），属正常提示；仓库内 `.tess` 文件统一 UTF-8 无 BOM，格式化以 `tessc fmt` 输出为准。
- 文档先于或随实现一并提交：新增源码目录、测试、示例、构建产物时，同步维护 `README.md` 的目录结构与 API 表。
