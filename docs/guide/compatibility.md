> 译自 [telvax/telvax@94d3c4f](https://github.com/telvax/telvax/commit/94d3c4f66bf8fcc1f3f4bbd556827c6e55a4dc02)（`docs/guide/compatibility.md`）。

# 1.0 承诺了什么

[语法稳定性](stability.md)承诺的是语言本身：2026 版写的程序会被之后每一个 Telvax 接受。本页说明“1.0”其余的含义：1.x 版本会保持哪些内容可用、哪些是实验性的，以及哪些根本不作承诺。这里的每项承诺背后都有测试；没有测试的则列为不作承诺。

## 在 1.x 中保持稳定

| 领域 | 保持的内容 | 可能变化的内容 |
|---|---|---|
| 语言 | 编译器支持的各个版次的语法，如[稳定性](stability.md)所述。 | 错误消息与 lint 警告。 |
| 标准库 | 每个函数和方法的名字、参数及作用保持不变。可以增加新的函数、方法和重载。 | 删除或改动某个函数需要新版本。参考文档的文字。 |
| 命令行 | `telvax` 和 `tvpm` 的命令、选项及退出状态（见[命令行参考](../reference/cli.md)）：0 完成、1 失败、2 调用有误。 | 新命令和新选项。面向人的文字（消息、`--help`、表格、进度）。 |
| `telvax check --json` | 记录数组，含 `file`、`line`、`column`、`end_line`、`end_column`、`severity`、`message` 和 `notes`。 | 可能增加新字段；读取方应忽略不认识的字段。 |
| `serve` 的日志行（`--log-format json`） | 每行一个 JSON 对象，含 `ts`、`level`、`request_id`、`method`、`path`、`status`、`duration_ms` 和 `trace_id`。 | 新字段；字段的顺序。 |
| 服务的响应 | `/healthz`（`200`，停止时为 `503`）、Prometheus 格式的 `/metrics`、请求与 trace 头（`x-request-id`、`traceparent`），以及 `serve` 各选项及其环境变量的含义。 | 指标名可能增加标签。`/docs` 面向人。 |
| 项目文件 | `telvax.toml` 和 `telvax.lock`，以及注册表的布局（`index/<name>.json`、`.nvpkg`）。读取方忽略不认识的字段，所以较新的文件仍可加载。 | 新字段。 |
| 模型文件 | 格式版本 1 的 `std.model` 文件在每个 1.x 中都能加载。较新的版本会被拒绝并给出消息，绝不会被误读。 | 新的格式版本，旧版本会拒绝。 |
| 编辑器协议 | `telvax lsp` 遵循 Language Server Protocol，`telvax dap` 遵循 Debug Adapter Protocol。 | 提供协议的哪些可选特性。 |

即将移除的某种形式会先被弃用：`telvax check` 会给出警告，说明应该改写成什么，至少持续一个次版本；只有通过新版本才会移除（见[稳定性](stability.md)中的“已弃用的形式”）。

## 平台

| 级别 | 平台 | 含义 |
|---|---|---|
| 1 | Linux x86_64 和 arm64、macOS arm64 | 每次改动都构建并测试，每个发布都带有二进制文件，并在发布后校验。这些平台上的失败会阻止发布。 |
| 2 | macOS x86_64 | 每个发布都带有二进制文件，在 arm64 Mac 上构建并在 Rosetta 下检查。未在 Intel Mac 上测试。 |
| 实验性 | Windows x86_64 | 在 CI 中构建和测试；能构建时发布会附上其二进制文件，但不会等待它们。尚未在实体 Windows 机器上试用。 |

Windows 上不提供原生后端。

## 实验性

这些功能可以工作并经过测试，但 1.x 版本可能改动或移除它们，文档中也标明了它们是实验性的：

* **原生后端**（带 `--emit exe`、`obj`、`llvm-ir`、`mlir` 的 `telvax build`）：只编译语言的一个子集（数字、`f32` 和 `f64` 张量、循环、f-string），需要带 LLVM 的构建，而发布的二进制文件并非如此；它也不会释放自己分配的字符串和向量。解释器可以运行所有程序。
* **加速器**：`--device gpu` 通过 Metal 在真实硬件上运行；`--emit ptx` 和 `--emit stablehlo` 的输出从未在 NVIDIA GPU 或 TPU 上运行过。`--quantize` 也属于这一类。
* **预览版** `2027-preview`（见[稳定性](stability.md)中的“预览版”）。
* **Python 模块**和 Arrow Flight 构建。

## 不作承诺

* **速度。** 解释器遍历语法树：它足够快，可以用于提供服务和串联流水线，但不适合繁重的数值循环，后者应交给 `std` 的原生操作（张量、稀疏矩阵、表）。某个版本在某些程序上可能变慢；大幅变慢属于 bug。
* **面向人的输出**：消息、帮助、`telvax doc`、`telvax profile` 及其文件、`telvax schema`、程序声明之外的 `/openapi.json`，以及格式化器以前会拒绝的代码的排版。
* **内部实现**：工作区中作为 Rust 库的各个 crate、HIR，以及 `target/` 下的文件。

## 从源码构建

Telvax 使用 `rust-toolchain.toml` 中指定的 nightly Rust 构建。每个 1.x 版本都会注明构建它时使用的 nightly，构建该版本需要那一版；更新的 nightly 也许可以。不承诺稳定版工具链适用于 1.0。

## 发布

1.0.0 及其后的版本以正式发布（release）而不是预发布（pre-release）的形式发布。预发布是带有后缀的版本（如 `1.1.0-rc.1`），用于在对应正式版之前测试；它有二进制文件和镜像，但没有 VS Code 扩展，因为 Marketplace 不接受带后缀的版本。每个版本的变化见[新特性](https://github.com/telvax/telvax/blob/main/CHANGELOG.md)，凡是程序或脚本可能察觉到的**变化**都会带有变更说明。
