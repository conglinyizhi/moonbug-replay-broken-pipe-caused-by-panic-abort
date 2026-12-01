# moon 在管道被截断时 abort（SIGABRT）

## 1. 这个 bug 是什么

### 原因

`moon` 是 Rust 写的构建工具。Rust std 在**所有 unix 平台**上启动时都会把 `SIGPIPE` 设成 `SIG_IGN`
（`library/std/src/sys/pal/unix/mod.rs` 里的 `reset_sigpipe`），为的是不让库代码在写管道时被信号猝死。
代价是：读端退出之后，`write` 不会以「进程被信号杀掉」结束，而是返回 `EPIPE`。

而 Rust 的 `println!` / `eprintln!` 把「写失败」当致命错误，直接 panic
（`library/std/src/io/stdio.rs:1165`）。moon 有**两处**把它放大：

1. **入口没有恢复 SIGPIPE** —— `crates/moon/src/main.rs:29` 的 `pub fn main()` 只装了 panic hook，
   没有 `libc::signal(SIGPIPE, SIG_DFL)`。同一个仓库里 `crates/moonrun/src/main.rs` 补过这一行
   （PR #473 的做法），只有 CLI 少了它
2. **panic hook 自己也要写 stderr** —— `crates/moon/src/panic.rs:42` 在 hook 里 `eprintln!` 打崩溃提示。
   stderr 也断的时候，这次写同样失败 → panic inside panic → `abort()` → SIGABRT

所以结果分两种，这个分界是本仓库最重要的一条证据：

| 断的是哪一路 | 退出码 | core |
|---|---|---|
| 两路都断（`2>&1 \| head`、`2> >(head -5)`） | **134**（SIGABRT） | 有 |
| 只断 stdout、stderr 可写 | **101**（Rust 常规 panic） | 无 |

**134 不是 `panic = "abort"` 造成的。** 本仓库早期版本这么写过，2026-12-01 复测把它推翻了：
上游 `Cargo.toml` 里的 `panic = 'abort'` 一直是注释状态（2026-09-10 那版也是注释的），
`moon` 二进制不链 `libgcc_s` 只说明它静态链了 libgcc，unwind 仍可用 —— 所以只断 stdout 时能干净地退 101。

两条路径的 panic 原文（都在 `stdio.rs:1165`，区别只在 stdout / stderr）：

```
thread 'main' panicked at library/std/src/io/stdio.rs:1165:9:
failed printing to stdout: Broken pipe (os error 32)
```

```
thread 'main' panicked at library/std/src/io/stdio.rs:1165:9:
failed printing to stderr: Broken pipe (os error 32)
```

**阈值是零**：只要读端先退出、而 moon 还有待写输出，就必现 —— 与输出体量无关。
13KB 的诊断输出照样能踩（`moon explain --diagnostic` 全文就 182 行）。

### 时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 调用方<br/>head / 脚本
    participant M as moon<br/>Rust CLI
    participant S as Rust std<br/>println! / eprintln!
    participant K as 内核管道

    U->>M: moon check 2>&1 | head -n 1
    M->>S: 输出诊断（render.rs 里的 eprintln!）
    S->>K: write(2, ...)
    K-->>U: 第 1 行
    U->>K: 读够 1 行，close() 读端
    Note over U,K: 此后每一次 write 都会失败

    M->>S: 继续输出下一条诊断
    S->>K: write(2, ...)
    K-->>S: EPIPE (os error 32)
    Note over S: Rust std 在 unix 上把 SIGPIPE 设成 SIG_IGN<br/>进程不会当场被信号杀掉，只拿到一个错误码

    S->>S: print_to() 把写失败当致命错误 → panic!
    S->>M: 开始 unwind
    Note over M: panic hook 打印崩溃提示<br/>crates/moon/src/panic.rs:42
    M->>K: eprintln!("moon 崩溃了…")
    K-->>M: 还是 EPIPE
    Note over M: panic while panicking → abort()
    M-->>U: SIGABRT → exit 134 + core dump

    alt 换成只把 stdout 接给 head（stderr 仍可写）
        M-->>U: 崩溃提示写得出去，正常退出 101，不留 core
    end
```

图里两个关键点在源码里各对应一行：**SIGPIPE 是 `SIG_IGN`** 决定了「不炸在旁边」而是「返回 EPIPE」；
**panic hook 自己也要写 stderr** 决定了第二次失败会把 panic 升级成 abort，也就是 101 和 134 的分界。

### 源码定位

| 位置 | 作用 |
|---|---|
| `crates/moon/src/main.rs:29` | **根因**：入口没恢复 SIGPIPE 默认处置 |
| `crates/moon/src/panic.rs:42` | **放大器**：hook 里 `eprintln!`，二次失败即 abort |
| `crates/moonbuild/src/execution/diagnostics/render.rs:317` | `moon check` 首炸点：`ariadne` 返回 `Err` 后又往同一个坏 stderr 补一条 |
| `crates/moon/src/cli/explain.rs:95-101` | `moon explain --diagnostic` 首炸点：诊断表逐行 `println!` |

全仓 `grep -rn SIGPIPE` 只有 4 处命中，**全部在 `crates/moonrun/`**；`crates/moon/` 一处都没有。
全仓 `BrokenPipe` / `EPIPE` 处理：0 处。

顺带一条能说明「这不是设计意图」的线索：`docs/adr/0004-separate-command-results-from-user-logs.md`
写的是 *Command Result write failures are returned to the command instead of being discarded*，
而 `render.rs` 里还留着 `TODO: Accept a writer when build commands complete the ADR 0004 output migration`
——「写失败要返回错误」是既定方向，只是迁移没做完。

### 不是 MoonBit 语言的问题

moon 是 Rust 写的工具链，MoonBit 自己产出的程序行为完全不同：

| 进程面 | 管道断掉时 | 留 core | 原因 |
|---|---|---|---|
| MoonBit native 可执行文件 | **141**（128+13） | 无 | 没覆盖 SIGPIPE，按 Unix 惯例被信号杀掉，和 `cat` / `grep` 一致 |
| MoonBit wasm（`moon run` 默认目标） | **1** | 无 | wasi `write_all` 失败 → `RuntimeError: unreachable` |
| moon CLI 自己的输出 | 134 / 101 | 有 / 无 | 见上 |

验证方式（注意要显式恢复 SIGPIPE 默认处置，否则从某些父进程继承来的 `SIG_IGN` 会把它测成 0）：

```bash
env --default-signal=PIPE ./moonbit-binary | head -1
echo ${PIPESTATUS[0]}      # 141
```

### 复现平台

| 平台 | moon 版本 | 结果 |
|---|---|---|
| 本机 Linux x86-64（systemd-coredump） | 0.1.20260907（7aabba5） | 复现，3/3 确定性 |
| GitHub Actions `ubuntu-24.04` | 0.1.20260904（94521db） | 复现（`hit-the-bug` job 绿） |
| 本机 Linux x86-64，复测根因 | 0.1.20261127（e7779a8，2026-12-01） | 复现；新增「只断 stdout → 101」对照 |
| macOS | 同构 | Rust std 的 SIG_IGN 是 unix 通用实现；差别只在默认不落 core（改留 `~/Library/Logs/DiagnosticReports/*.ips`） |

与 moon 版本、项目内容都无关：触发条件是**调用方怎么接输出**，不是编译什么。

## 2. 快速复现

### 最少需要什么

三个文件，加一条命令：

| 文件 | 内容 |
|---|---|
| `moon.mod` | `name = "repro/bp"` / `version = "0.1.0"` |
| `moon.pkg` | 空（仅用于标记这是一个 package） |
| `a.mbt` | 20 个未使用的私有函数 —— 只是为了产生 stderr 输出 |

```bash
moon check --target native 2>&1 | head -1
```

`head -1` 读完第一行就退出 → 读端关闭 → moon 继续往 stderr 写 → `EPIPE` → panic → abort。
期望 `exit 134`（用 `echo ${PIPESTATUS[0]}` 看管道首段的退出码）。

### 文件清单：哪些和这个 bug 有关

| 文件 | 行数 | 和 bug 的关系 |
|---|---|---|
| `moon.mod` | 3 | **必需** —— 标记这是一个 moon 模块 |
| `moon.pkg` | 0 | **必需** —— 标记这是一个 package |
| `a.mbt` | 50 | **必需** —— 产生 stderr 输出。1 个函数（约 250 字节）就够，20 个只是余量 |
| `cases.mbtx` | 422 | **与 bug 无关** —— 可执行规格，负责断言 |
| `Makefile` | 58 | **与 bug 无关** —— 调用规格的入口 |
| `.github/workflows/repro.yml` | 60 | **与 bug 无关** —— CI |
| `README.md` | 269 | **与 bug 无关** —— 本文档 |

**把后四行删掉，bug 照样复现**：只要那三个文件 + `moon check | head -1`。
规格存在的意义是「自动断言、上游修好后能报警」，不是「复现」。

## 3. 其他

### 对照：什么写法会中招

| 写法 | exit | 说明 |
|---|---|---|
| `2>&1 \| head -n 1` | **134** | 两路合流，读端先退 |
| `2>&1 \| head -n 3` | **134** | 同上 |
| `2> >(head -n 5)` | **134** | 只断 stderr 也是 134 |
| `... \| head -n 2`（stdout 断、stderr 落文件） | **101** | panic 消息写得出去，不产生 core |
| `2>&1 \| cat > /dev/null` | 0 | 读到底 |
| `2>&1 \| tail -n 5` | 0 | 读到底 |
| `> LOG 2>&1` | 0 | 不接管道 |
| `2>&1 \| { head -n 3; cat >/dev/null; }` | 0 | 读端抽干 |

### 可执行规格

单文件 `.mbtx`：`moon run cases.mbtx -- <子命令>`，没有 `cases.sh`、没有 `repro.sh`。
它**自己开管道** —— `read_from_process()` 拿到读写两端，把写端接到子进程的
stdout/stderr，读 N 行后调 `ReadFromProcess::close()` 关掉读端，等价于 `| head -n N`
提前退出。所以这套断言不依赖 shell 的 `|`。

`import` 写在文件最开头的 `---` frontmatter 里（moonc 1.0-rc 起的硬要求，裸 `import {` 会报 3001）。

```bash
make verify      # bug lane + workaround lane，本地应全绿
make bug         # 只跑命中问题 lane（顺带报 systemd core 增量）
make workaround  # 只跑绕过 lane
make fixed       # 修复验收 lane（上游修好后转 PASS）
make cases       # 列出用例
make diagnose    # 环境证据
make deps        # 同步 registry 索引（首次运行需要，各 lane 会自动先跑）
```

`.mbtx` 的依赖（`moonbitlang/async@0.22.11`）要靠 registry 索引解析，全新环境需要先
同步一次；离线时 `deps` 会失败但不中断，改用本地缓存继续。
**注意：复现本体零依赖，依赖只出现在跑断言的时候。**

### 用例

| case | harness 做的事 | 等价 shell 写法 | 自带预期 |
|---|---|---|---|
| `head-1` | 两路合流，读 1 行后关读端 | `2>&1 \| head -n 1` | 134 |
| `head-3` | 两路合流，读 3 行后关读端 | `2>&1 \| head -n 3` | 134 |
| `stderr-only` | 只断 stderr，stdout 丢弃 | `2> >(head -n 3)` | 134 |
| `stdout-only` | 只断 stdout，stderr 落文件（走 `moon explain --diagnostic`） | `... \| head -n 3` | **101** |
| `drain-all` | 读到 EOF | `2>&1 \| cat` / `\| tail -n 5` | 0 |
| `head-drain` | 读 3 行后继续抽干 | `2>&1 \| { head -n 3; cat >/dev/null; }` | 0 |
| `redirect` | stderr 写文件 | `> LOG 2>&1` | 0 |

`stdout-only` 这条是打掉「panic=abort」结论的关键：它退 101、不留 core，说明 unwind 是通的，
134 只来自两路同时断时的二次 panic。

### CI

三个 job：`hit-the-bug`（断言各自的 134 / 101）/ `workaround`（断言 0）/
`upstream-fix-status`（允许失败，用来观察上游什么时候修好）。
工具链一律装最新版，不钉版本。`hit-the-bug` 变红就是「上游已经修了」的信号。

`fixed` lane 的判据是**不再 panic**：上游修法不同，结果也不同 ——
恢复 SIGPIPE 默认处置会给 141（被信号杀，Unix 惯例），改成 fallible writer 会给 0，
两种都算修好，只有 134 / 101 算失败。

### 规避

截断输出前先落盘，不要直接管道接 `head`：

```bash
moon check >/tmp/log 2>&1; head -20 /tmp/log
```

一定要边跑边看头部，就用抽干式读端：

```bash
moon check 2>&1 | { head -n 20; cat >/dev/null; }
```

### 注意

`abort` 会触发 core dump，而且 `ulimit -c 0` 压不住（systemd-coredump 的 pipe 模式
忽略 `RLIMIT_CORE`）。反复跑 `make bug` 会让 `/var/lib/systemd/coredump` 持续增长：

```bash
sudo coredumpctl vacuum --size=50M
sudo rm /var/lib/systemd/coredump/core.moon.*
```

单次 `make bug` 的增量是 **3 个 core**（三条 abort 路径各一个），`stdout-only` 那条不留。

### 环境

```
moon 0.1.20261127 (e7779a8 2026-11-27)   # 2026-12-01 复测
moon 0.1.20260907 (7aabba5 2026-09-07)   # 首次建仓时的版本
Linux x86-64, systemd-coredump
```

### 相关上游 issue

| issue | 关系 |
|---|---|
| [moonbitlang/moon#472](https://github.com/moonbitlang/moon/issues/472) `Panic with println on pipeline` | **同一类问题**（`failed printing to ... Broken pipe`，行号 `1118` = stdout，本仓库的是 `1165`）。2025-12-01 以 **stale 关闭，不是修复** —— 维护者原话：*"If this issue still exists, please reopen."* 本仓库就是「仍然存在」的证据 |
| [moonbitlang/moon#473](https://github.com/moonbitlang/moon/pulls/473) `fix: restore default SIGPIPE behavior` | **只改 `crates/moonrun`**（`Cargo.lock` + `moonrun/Cargo.toml` + `moonrun/src/main.rs`），而且是 **draft、未合并**。就算合了也治不好本仓库这条 —— 崩的是 `crates/moon` 的 CLI，那三个文件跟它无关 |
| [moonbitlang/moon#852](https://github.com/moonbitlang/moon/issues/852) `Node in moon test/moon run changed stderr to non-blocking` | **不是同一条路径**。那条结的是 `EAGAIN`（os error 35，非阻塞），维护者当时的结论是 *"We can't fix it in moon itself"*。本仓库是 `EPIPE`（os error 32，断管）—— 这个在 moon 侧**可以**处理（恢复 SIGPIPE 默认处置 / 显式处理写错误），两者不要混为一谈 |

目标仓库：**[moonbitlang/moon](https://github.com/moonbitlang/moon)**（Rust 写的构建工具）。
注意 `moonbitlang/moonbit-compiler` 的 issue 是**关闭**的，发不进去。
