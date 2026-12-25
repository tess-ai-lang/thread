# Tess.Thread 示例项目

基于 Tess.Thread L2 插件（`plugin::tess_thread`）的独立示例项目，拥有独立的 `tess.toml` 清单与单入口源码 `src/main.tess`（子命令切换案例）：

| 子命令 | 说明 |
| --- | --- |
| `info` | 打印包元数据、当前线程 id、逻辑处理器数与单调时钟 |
| `thread [sleep_ms]` | 解析原生 `Sleep`（POSIX 为 `usleep`）地址、启动原生线程并等待/join（默认 50 ms） |
| `mutex` | 互斥锁加锁 / 解锁 / try_lock 自检 |
| `condvar [timeout_ms]` | 条件变量带超时等待与信号自检（默认 20 ms） |
| `rwlock` | 读写锁共享 / 独占模式自检 |
| `semaphore` | 信号量计数、超时与 post 自检 |
| `event` | 手动 / 自动重置事件自检 |
| `atomic` | 原子对象 fetch_add / fetch_sub / exchange / CAS / store / load 自检 |
| `symbol <library> <symbol>` | 解析原生符号地址并打印 |
| `demo` | 依次运行全部自检 |

## 项目结构

```text
examples/
  tess.toml                 独立项目清单（[package]/[build]/[plugins.tess_thread]）
  build.ps1                 构建脚本：校验清单引用的 .tlb 后编译为独立可执行文件
  src/main.tess             单入口示例宿主（子命令切换）
  README.md                 本说明
  libs/tess.thread.0.1.0.tlb 插件专用库（按宿主平台构建；不纳入 Git，需先生成）
  dist/                     构建产物目录（不纳入 Git）
```

## 准备 `.tlb`

`tess.toml` 中 `[plugins.tess_thread]` 引用 `libs/tess.thread.0.1.0.tlb`（tessc 要求 `tlb` 路径相对清单目录且不得含 `..`）。
在仓库根目录执行打包脚本，将产物直接输出到 `examples/libs`：

```powershell
# Windows 宿主（win-x64 后端）
powershell -File build.ps1 -OutputDir examples/libs

# POSIX 宿主（需在 Linux x86-64 宿主上执行）
pwsh -File build.ps1 -Platform posix -OutputDir examples/libs
```

> 也可以直接把仓库根目录 `dist/tess.thread.0.1.0.tlb` 复制到 `examples/libs/`（须与宿主平台一致）。

## 构建可执行文件

```powershell
# 默认输出到 examples/dist/tess_thread_examples.exe（非 Windows 宿主无 .exe 后缀）
powershell -File examples/build.ps1

# 自定义输出目录（相对 examples/ 或绝对路径）
powershell -File examples/build.ps1 -OutputDir dist
```

失败即报错：`tessc` 缺失、清单/源码/`.tlb` 缺失、构建非零退出或未产出可执行文件均直接退出。

## 运行示例

在 `examples` 目录下执行（`tessc` 自动读取同目录 `tess.toml`）：

```bash
tessc run src/main.tess -- info
tessc run src/main.tess -- thread 50
tessc run src/main.tess -- mutex
tessc run src/main.tess -- condvar 20
tessc run src/main.tess -- rwlock
tessc run src/main.tess -- semaphore
tessc run src/main.tess -- event
tessc run src/main.tess -- atomic
tessc run src/main.tess -- symbol kernel32.dll Sleep
tessc run src/main.tess -- demo
```

`demo` 预期输出（线程 id / 时钟 / 并发度随机器变化）：

```text
package     : tess.thread 0.1.0
platform    : win-x64
thread id   : 1234
concurrency : 4
tick ms     : 501823437
spawning native thread for 50 ms
poll wait outcome: timeout
join exit code: 0
thread: ok
try_lock on free mutex: true
mutex: ok
condvar wait_timeout(20 ms) signaled: false
condvar: ok
try_lock_shared: true
try_lock_exclusive: true
rwlock: ok
try_wait after 2 permits: true then false
wait_timeout on empty: false
try_wait after post: true
semaphore: ok
manual event: initial=false after_set=true after_reset=false
auto event consumed after wait: false
event: ok
fetch_add old=10 fetch_sub old=15 exchange old=12
cas ok old=7 cas fail old=9
final value: 42
atomic: ok
demo: ok
```

## 静态检查与格式化

```bash
# 在 examples 目录下
tessc fmt --check src/main.tess
tessc check src/main.tess
```
