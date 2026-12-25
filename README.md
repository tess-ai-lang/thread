# Tess.Thread — Tess 语言多线程能力封装插件

以 **L2 插件包**（`tess.thread` `.tlb`）形式发布的 Tess 语言线程库，参考 [Tess.Http](../http) 的工程结构（清单 / 分层源码 / 构建脚本 / 测试 / 示例 / 文档），采用与 [Tess.Net](../net) 一致的双平台后端（`win.tess` / `posix.tess`），提供操作系统级多线程能力封装：

- **线程管理**：以原生入口地址 + 参数创建线程（`thread_spawn`）、等待（`thread_wait`）、join 返回退出码（`thread_join`）、读取退出码（`thread_exit_code`）、detach（`thread_detach`）、关闭（`thread_close`）
- **线程工具**：`thread_sleep_ms`、`thread_yield`、`thread_current_id`、`thread_hardware_concurrency`、`thread_tick_ms`
- **原生符号解析**：`symbol_address(library, symbol)` 解析原生函数地址（可作为线程入口或用于动态互操作）
- **互斥锁**：`mutex_create` / `mutex_lock` / `mutex_try_lock` / `mutex_unlock` / `mutex_close`
- **条件变量**：`condvar_create` / `condvar_wait` / `condvar_wait_timeout` / `condvar_signal` / `condvar_broadcast` / `condvar_close`
- **读写锁**：`rwlock_create` / `rwlock_lock_shared` / `rwlock_try_lock_shared` / `rwlock_unlock_shared` / `rwlock_lock_exclusive` / `rwlock_try_lock_exclusive` / `rwlock_unlock_exclusive` / `rwlock_close`
- **信号量**：`semaphore_create` / `semaphore_wait` / `semaphore_try_wait` / `semaphore_wait_timeout` / `semaphore_post` / `semaphore_close`
- **事件**：`event_create(manual_reset, initial_state)` / `event_set` / `event_reset` / `event_wait` / `event_wait_timeout` / `event_close`
- **原子对象**：`atomic_create` / `atomic_load` / `atomic_store` / `atomic_fetch_add` / `atomic_fetch_sub` / `atomic_exchange` / `atomic_compare_exchange` / `atomic_close`
- **统一错误处理**：错误消息带类别前缀（`invalid argument:` / `closed:` / `timeout:` / `out of memory:` / `deadlock:` / `wait failed:` / `native error:` / `not found:` / `permission denied:`），提供 `is_invalid_argument` 等判定函数
- **等待结果码**：0 = signaled、1 = timeout、2 = error，提供 `wait_outcome_text` / `wait_outcome_is_signaled` / `wait_outcome_is_timeout`

## 设计边界（重要）

Tess 当前为**单线程模型**：运行时分配器无线程安全保证，ARC 引用计数非原子，且语言没有函数指针 / 闭包，`extern fn` 参数仅支持 `Int` / `Float64`。因此本库的安全模型是：

1. **不在工作线程上执行 Tess 代码**。线程入口只接受原生函数地址（`Int`，通常由 `symbol_address` 解析得到），线程参数为单个 `Int`。Tess 侧所有调用（创建、等待、加锁、取消等）都在宿主调用线程中完成。
2. 库只管理**原生控制块与原生同步对象**，供宿主与外部原生线程 / 原生库协作；多线程同步、线程生命周期与退出码均来自操作系统原语。
3. **原子对象**由原生互斥锁保护的 `Int` 单元实现（Windows 未导出 `Interlocked*`，POSIX 侧保持同等语义），跨平台语义一致；高频竞争场景请直接使用互斥锁或外部原生原子。
4. 条件变量等待超时后互斥锁仍被重新持有（与 OS 语义一致）；`timeout_ms < 0` 表示无限等待、`0` 表示立即轮询。

## 与 Tess.Http / Tess.Net 的关系

- 工程结构（`tess.toml` / `VERSION` / `build.ps1` / `src/thread/` / `tests/` / `examples/` / `README.md`）与 **Tess.Http** 保持一致。
- 双平台后端（`win.tess` 使用 kernel32、`posix.tess` 使用 libc/pthread，默认 `import "win.tess"`，POSIX 构建时暂存替换）与 **Tess.Net** 保持一致。
- 与 http 不同，本库**没有外部 `.tlb` 插件依赖**（不依赖 Tess.Net），产物 `tess.thread.<version>.tlb` 直接自包含。

## 目录结构

```text
VERSION                       版本号（0.1.0）
tess.toml                     仓库根 L2 插件清单（[package]/[lib]/[lib.exports]/[build]/[plugins.tess_thread]）
build.ps1                     打包脚本：win 直接构建 / posix 暂存替换后端与平台字面量后构建（逐步打印命令）
src/thread/
  tess.thread.tess            插件根模块与扁平导出层（[lib] root 与 .tlb 入口，含版本/平台字面量）
  thread.tess                 纯逻辑层（控制块布局常量、错误消息与判定、等待结果码、原生内存/UTF-8 工具，无 extern）
  handle.tess                 控制块管理（分配/校验/魔数/关闭标记/释放）
  sync.tess                   同步原语封装（互斥锁/条件变量/读写锁/信号量/事件/原子对象）
  worker.tess                 线程管理封装（spawn/wait/join/exit_code/detach/close、工具、symbol_address）
  win.tess                    Windows 后端（kernel32.dll，CRITICAL_SECTION/CONDITION_VARIABLE/SRWLOCK/Semaphore/Event/CreateThread）
  posix.tess                  POSIX 后端（libc.so.6 / glibc pthread：pthread_*/sem_*/clock_gettime/nanosleep/dlopen）
dist/
  tess.thread.0.1.0.tlb       插件专用库（不纳入 Git）
tests/
  thread_logic_test.tess      纯逻辑层单元测试（tessc test，直接导入源码）
  thread_backend_test.tess    封装层与 Windows 后端实测（tessc test，含真实原生线程）
  thread_plugin_smoke.tess    插件导出层冒烟校验程序（tessc run）
examples/
  tess.toml                   独立示例项目清单（[plugins.tess_thread] 引用 libs/tess.thread.0.1.0.tlb）
  build.ps1                   示例构建脚本
  src/main.tess               单入口示例宿主（info/thread/mutex/condvar/rwlock/semaphore/event/atomic/symbol/demo）
  README.md                   示例运行说明
  libs/tess.thread.0.1.0.tlb  插件专用库副本（build.ps1 -OutputDir examples/libs 产出，不纳入 Git）
```

## 构建 `.tlb`

Windows 宿主（win-x64）：

```powershell
powershell -File build.ps1
```

参数：

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `-SourceDir` | `src/thread` | 插件源码目录 |
| `-OutputDir` | `dist` | 产物输出目录（相对仓库根） |
| `-Platform` | 宿主平台 | `win`（win-x64）或 `posix`（posix-x64）；posix 在暂存目录用 `posix.tess` 覆盖 `win.tess` 并替换 `package_platform` 字面量 |

产物：`dist/tess.thread.<version>.tlb`，归档内 `tlb.json` 的 `alias = "tess_thread"`、`target` 与所选平台一致。

POSIX 构建需在 Linux x86-64 宿主上执行（后端使用 glibc 2.34+ 的 libc 内 pthread/sem，以及 glibc 扩展 `pthread_timedjoin_np`）：

```powershell
pwsh -File build.ps1 -Platform posix
```

## 宿主接入

宿主项目 `tess.toml`：

```toml
[package]
name = "my_app"
version = "0.1.0"

[build]
plugin-mode = "static"

[plugins.tess_thread]
tlb = "libs/tess.thread.0.1.0.tlb"   # 相对清单目录，不得含 ..
```

宿主源码：

```tess
import plugin::tess_thread;

fn main() -> Result<Unit, Error> {
    let m = tess_thread::mutex_create()?;
    tess_thread::mutex_lock(m)?;
    tess_thread::mutex_unlock(m)?;
    tess_thread::mutex_close(m)?;

    let lib = "kernel32.dll";
    let sym = "Sleep";
    let sleep_addr = tess_thread::symbol_address(&lib, &sym)?;
    let th = tess_thread::thread_spawn(sleep_addr, 100)?;
    let outcome = tess_thread::thread_wait(th, 0)?;
    print(format!("poll wait outcome: {}\n", tess_thread::wait_outcome_text(outcome)?));
    let code = tess_thread::thread_join(th, 5000)?;
    print(format!("join exit code: {}\n", code));
    tess_thread::thread_close(th)?;
    return ok(());
}
```

> 宿主侧每次插件调用均返回 `Result<T, Error>`（ABI 状态码包装），可用 `?` 取值；`&T` 借用只能用于函数参数，字面量需先绑定到局部变量再取 `&`。

## 测试与示例

```bash
# 纯逻辑层单元测试（无需构建 tlb）
tessc test tests/thread_logic_test.tess

# 封装层与 Windows 后端实测（无需构建 tlb，含真实原生线程）
tessc test tests/thread_backend_test.tess

# 构建插件 tlb 后运行导出层冒烟校验（仓库根目录）
tessc run tests/thread_plugin_smoke.tess

# 构建并运行示例
powershell -File build.ps1 -OutputDir examples/libs
powershell -File examples/build.ps1
examples\dist\tess_thread_examples.exe demo
```

示例子命令：`info`、`thread [sleep_ms]`、`mutex`、`condvar [timeout_ms]`、`rwlock`、`semaphore`、`event`、`atomic`、`symbol <library> <symbol>`、`demo`。

`demo` 预期输出（节选）：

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
...
demo: ok
```

## 插件导出 API（`plugin::tess_thread`）

宿主侧所有函数调用均返回 `Result<T, Error>`（下文以插件实现签名列出返回值）。

### 元数据与错误判定

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `package_name()` / `package_version()` / `package_platform()` | `String` | 包名 `tess.thread`、版本、目标平台（`win-x64`/`posix-x64`） |
| `is_error_kind(message, kind)` | `Bool` | 错误消息是否属于指定类别前缀 |
| `is_invalid_argument` / `is_closed` / `is_timeout` / `is_out_of_memory` / `is_deadlock` / `is_wait_failed` / `is_native_error` / `is_not_found` / `is_permission_denied` | `Bool` | 常用错误类别判定 |
| `wait_outcome_text(code)` | `String` | 等待结果码描述（`signaled`/`timeout`/`error`/`unknown`） |
| `wait_outcome_is_signaled(code)` / `wait_outcome_is_timeout(code)` | `Bool` | 等待结果码判定 |

### 线程管理与工具

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `thread_spawn(entry_addr, param)` | `Result<Int, Error>` | 以原生入口地址与单 Int 参数创建线程，返回线程句柄 |
| `thread_wait(thread_handle, timeout_ms)` | `Result<Int, Error>` | 等待线程结束，返回等待结果码（0=已结束 / 1=超时）；结束后记录退出码并标记 joined |
| `thread_join(thread_handle, timeout_ms)` | `Result<Int, Error>` | 等待线程结束并返回退出码；超时返回 `timeout:` 错误 |
| `thread_exit_code(thread_handle)` | `Result<Int, Error>` | 读取已结束线程的退出码（需先 wait/join 成功） |
| `thread_detach(thread_handle)` | `Result<Unit, Error>` | 分离线程（不再可等待，退出后由系统回收资源） |
| `thread_close(thread_handle)` | `Unit` | 关闭线程句柄（幂等；不终止仍在运行的线程） |
| `thread_sleep_ms(duration_ms)` | `Result<Unit, Error>` | 睡眠指定毫秒（负数返回 `invalid argument:`） |
| `thread_yield()` | `Unit` | 让出当前时间片 |
| `thread_current_id()` | `Int` | 当前线程 id |
| `thread_hardware_concurrency()` | `Int` | 逻辑处理器数量（至少 1） |
| `thread_tick_ms()` | `Int` | 单调时钟毫秒数 |
| `symbol_address(library_name, symbol_name)` | `Result<Int, Error>` | 解析原生符号地址（找不到返回 `not found:`） |

### 互斥锁

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `mutex_create()` | `Result<Int, Error>` | 创建互斥锁 |
| `mutex_lock(mutex_handle)` | `Result<Unit, Error>` | 加锁（阻塞） |
| `mutex_try_lock(mutex_handle)` | `Result<Bool, Error>` | 尝试加锁（不阻塞） |
| `mutex_unlock(mutex_handle)` | `Result<Unit, Error>` | 解锁 |
| `mutex_close(mutex_handle)` | `Unit` | 关闭并释放原生资源（幂等） |

### 条件变量

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `condvar_create()` | `Result<Int, Error>` | 创建条件变量 |
| `condvar_wait(cond_handle, mutex_handle)` | `Result<Unit, Error>` | 在已持有的互斥锁上阻塞等待（返回前重新持有互斥锁） |
| `condvar_wait_timeout(cond_handle, mutex_handle, timeout_ms)` | `Result<Bool, Error>` | 带超时等待：true 已触发，false 超时（两种情况均重新持有互斥锁） |
| `condvar_signal(cond_handle)` | `Result<Unit, Error>` | 唤醒一个等待线程 |
| `condvar_broadcast(cond_handle)` | `Result<Unit, Error>` | 唤醒全部等待线程 |
| `condvar_close(cond_handle)` | `Unit` | 关闭（幂等） |

### 读写锁

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `rwlock_create()` | `Result<Int, Error>` | 创建读写锁 |
| `rwlock_lock_shared(rwlock_handle)` / `rwlock_try_lock_shared(rwlock_handle)` | `Result<Unit, Error>` / `Result<Bool, Error>` | 获取 / 尝试获取共享（读）锁 |
| `rwlock_unlock_shared(rwlock_handle)` | `Result<Unit, Error>` | 释放共享锁 |
| `rwlock_lock_exclusive(rwlock_handle)` / `rwlock_try_lock_exclusive(rwlock_handle)` | `Result<Unit, Error>` / `Result<Bool, Error>` | 获取 / 尝试获取独占（写）锁 |
| `rwlock_unlock_exclusive(rwlock_handle)` | `Result<Unit, Error>` | 释放独占锁 |
| `rwlock_close(rwlock_handle)` | `Unit` | 关闭（幂等） |

### 信号量

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `semaphore_create(initial, maximum)` | `Result<Int, Error>` | 创建信号量（`0 <= initial <= maximum <= 2147483647`，`maximum > 0`） |
| `semaphore_wait(semaphore_handle)` | `Result<Unit, Error>` | 等待（计数 > 0 时减一并返回，否则阻塞） |
| `semaphore_try_wait(semaphore_handle)` | `Result<Bool, Error>` | 尝试等待（不阻塞） |
| `semaphore_wait_timeout(semaphore_handle, timeout_ms)` | `Result<Bool, Error>` | 带超时等待：true 获取成功，false 超时 |
| `semaphore_post(semaphore_handle)` | `Result<Unit, Error>` | 释放（计数加一） |
| `semaphore_close(semaphore_handle)` | `Unit` | 关闭（幂等） |

### 事件

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `event_create(manual_reset, initial_state)` | `Result<Int, Error>` | 创建事件（手动 / 自动重置） |
| `event_set(event_handle)` / `event_reset(event_handle)` | `Result<Unit, Error>` | 置为已触发 / 未触发 |
| `event_wait(event_handle)` | `Result<Unit, Error>` | 阻塞等待事件触发 |
| `event_wait_timeout(event_handle, timeout_ms)` | `Result<Bool, Error>` | 带超时等待：true 已触发，false 超时 |
| `event_close(event_handle)` | `Unit` | 关闭（幂等） |

### 原子对象

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `atomic_create(initial)` | `Result<Int, Error>` | 创建原子对象（初始值 `initial`） |
| `atomic_load(atomic_handle)` | `Result<Int, Error>` | 读取当前值 |
| `atomic_store(atomic_handle, value)` | `Result<Unit, Error>` | 写入新值 |
| `atomic_fetch_add(atomic_handle, delta)` / `atomic_fetch_sub(atomic_handle, delta)` | `Result<Int, Error>` | 加 / 减并返回旧值 |
| `atomic_exchange(atomic_handle, value)` | `Result<Int, Error>` | 交换为新值并返回旧值 |
| `atomic_compare_exchange(atomic_handle, expected, desired)` | `Result<Int, Error>` | 比较并交换：返回旧值（旧值 == expected 表示成功） |
| `atomic_close(atomic_handle)` | `Unit` | 关闭（幂等） |

## 平台与语义说明

- **Windows 后端**（`win.tess`）：已在 Windows 11 x64（tessc 0.6.15）完成构建、单元测试、插件冒烟与示例端到端验证。互斥锁为 `CRITICAL_SECTION`（可重入），条件变量 `CONDITION_VARIABLE`，读写锁 `SRWLOCK`，信号量 `CreateSemaphoreW`（`maximum` 由系统强制），事件 `CreateEventW`，线程 `CreateThread`；线程退出码为 32 位 DWORD。
- **POSIX 后端**（`posix.tess`）：按 Linux x86-64 / glibc 2.34+ 编写，已在本机完成编译校验（`build.ps1 -Platform posix`），需在 Linux x86-64 宿主上实测；`pthread_cond_timedwait` / `sem_timedwait` / `pthread_timedjoin_np` 基于 `CLOCK_REALTIME` 绝对时间；`pthread_mutex` 默认非递归，POSIX 命名信号量无最大计数限制（`maximum` 仅做参数校验）。
- **控制块保留**：`close` 对象时释放原生资源并标记关闭，但保留 192 字节原生控制块，使"已关闭句柄"能安全返回 `closed:` 错误（不释放可避免悬垂指针）；对应地，每个关闭对象残留 192 字节，常驻进程大量创建/销毁对象时请留意。
- **符号解析**：`symbol_address` 在命名库上使用 `GetModuleHandleA` → `LoadLibraryA` / `dlopen` 并保持库加载；`library_name` 为空时 Windows 查找主可执行模块、POSIX 在全局符号作用域（`RTLD_DEFAULT`）查找。
- **原型边界**：仅支持库面向的场景（原生线程与同步原语）；不提供 Tess 回调线程池、跨线程 Tess 对象共享或取消/终止线程（`TerminateThread` / `pthread_cancel` 不安全，不封装）。
