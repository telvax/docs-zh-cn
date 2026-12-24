> 译自 [telvax/telvax@94d3c4f](https://github.com/telvax/telvax/commit/94d3c4f66bf8fcc1f3f4bbd556827c6e55a4dc02)（`docs/reference/cli.md`）。

# 命令行

`telvax` 是一个带有多个命令的程序：`telvax <命令> [选项]`。`telvax --version` 打印版本，
`telvax --help` 打印下面的列表。`telvax doctor` 会告诉你手头这个构建能做什么。包管理器 `tvpm` 在[最后](#tvpm)。

## 用法概览

```text
usage:
  telvax check [--json] [--deny-warnings] [file.tvx...]     no file: the package in this directory
  telvax lint <file.tvx> [--allow|--warn|--deny rule]... [--deny-warnings] [--list-rules]
                                                            lint rules; `--list-rules` shows them all
  telvax fmt [--check] [--diff] [file.tvx|dir]...             format in place (`-` reads stdin; no path: this directory)
  telvax migrate [--check] [file.tvx|dir]...                rewrite a program to the next edition (2027-preview)
  telvax schema <file.csv|.parquet|.arrow> [--name Row]      the `type` for the columns of a data file
  telvax doc [--public] [-o out.md] [file.tvx|dir]...      Markdown reference from the types, signatures and `#` comments
  telvax test [file.tvx|dir] [name] [--allow list] [--max-depth N] [--coverage] [--fail-under N]
                                                            run the `test_*` functions (a directory: `test_*.tvx`, `*_test.tvx`)
  telvax run <file.tvx> [function] [args...] [--allow list] [--max-depth N] [--quantize int8|int8-channel|int4-channel] [--device gpu]
  telvax profile <file.tvx> [function] [args...] [--allow list] [--max-depth N] [--top N] [--json f] [--collapsed f] [--speedscope f]
                                                            time per function, line and std operation, and memory
  telvax infer <dir> --prompt <text> [--max-new-tokens N] [--temperature F] [--top-p F] [--top-k K] [--seed N]
                                                            local HF Qwen2/Llama decoding (CPU)
  telvax chat <dir> [--max-new-tokens N] [--temperature F] [--top-p F] [--top-k K] [--seed N]
                                                            interactive local decoding over `infer`
  telvax finetune --base <dir> --data <jsonl> [--lora r=16,alpha=32,dropout=0.05]
                  [--quantize nf4] [--targets q_proj,v_proj] [--epochs 2] [--lr 2e-4]
                  [--batch-size 4] [--grad-accum 4] [--max-seq-len 512] [--seed 0] [--out <dir>]
                                                            native LoRA/QLoRA SFT on CPU
  telvax eval --base <dir> [--adapter <dir>] --data <eval.jsonl> [--batch-size 4]
              [--seed 0] [--warmup 1] [--runs 3] [--quantize nf4] [--out <report.json>]
                                                            deterministic LLM evaluation
  telvax new <name> [--lib | --template lib|job|service]    create a project (delegates to `tvpm new`)
  telvax init                                               initialize a project here (`tvpm init`)
  telvax add <name>[@req] [--path DIR]                      add a dependency (`tvpm add`)
  telvax publish                                            publish this package (`tvpm publish`)
  telvax upgrade [version]                                  update the compiler (`telvaxup` or `telvax self`)
  telvax env [list|use|install|uninstall|active] [version]  manage installed compiler versions (`telvaxup`)
  telvax doctor                                             what this build can do and how it is set up
  telvax self update [version] | self uninstall             update or remove what the install script installed
  telvax repl [file.tvx...] [--allow list] [--max-depth N]  type definitions, variables and expressions and see the result
  telvax dap                                                debug adapter over stdio (breakpoints, stepping, variables)
  telvax lsp                                                language server over stdio
  telvax worker [--listen host:port] [--token T]            run calls for a coordinator
  telvax serve <file.tvx> [--port N] [--host H] [--seed docs.jsonl] [--live] [--allow list] [--max-depth N] [--quantize int8|int8-channel|int4-channel] [--device gpu] [--metrics] [--log-format json|text] [--log-level debug|info|warn|error] [--cors origins] [--rate-limit N/min] [--security-headers] [--process-time-header] [--shutdown-wait N] [--error-format telvax|detail] [--static DIR] [--watch]
  telvax build --serve <file.tvx> [-o out] [--dockerfile]   single-binary server (+ Dockerfile)
  telvax build --bundle <file.tvx> [-o out] [--function f] [--dockerfile]
                                                            single binary that runs `main` (or `f`) with its flags
  telvax jit <file.tvx> <function> [args...]                 (native, needs --features llvm)
  telvax build <file.tvx> [-o out] [--emit exe|obj|llvm-ir|mlir|ptx|stablehlo] [-O 0-3] [--sm sm_80]
                                                    (all but stablehlo need --features llvm)

--allow takes a list of fs.read, fs.write, fs, env, net, process, all, none. Without it everything is allowed.
```

这一块是 `telvax --help` 的输出，有一个测试会检查它是否仍然如此。

## 退出状态

| 状态 | 含义 |
|---|---|
| 0 | 命令完成了被要求的事。 |
| 1 | 失败：程序有错误、测试失败、文件需要格式化、文件不存在。原因会打印在 `error:` 之后。 |
| 2 | 调用方式有误：未知的命令（如果有相近的命令会给出建议）或不匹配的选项。 |

## 多个命令共有的选项

`--allow 列表`
: 程序拥有的权限：`fs.read`、`fs.write`、`fs`（两者）、`env`、`net`、`process`、`all` 或 `none`，用逗号分隔
  （`--allow fs.read,net`）。需要某个未授予的权限的函数会报错并停止。`telvax serve` 和 playground 永远不会授予
  `process`，所以请求无法在宿主机上启动程序。不带 `--allow` 时所有权限都允许。`run`、`test`、`profile`、`repl`
  和 `serve` 接受该选项。（`lint` 有自己的 `--allow 规则`，见下文。）

`--max-depth N`
: 解释器报告栈溢出之前调用可以嵌套多深。默认是 2000；`TELVAX_MAX_DEPTH=N` 也可以设置它，并且同样适用于
  `telvax build --bundle` 或 `--serve` 生成的二进制文件。原生栈会按需增长，所以设置更大的值是安全的；目前没有
  尾调用优化。`run`、`test`、`profile`、`repl` 和 `serve` 接受该选项。

`--quantize int8 | int8-channel | int4-channel | none`
: 用整数运算执行 `f32` 矩阵乘法。参见[导览](../guide/tour.md)中的“量化”一节。`run`、`serve` 和 `build` 接受该选项。

`--device cpu | gpu`
: 张量运算在哪里执行；`gpu` 需要带有 `gpu` 特性的构建和一块 GPU（`telvax doctor` 会说明该构建是否支持）。`run` 和 `serve` 接受该选项。

`--workers 主机:端口,主机:端口`
: 把 `std.dist.map` 的调用发送给运行着 `telvax worker` 的机器。环境变量 `TELVAX_WORKERS` 是
  默认值。`run` 和 `serve` 接受该选项。

## 命令

### `telvax check`

解析并对指定的文件做类型检查；不指定文件时，检查当前目录中的包（带有
`telvax.toml` 的那个）。打印每个错误及其位置，有任何错误则失败。
`--json` 把诊断信息打印为 JSON，每条一个对象，含有 `file`、`line`、`column`、`end_line`、`end_column`、
`severity`、`message` 和 `notes`，供编辑器和脚本使用。`--deny-warnings` 让警告也使命令失败。

### `telvax lint`

检查一个文件，然后报告没有被用到的代码：变量、函数、永远不会被执行到的分支。
`--list-rules` 打印每条规则及其检查的内容。规则的级别（`allow`、`warn`、`deny`）来自
`telvax.toml` 的 `[lint]` 表，然后是 `--allow 规则`、`--warn 规则` 和 `--deny 规则` 这些选项。
`--deny-warnings` 让警告也使命令失败。

最初的三条规则（`unused-variable`、`unused-function`、`unreachable-case`）默认给出警告。另有五条规则需要主动开启，
这样安装更新版本的 Telvax 不会让现有项目突然失败：`shadowed-name`、`unused-import`、`unused-result`
（被丢弃的 `Result` 值）、`always-true-comparison` 和 `unnecessary-var`（从未被重新赋值的 `var`）。在 `[lint]` 中写
`rule = "warn"` 或 `rule = "deny"` 即可开启某条规则。

### `telvax migrate`

在可以机械完成转换的范围内，把程序或包从版次 2026 重写为 `2027-preview`：目前，每个 `std.string.X`
（调用、`import` 以及 f-string 中的表达式；不包括文本和注释）都会变成 `std.text.X`，并且包的 `telvax.toml`
中的 `edition` 行被设为 `2027-preview`。它会逐文件说明改动了什么。`--check` 不写入任何内容，只说明会有什么变化，
一旦有变化就失败，供 CI 使用。给文件夹表示其下所有的 `.tvx` 文件；不给路径表示当前目录。参见 `docs/guide/stability.md`。

### `telvax fmt`

把文件改写成 Telvax 唯一的格式，并对每个被改动的文件打印 `formatted <文件>`。给文件夹表示
其下所有的 `.tvx` 文件；不给路径表示当前目录；`-` 从标准输入读取源码，
并把结果写到标准输出。`--check` 不改动任何内容，如果有文件会被改动就失败，这正是
CI 作业所需要的。`--diff` 显示会有什么变化。

`telvax.toml` 的 `[fmt]` 表设置 `max-width`（超过该列后，调用、列表或签名会在逗号处换行，默认 200）和
`quote`（`preserve`、`double` 或 `single`，默认 `preserve`）。换行只在 `()`、`[]` 和 `{}` 内部插入，
这些位置的布局不影响语法，而且格式化器是幂等的：对同一文件格式化两次，第二遍不会再做改动。
设置取自每个文件上方最近的 `telvax.toml`。

### `telvax schema`

读取 `.csv`、`.parquet` 或 `.arrow` 文件，并打印其各列的 `type`，可以粘贴到
`let t: Table[Sales] = read_csv("sales.csv")` 的上方。CSV 会被完整读取：表头给出列名，值给出
类型（`Int`、`Float`、`Bool`、`Date`、`Timestamp`，否则是 `Text`），含有空值的列写成 `T?`。对于
Parquet 和 Arrow，使用文件自带的模式，包括哪些列可以为空。类型以文件名命名
（`sales_2024.csv` 得到 `Sales2024`）；`--name Row` 可以指定另一个名字。名字不是合法字段名的列
（`unit price`）会被报告，而不会被改名。

### `telvax doc`

为指定文件（给文件夹表示其下所有的 `.tvx` 文件）中的函数、类型、枚举和 trait 生成 Markdown 参考文档，
并带上直接写在每一项上方的 `#` 注释行。`--public` 省略以 `_` 开头的名字。`-o out.md` 写入文件，而不是标准输出。

### `telvax test`

运行文件中名为 `test_...` 的函数；测试在函数返回时通过，在以错误停止时失败
（`assert`、`assert_eq`、`fail`，以及任何运行时错误）。给文件夹会运行其下所有的 `test_*.tvx` 和 `*_test.tvx` 文件。第二个
词 `name` 只运行名字中包含它的测试。打印 `N passed, M failed`，有任何测试失败则命令失败。`--coverage` 还会报告测试执行了程序的哪些行；`--fail-under N`（0 到 100）把它变成一道
门槛：如果执行到的行数少于 `N`%，命令就失败。`std.test` 的函数，例如
`mock`，在[库参考](std.md)中。

### `telvax run`

调用程序中的一个函数：`telvax run app.tvx main`，或者只写 `telvax run app.tvx` 来调用 `main`。函数名之后的词
依次是它的参数。`Text` 类型的参数直接取这个词；其他类型取 JSON（`3`、
`true`、`[1, 2]`、`{"a": 1}`）。函数返回的值会被打印，除非它什么也不返回。

参数也可以用名称指定，写成 kebab-case 形式的选项：`num_topics` 对应 `--num-topics`，
可以写 `--num-topics 5` 或 `--num-topics=5`。不是选项的词排在前面，按顺序填充参数；其后的选项再指定其余参数：

```sh
telvax run report.tvx main --sample 5000 --num-topics 5 --verbose
```

被省略的参数在有字面量默认值时取该默认值（`sample: Int = 2000`），类型是 `Int?` 或其他可选类型时为 `None`。
两者都没有则是错误，并指出对应的选项名。`Bool` 参数不需要值：`--verbose` 是 `True`，
`--verbose=false` 或 `--verbose false` 是 `False`。未知选项、重复给出的选项、缺少值的选项以及类型错误的值
都会报错，并说明是哪个选项以及期望什么。

`telvax run report.tvx main --help`（或 `-h`）会打印紧挨着函数上方写的 `#` 注释作为说明，
以及各参数及其类型和默认值，并且不运行程序。

程序可以用状态结束：`std.process.exit(code)` 立即以该状态码（0 到 255）停止，返回 `Err` 的函数
以状态 1 结束，并把错误写到标准错误。`std.env.args()` 给出函数名之后的那些词，供自行读取参数的程序使用。

### `telvax profile`

像 `run` 一样运行一个函数，并报告时间和内存花在了哪里：按函数、按行、按 `std` 操作。
`--top N` 把报告限制在耗时最长的 `N` 条语句。`--json 文件`、`--collapsed 文件`（供火焰图工具使用）和
`--speedscope 文件` 也会以这些格式写出报告。

### `telvax new`

创建一个带有 `telvax.toml`、`src/main.tvx` 以及新项目所需文件的项目目录。
委派给 `tvpm new`；形式为 `--lib`、`--template lib|job|service` 和 `<名字>`。

### `telvax init`

在当前目录初始化 `telvax.toml`（委派给 `tvpm init`）。

### `telvax add`

向 `telvax.toml` 添加一个依赖 —— `telvax add <名字>[@req] [--path DIR]` —— 并在下一次
`telvax check`/`telvax run` 时下载它。委派给 `tvpm add`。

### `telvax publish`

把当前包发布到注册表目录（委派给 `tvpm publish`）。

### `telvax upgrade`

更新已安装的编译器。如果 `telvaxup` 在 `PATH` 中，运行 `telvaxup install [version]`；
否则对安装脚本装到机器上的内容运行 `telvax self update [version]`。

### `telvax env`

通过 `telvaxup` 管理已安装的编译器版本：`telvax env` 列出它们，
`telvax env use|install|uninstall|active [version]` 切换或查看当前激活的版本。

### `telvax infer`

在 CPU 上对 Hugging Face Qwen2/Llama 模型目录执行本地解码
（`--prompt`、`--max-new-tokens`、`--temperature`、`--top-p`、`--top-k`、`--seed`）。

### `telvax chat`

对模型目录执行基于 `telvax infer` 的交互式本地解码，生成选项相同。

### `telvax finetune`

在 CPU 上对一个基础模型目录和 JSONL 数据集执行原生 LoRA/QLoRA 有监督微调
（`--base`、`--data`、`--lora`、`--quantize`、`--targets`、`--epochs`、`--lr`、`--batch-size`、
`--grad-accum`、`--max-seq-len`、`--seed`、`--out`）。

### `telvax eval`

对基础模型（以及可选的 `--adapter`）和 JSONL 数据集执行确定性的大语言模型评测
（`--batch-size`、`--runs`、`--warmup`、`--quantize`、`--out`）。

### `telvax doctor`

打印 `Telvax Environment Diagnostics`：为 CLI、包管理器、架构、运行时、标准库、包注册表、
LLVM 后端、版本管理器和 `PATH` 各打印一行 `[OK]` 或 `[WARN]`，然后是 `Environment is ready.`。
下方的 `Details` 部分列出语法版次、当前构建能做什么（`tables`、live 服务、GPU、原生后端）以及
重要的环境变量（`TELVAX_LIVE`、`OLLAMA_HOST`、`OPENAI_API_KEY`、`TELVAX_WORKERS`、
`TELVAX_CLUSTER_TOKEN`）。密钥或令牌只显示为 `set` 或 `not set`，绝不显示它的值。请把
输出放进 bug 报告里。

### `telvax self`

用于 `scripts/install.sh` 或 `scripts/install.ps1` 安装的内容。`telvax self update` 在同一目录安装
最新的稳定版本，并保留原有构建（完整或精简）；`telvax self update 1.0.0` 安装指定版本。
`telvax self uninstall` 删除 `telvax`、`tvpm` 以及安装脚本添加的 `PATH` 行，不删除其他内容。
以其他方式（cargo、包管理器）安装的程序交由对应工具管理，命令也会如此说明。

### `telvax repl`

启动一个交互式会话：输入类型定义、变量和表达式，并查看结果。命令行上指定的文件会先被加载。
playground 里也是同一个会话。在会话中，`:help` 列出它的命令。

### `telvax dap`

调试适配器（断点、单步执行、变量），通过标准输入和输出使用 Debug Adapter Protocol。由编辑器启动；
VS Code 扩展就是这样做的。你不需要手动运行它。

### `telvax lsp`

语言服务器，通过标准输入和输出使用 Language Server Protocol。由编辑器启动；
VS Code 扩展就是这样做的。你不需要手动运行它。

### `telvax worker`

为协调者运行调用，这样 `--workers` 就能把 `std.dist.map` 分散到多台机器上。它监听
`--listen 主机:端口`（默认 `127.0.0.1:7077`），并且在设置了 `--token T` 或环境变量
`TELVAX_CLUSTER_TOKEN` 时，只响应持有相同令牌的协调者。

### `telvax serve`

通过 HTTP 提供程序的 `@endpoint` 函数，请求会被校验，响应写成 JSON，
直到被停止（Ctrl-C 或 SIGTERM）。它监听 `--host`（默认 `127.0.0.1`）和 `--port`（默认 `8080`）。没有
`@endpoint` 函数的程序会报错。`--live` 使用真实的 Ollama、OpenAI 和 PostgreSQL 服务，而不是
离线的替身（并且需要 `net`）。`--seed docs.jsonl` 在第一个请求之前填充向量库：每行一个 JSON
对象，含有文本字段 `collection`、`id` 和 `text`；每段文本都会被嵌入（embedding）并存储。

`--watch` 用于开发。它监视程序的文件（入口文件、它导入的模块、它用
`std.fs.embed` 嵌入的文件，以及它所在项目的 `telvax.toml` 和 `telvax.lock`），当其中一个改变时，检查
程序，并在相同的主机和端口上重新启动服务器。如果检查失败，错误会连同行号一起打印出来，
正在运行的服务器保持不变，所以一个笔误不会让服务宕掉。新的服务器会再次运行 `on_start`，
旧服务器在内存中保存的内容会丢失。如果 `--watch` 启动时程序有错误，它会等待改动，而不是退出。
Ctrl-C 和 SIGTERM 会同时停止服务器和 `--watch`。其他选项原样传给服务器。

`--metrics` 以 Prometheus 格式提供 `GET /metrics`：`http_requests_total{method,path,status}`、
直方图 `http_request_duration_seconds{method,path}`、程序用
`std.metrics.count(name)` 创建的计数器，以及用 `std.metrics.set(name, value)` 设置的仪表（以最后一个值为准），各自使用自己的名字
（`name`，带标签时是 `name{label="value"}`）和自己的 `# TYPE`。一个名字要么是计数器，要么是仪表，不能两者都是。`path` 是程序中写下的路由，所以
序列的数量不会随 URL 里的 id 增长。`--log-format json`（或 `text`）为每个请求向
标准错误写一行：时间、级别、请求 id、方法、不含查询字符串的路径、状态和耗时。状态低于 400 时级别是
`info`，4xx 是 `warn`，5xx 是 `error`；`--log-level`（或 `TELVAX_LOG_LEVEL`）是会被写出的最低级别，
默认 `info`，所以 `--log-level warn` 只保留失败的请求。`std.log` 的行
遵循同样的格式和级别。使用其中任何一个选项时，每个
响应都有一个 `x-request-id` 头：如果客户端发送的 id 简短且朴素就用它，否则生成一个新的；
函数可以用 `req.header("x-request-id")` 读取它。用 `telvax build --serve` 启动的程序接受同样的
选项，或者 `TELVAX_METRICS=1` 和 `TELVAX_LOG_FORMAT=json`；选项优先于环境变量。

请求还带有 W3C `traceparent`（Trace Context）：客户端发来的值合法就沿用，否则生成一条新 trace。
它的 trace id 出现在请求日志行中（`trace_id=...`，JSON 格式中是 `"trace_id"`），也出现在响应请求期间
`std.log` 写出的日志行中，同时带有请求 id；`std.http.client` 会带着自己的 span 把 trace 继续传下去，
因此两个 Telvax 服务、或任何读取 `traceparent` 的服务的日志行，都可以按 trace id 串起来。
函数可以用 `req.header("traceparent")` 读取它。

设置了 `OTEL_EXPORTER_OTLP_ENDPOINT`（或 `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`）时，span 会以
OTLP/HTTP 的 JSON 编码（`/v1/traces`）发送到该收集器：每个请求一个（`GET /items/{n}`，带有方法、
路径、路由和状态，以及运行时错误的原因），程序在响应该请求期间进行的每次调用也各有一个：
`std.http.client`、Ollama 和 OpenAI 客户端，以及发往 PostgreSQL 的语句（包含其文本）。
服务名取自 `OTEL_SERVICE_NAME`，或者程序的文件名。span 每 2 秒发送一次，并在服务器停止时发送；
无响应的收集器只会让这些 span 丢失，并在标准错误写一行，绝不会拖慢请求。

在运行时失败的函数（索引越界、除以零）会以 `500` 和 `Internal server error` 响应，两种
错误格式都是如此，因为解释器的消息会暴露程序内部的名字。这条消息连同请求 id 写到标准错误，
形如 `error GET /path 500 request_id=...: runtime error: ...` 的一行（使用 `--log-format json` 时是一个 JSON 对象）。
返回 `Err(Status.Internal(message))` 的函数仍然会发送它的 `message`，因为这是程序自己选的。

`serve:` 块中的 `on_error: [report]` 指向写成 `fn report(req: Request, route: Text, message: Text):`
（或 `-> Result[(), Text]`）的函数，每次发生这类运行时错误时都会调用它们：参数是请求、
声明的路由（`/items/{n}`）以及客户端看不到的消息。它们适合用来向 Sentry 或其他服务上报：
上报是一个函数，而不是对服务器的改动。它们在请求的线程上运行，在响应确定之后，
所以它们的 `std.log` 行带有该请求的 trace id 和请求 id；其中一个失败时只会写到标准错误，
不会改变任何结果。程序自己选择的错误（`Err(Status....)`）不会调用它们。

还有三个选项作用于每个响应。`--cors 来源`（`*`，或用逗号分隔的来源）让来自
允许的来源的浏览器页面能够读取响应：它会添加 `access-control-allow-origin`，并以 `204` 响应预检 `OPTIONS`；
不支持凭据。`--rate-limit N/单位`（`second`、`minute` 或 `hour`）允许同一个客户端在
每个时间窗口内发出 `N` 个请求，超过之后以 `429` 和 `retry-after` 响应；客户端指的是连接的地址，使用 `--trust-proxy` 时则是 `x-forwarded-for` 的
第一个地址。`/healthz` 从不受限。`--shutdown-wait N`（或 `TELVAX_SHUTDOWN_WAIT`）是被停止的服务器
等待其请求和后台任务的秒数（默认 30）。`--security-headers` 会给没有设置它们的响应添加
`x-content-type-options: nosniff`、`x-frame-options: DENY`、`referrer-policy: no-referrer` 和 `cache-control: no-store`。
相应的环境变量是 `TELVAX_CORS`、`TELVAX_RATE_LIMIT`、`TELVAX_SECURITY_HEADERS`
和 `TELVAX_TRUST_PROXY`。限流的计数保存在内存中，按进程计算。

`--static DIR`（或块中的 `static: "public"`，或 `TELVAX_STATIC`）为没有 endpoint 接管的路径提供
某个目录中的文件，路径相对于程序：`GET /app.css` 对应 `public/app.css`，`GET /` 对应 `public/index.html`。
程序的路由以及服务器自己响应的路径（`/healthz`、`/openapi.json`、`/docs`、`/metrics`）优先。
只支持 `GET` 和 `HEAD`；内容类型由扩展名决定，带有 `etag` 和 `cache-control: no-cache`，所以已经持有该文件的
浏览器会得到 `304`。不提供目录列表（目录提供其 `index.html` 或什么都不提供），任何会越出该目录的路径
（`..`、指向外部的符号链接）都返回 `404`。目录不存在会阻止启动。由 `telvax build --serve` 生成的
服务器不会嵌入该目录：它按运行位置相对地读取。

这些选项也可以写在程序里，放在入口文件的 `serve:` 块中：

```
serve:
    metrics: True
    log_format: "json"
    log_level: "info"
    cors: "*"
    rate_limit: "100/min"
    security_headers: True
    process_time_header: True
    trust_proxy: False
    shutdown_wait: 30
    error_format: "detail"
    on_start: [init_db]
    on_error: [report]
    static: "public"
```

每一行是上面的一个选项（`--log-format` 对应 `log_format`），取一个固定的值：`True` 或 `False`、整数
秒数，或者一段文本。一行也可以改为在服务器启动时读取一个环境变量，`env("NAME")` 或
`env("NAME", "default")`，例如 `cors: env("CORS_ORIGINS", "*")`：值是该变量的文本，变量未设置或为空时
取默认值（没有默认值时这一行被忽略），读取方式与选项一致。`True or False` 类型的选项
在值为 `1` 或 `true` 时开启；它的默认值是 `1`、`true`、`0` 或 `false`。`telvax check` 会拒绝选项本身
会拒绝的默认值；选项拒绝的变量值（`LOG_LEVEL=loud`）会让启动停止，并报出
`serve: LOG_LEVEL="loud" is not a value of `log_level`: ...`。不做任何转换：`RATE_LIMIT_PER_MINUTE=100` 不等于
`100/min`。`telvax check` 会报告不在列表中的名字、类型错误或选项会拒绝的值、
重复写了的名字和第二个 `serve:` 块。入口文件导入的模块中的块会被忽略并给出警告，这样测试文件
可以导入服务所在模块并把它的 endpoint 当函数调用。环境变量
（`TELVAX_METRICS` 等）优先于块，选项优先于环境变量。`--port`、`--host`、`--live`、
`--allow`、`--seed`、`--quantize` 和 `--device` 不在块里：它们取决于程序在哪里运行。由
`telvax build --serve` 生成的二进制文件会保留这个块。

`middleware: [名字]` 列出标记为 `@middleware` 的函数，形式为 `fn name(req: Request, next: Next) -> Response`
（`Request`、`Response` 和 `Next` 来自 `std.http`），最外层的在前。它们在内置选项的内侧运行，并包裹每个
请求，包括各条路由，以及 `/health`、`/metrics`、`/openapi.json` 和 `/docs`。不调用 `next` 的中间件
自己给出响应；调用它的中间件会得到链上其余部分的 `Response`，可以修改其状态和头
（正文原样传递），并且 `next` 只能调用一次。失败的中间件以 `500` 响应。`telvax check`
会拒绝不是 `@middleware` 函数的名字、错误的签名和重复写了的名字，并对入口文件中列表里没有提到的
`@middleware` 给出警告。它们在解释器中运行，开销比内置
选项更大。

`on_start: [名字]` 是唯一一行不是字面量的：它是一个顶层函数列表，这些函数没有参数，各自返回
空值或 `Result[(), Text]`，在打开端口之前按书写顺序运行一次（所以在它们完成之前 `/health` 不会
响应）。它们使用程序的权限运行（`--live`、`--allow`）。返回
`Err` 或失败的函数会中止启动：消息以 `on_start: NAME failed: MESSAGE` 的形式写到标准错误，
退出状态为 1。`telvax check` 会报告不是函数的名字、带参数或返回类型不符的函数，
以及重复写了的名字。函数可以来自另一个文件（`from db import init_db`）。它们在 `telvax run`
或 `telvax test` 下不会运行。

### `telvax build --bundle`

`telvax build --bundle app.tvx -o app` 生成一个包含程序、用 `std.fs.embed` 读取的文件以及解释器的单一
二进制文件，与 `--serve` 一样，但面向不是服务器的程序：批处理作业。启动时它像
`telvax run app.tvx main ...` 那样运行 `main`（或 `--function f` 指定的函数）及其参数：
函数的选项、默认值、`--help`（带有二进制名和函数上方的注释）、`--allow` 以及 `Err` 的状态 1。
它不需要源码树：`./app --who you --times 2` 可以从任意目录运行。`--dockerfile` 会写一个 `Dockerfile`，
在发布的镜像中构建它，并在 distroless 镜像中运行它，把 `docker run IMAGE ...` 后面的参数作为它的选项。

### `telvax build --serve`

生成一个同时包含程序和服务器的可执行文件：`telvax build --serve app.tvx -o app`。它复制运行该命令的
`telvax`，并把程序附加在后面，所以它和 `telvax` 一样大。启动时它
提供这个程序的服务：监听 `0.0.0.0`，如果设置了 `PORT` 就用它，`--port` 和 `--host` 仍然优先。`HOST` 设置
地址，`TELVAX_LIVE=1` 开启 `--live`。`app --healthcheck [/路径]` 向这台机器上的服务器请求
`/路径`（省略时是 `/healthz`；端口是 `--port`、`PORT` 或 8080），收到 2xx 响应时以 0 退出，否则以 1 退出：容器
里没有 `curl` 可用。`--dockerfile` 还会在程序旁边为它写一个 `Dockerfile`：它复制整个
目录（其他模块和 `std.fs.embed` 读取的文件必须在其中；用 `.dockerignore` 排除
其余内容），基于 `ghcr.io/telvax/telvax`（或 `--build-arg TELVAX_IMAGE=...` 指定的镜像）构建，并带有一个调用 `--healthcheck` 的
`HEALTHCHECK`。它以 distroless 镜像中的 `nonroot` 用户运行，写成数字 `65532:65532`，以便 Kubernetes
检查 `runAsNonRoot`。[部署服务](../guide/deploy.md)会把镜像用于 Docker Compose、AWS Lambda、
Cloud Run 和 Kubernetes。

### `telvax build`

用原生后端（LLVM 和 MLIR）编译程序，所以需要用 `--features llvm` 构建的 `telvax`；
已发布的二进制文件不是这样构建的，`telvax doctor` 会说明。`--emit` 选择输出：`exe`（默认，以
文件名命名的程序）、`obj`（目标文件）、`llvm-ir` 和 `mlir`（打印）、`ptx`（打印；`--sm sm_80` 选择 GPU
代际）、`stablehlo`（打印）以及 `device`（打印常驻设备张量的设备内核清单：程序所需的内核和显式传输，
以及使某个函数不受支持的 `std.tensor` 调用）。`-o` 指定输出文件名。`-O 0` 到 `-O 3` 是优化级别
（默认 2）。`--emit ptx`、`--emit stablehlo` 和 `--emit device` 不需要原生后端。

### `telvax jit`

用原生后端编译一个函数并立即调用它：`telvax jit app.tvx norm 3.0 4.0`。需要 `--features llvm`。

## `tvpm`

`tvpm` 是包管理器。它读取 `telvax.toml`，写入 `telvax.lock`，并在装好依赖的情况下运行对应的 `telvax` 命令。
`tvpm --help` 打印命令列表。`tvpm` 在当前目录或最近的、带有 `telvax.toml` 的
上级目录中找到项目。退出状态：命令完成了被要求的事时为 0，失败时为 1（原因
打印在 `error:` 之后），未知命令为 2。

### 注册表

注册表是一个目录或一个 `http(s)://` URL，布局相同：
* `index/<名字>.json` 为每个已发布的版本保存一行 JSON（`name`、`vers`、`deps`、`cksum`、`yanked`，以及在适用时还有
  `removed` 和 `description`）。
* `packages/<名字>-<版本>.nvpkg` 是一个 gzip 压缩的 tar，其中有
  `telvax.toml`、`src/**/*.tvx`，以及（如果存在）`README.md` 和 `LICENSE*` 文件。
* `names.json` 列出每个包及其最新可用版本和描述，供 `tvpm search` 使用。
* `caps/index.json` 把每个原生能力名映射到其已发布版本。
* `caps/<名字>-<版本>.toml` 是一个原生包：`type = "native"`、`[artifacts]` 从目标三元组映射到构件文件名，
  以及 `[download]` 中的官方构件 URL。每个构件都有一个 `.sha256` 伴随文件。

任何静态文件托管都可以。原生能力构件只通过 HTTPS 获取，绝不使用明文 HTTP。

**官方注册表**是 [`telvax/registry`](https://github.com/telvax/registry)，托管在
`https://telvax.github.io/registry`，未指定其他注册表时 `tvpm` 就使用它。
`--registry <位置>`（放在命令之前或之后）或 `TVPM_REGISTRY` 指定另一个。
下载的包解压到 `$TVPM_HOME`，或 `~/.tvpm`，并对照索引检查它们的校验和。

`tvpm publish` 和 `yank` 写入的是**目录**型注册表。要发布到官方注册表，请先克隆它，运行
`tvpm publish --registry <克隆目录>`，然后用结果发起 pull request。它的工作流会对结果运行
`tvpm registry check`，其 README 写有规则：扁平的命名空间、`owners.json` 中的所有者、许可证，
以及一旦发布就永不改动的文件。

一个版本可以被**撤回（yanked）**（新的解析会跳过它，现有的锁文件仍然可以安装它）。也可以被**移除（removed）**，
只针对恶意软件或法律原因：其归档会被删除，索引行保留并带上 `removed` 原因，安装时会以该原因失败。

### 命令

`tvpm new <名字> [--lib | --template lib|job|service]`
: 创建文件夹 `<名字>`，其中有 `telvax.toml`、`src/main.tvx`（使用 `--lib` 时是 `src/lib.tvx`）和一个 `.gitignore`。名字
  由小写字母、数字和单个 `_` 组成，以字母开头，并且不能是 `std`、`crate`、`self` 或 `super`。
  `--template lib` 在 `--lib` 的基础上补齐一个库所需的其余内容：`src/` 中一个有文档的函数和一个测试
  （`src/test_lib.tvx`）、`README.md`、`CHANGELOG.md`、`Makefile`（`make check` 运行 `fmt --check`、`lint`、`check` 和
  `test`）、`.pre-commit-config.yaml`，以及一个运行相同检查的 CI 工作流，并在标签 `v*` 上，当仓库设置了变量
  `TVPM_REGISTRY` 时运行 `tvpm publish`。`--template job` 是一个程序：`src/main.tvx` 中有一个带选项和默认值的
  `main`（参见 `telvax run`）、它的测试，以及一个在发布镜像 `ghcr.io/telvax/telvax` 中运行它的 `Dockerfile`。
  `--template service` 是一个服务：一个 `@endpoint` 及其测试、一个在 8080 端口提供服务的 `Dockerfile` 和
  一个 `.env.example`。两者还带有 README、CHANGELOG、`Makefile`（含 `docker-build` 和 `docker-run`）、
  pre-commit 配置文件，以及运行检查并构建镜像的 CI 工作流。未知模板会在写入任何内容之前报错。

`tvpm init`
: 在当前目录中做同样的事，并以该目录命名。如果 `telvax.toml` 已经存在则失败。

`tvpm add <名字>[@req] [--path DIR]`
: 向 `telvax.toml` 添加一个依赖。`name@1.2` 写入该要求；不带要求时，`tvpm` 在注册表中查找最新的、没有被撤回（yanked）的版本，并写入 `^<版本>`。`--path DIR` 依赖一个目录（相对于项目），其中的包
  具有该名字。它不会锁定或下载：请运行 `tvpm install`。

`tvpm remove <名字>`
: 从 `telvax.toml` 中删除一个依赖。如果 `名字` 是已安装的原生能力（或带 `-` 的名字，例如
  `onnx-runtime`），则改为删除该能力；参见[原生能力](#native-capabilities)。

`tvpm lock`
: 解析版本并写入 `telvax.lock`。它会打印每个被锁定的包。

`tvpm install`
: 如果 `telvax.lock` 缺失或与 `telvax.toml` 不一致就先锁定，然后下载尚未安装的注册表包。
  这种形式不接受名字，用法不变。

`tvpm install <名字>[@版本]`
: 从注册表安装一个原生能力：`tvpm install onnx-runtime` 选择适用于当前目标的最新版本，
  `tvpm install onnx-runtime@1.32.0` 选择指定版本。它会打印已安装的版本和路径。不需要
  `telvax.toml`；`--registry`（或 `TVPM_REGISTRY`）选择注册表。

`tvpm caps`
: 列出已安装的原生能力及其版本、目标三元组和路径。

`tvpm update [名字...]`
: 把锁定的版本移到符合要求的最新版本。给出名字时，只有这些注册表包会移动，其他的保持
  锁文件中的版本，除非某个要求迫使它们变化。每个变化都会打印 `updated name 1.0.0 -> 1.1.0`。

`tvpm tree`
: 打印依赖树。

`tvpm search <文本>`
: 列出名字或描述中包含 `文本`（不区分大小写）的包，每个包带有它最新的、没有被撤回的版本和描述。
  它读取 `names.json`，因此既适用于官方注册表，也适用于任何 URL。

`tvpm publish`
: 像 `telvax check` 那样检查包，打包，并把它添加到目录型注册表。如果包没有通过
  检查、该版本已经发布（请先提高 `version`），或者它有路径依赖，就会失败：已发布的包
  只能依赖注册表中的包。

`tvpm yank <名字> <版本> [--undo]`
: 把一个已发布的版本标记为已撤回（yanked）。新的解析会跳过它，已经写有它的 `telvax.lock` 仍然可以安装它。
  `--undo` 把它重新标记为可用。

`tvpm registry check [dir] [--base DIR] [--author LOGIN]`
: 按官方注册表的规则检查一个注册表目录：
  * 每一行索引、其归档与校验和，以及该归档是否为该行所说的包和版本；
  * 许可证（`telvax.toml` 中的 `license` 或 LICENSE 文件）；
  * 不存在去掉 `_` 后同名的两个名字；
  * `names.json` 与索引一致。

  使用 `--base`（改动所针对分支的检出）时，还会检查改动本身：
  * 已发布的归档和索引行不得改动，除非是撤回或移除，也不得删除版本或名字；
  * `--author` 在 `owners.json` 中拥有它触及的每个名字（新名字必须列出其作者）；
  * 每个新版本都能解包、带上注册表中的依赖通过 `telvax check`，并且对每个含有 `test_` 函数的文件
    通过 `telvax test`。

  失败时以状态 1 退出并列出问题。

`tvpm registry names [dir]`
: 根据索引写出 `names.json`。`publish` 和 `yank` 会自行完成这一步。

`tvpm check`、`run [file] [fn]`、`serve [file] [选项]`、`build [--serve | --bundle] [file] [选项]`
: 必要时先锁定并安装，然后对入口文件运行 `telvax check`、`run`、`serve` 或 `build`，或者对最先给出的
  包中某个文件运行（`tvpm serve src/api.tvx`），其余的词作为参数传入。不带函数的 `run` 调用 `main`。
  `build --serve` 和 `build --bundle` 生成 `telvax build` 的二进制文件。`tvpm` 启动与它放在一起的 `telvax`，或
  `TELVAX_BIN` 中的那个，或 `PATH` 中的那个。

### 原生能力

原生能力是一个可选的共享库，普通的 `telvax` 二进制文件在运行时加载它。第一个能力是
`onnx-runtime`，`std.onnx` 需要它；没有它时，该模块会返回一个错误，提示
`tvpm install onnx-runtime`。能力不是 `.tvx` 依赖：它按用户安装一次，而不是装进某个项目。

```sh
tvpm install onnx-runtime          # 当前目标的最新版本
tvpm install onnx-runtime@1.32.0   # 指定版本
tvpm caps                          # 已安装的内容
tvpm remove onnx-runtime
```

安装位置是 `$TELVAX_CAP_PATH/<目标>/<名字>-<版本>/`，未设置该变量时是
`~/.telvax/caps/<目标>/<名字>-<版本>/`；`<目标>` 是当前二进制文件的 Rust 目标三元组
（交叉安装时可以用 `TELVAX_TARGET` 覆盖）。可执行文件通过 `TELVAX_CAP_PATH` 或同样的默认路径找到该库。

能力在注册表中以 `caps/<名字>-<版本>.toml` 发布：

```toml
[package]
name = "onnx-runtime"
version = "1.32.0"
type = "native"
onnx-runtime = "1.32"              # 二进制文件期望的 ONNX Runtime 次版本

[download]
url = "https://github.com/microsoft/onnxruntime/releases/download/v{version}/"

[artifacts]
x86_64-unknown-linux-gnu = "libonnxruntime.so.1.32.0"
aarch64-apple-darwin = "libonnxruntime.1.32.0.dylib"
```

`url` 中的 `{version}` 和 `{target}` 会被展开。指定的文件及其 `.sha256` 伴随文件通过 HTTPS 下载，
校验和不匹配时拒绝安装。目录型注册表可以把文件放在清单旁边（此时相对 `url` 相对于 `caps/` 解析），
测试夹具就是这样在无网络情况下工作的。

下载之前，`tvpm` 会检查两件事。清单必须有适用于当前目标的构件；否则会打印所请求的目标以及
已有的目标。它的 `onnx-runtime` 次版本必须与二进制文件构建时所对应的版本一致（本版本是 1.32）；
否则错误会同时报出两个版本。没有关闭检查的选项：原生代码就是受信任的代码，因此构件必须来自
官方注册表，且其校验和必须匹配。

### `telvax.toml`

```toml
[package]
name = "app"                  # required
version = "0.1.0"             # required, semantic version
edition = "2026"              # the syntax the package is written in; "2026" when absent
description = "..."           # optional
entry = "src/app.tvx"         # optional; default src/main.tvx, then src/lib.tvx

[dependencies]
mathx = "^1.2"                         # from the registry
shared = { path = "../shared" }        # from a directory
pinned = { version = "=1.4.2" }        # the same as a string; not together with `path`

[lint]                                 # what `telvax lint` does for each rule: allow, warn or deny
unused-variable = "deny"
unused-function = "allow"
unused-import = "warn"                # the newer rules are opt-in

[fmt]                                  # what `telvax fmt` does
max-width = 88                         # wrap long lines past column 88 (default 200)
quote = "double"                       # preserve, double or single (default preserve)
```

版本要求与 Cargo 的相同：`1.2` 和 `^1.2` 表示 `>=1.2.0, <2.0.0`，`~1.2` 表示 `>=1.2.0, <1.3.0`，`=1.2.3`
表示只有这个版本，`>=1, <3` 把两者组合起来。每个包名只解析为一个版本；当两个包对第三个包需要
不同的范围时，`tvpm` 选择两者都适用的最新版本，如果没有则失败。这个 `telvax` 读不了的 `edition` 是一个错误，错误信息会说明它能读哪些。

### `telvax.lock`

`tvpm lock` 写入它；不要编辑它。它为项目本身和它依赖的每个包各有一个 `[[package]]`，包含
`name`、`version`、`source`（`registry` 或 `path+<dir>`；项目本身没有）、注册表包的 `checksum`，以及
`dependencies`，一个名字列表。请把它提交：这样每台机器使用的版本都相同。当 `telvax.toml` 中有
它没有覆盖的依赖或要求时，它就过期了，这时 `install`、`check`、`run`、`serve` 和 `build` 会重新锁定。

<a id="native-capabilities"></a>
