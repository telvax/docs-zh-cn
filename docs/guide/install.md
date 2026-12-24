> 译自 [telvax/telvax@94d3c4f](https://github.com/telvax/telvax/commit/94d3c4f66bf8fcc1f3f4bbd556827c6e55a4dc02)（`docs/guide/install.md`）。

# 安装 Telvax

Telvax 是命令行工具：包含两个程序 `telvax` 和 `tvpm`（包管理器），以及一个可选的版本管理器 `telvaxup`。它不需要其他软件，安装完成后也不会打开任何窗口。

## macOS 和 Linux

打开终端并运行：

```sh
curl -fsSL https://raw.githubusercontent.com/telvax/telvax/main/scripts/install.sh | sh
```

然后打开一个新的终端检查：

```sh
telvax --version
```

脚本会下载最新的稳定版本、校验其校验和，把程序放到 `~/.telvax/bin`，并把该目录加入 shell 启动文件中的 `PATH`。如果发布归档中包含 `telvaxup`，它也会一并安装。

> **macOS 与 Gatekeeper：** 这些程序没有用 Apple Developer ID 签名，所以 macOS 可能会在首次运行时拦下它，提示“Apple 无法验证此 App 是否不含恶意软件”。打开**系统设置 → 隐私与安全性**，找到关于 `telvax` 的提示并选择**仍要打开**。在终端中也可以用 `xattr -d com.apple.quarantine ~/.telvax/bin/telvax ~/.telvax/bin/tvpm` 完成同样的操作（请替换成你实际安装的程序路径）。这是 Apple 的签名检查；保证下载内容与发布内容一致的是安装脚本校验的校验和。

## Windows

在 PowerShell 中：

```powershell
irm https://raw.githubusercontent.com/telvax/telvax/main/scripts/install.ps1 | iex
```

打开一个新的终端并运行 `telvax --version`。Windows 构建较新：它由 CI 编译和测试，不是手工编译，并且没有原生后端。

## 运行环境

| 系统 | 处理器 | 要求 |
|---|---|---|
| macOS | Apple 芯片 | macOS 11 或更新 |
| macOS | Intel | macOS 10.12 或更新 |
| Linux | x86_64、arm64 | glibc 2.35 或更新（Ubuntu 22.04、Debian 12+） |
| Windows | x86_64 | |

在其他系统上，macOS 和 Linux 的脚本会从源码构建，这需要 [Rust](https://rustup.rs)。

## 选项

在运行脚本之前设置这些变量：

| 变量 | 作用 |
|---|---|
| `TELVAX_LITE=1` | 约 10 MB 的精简构建，不含 SQL 和 Parquet（完整版约 50 MB） |
| `TELVAX_HOME=dir` | 安装到 `dir/bin` |
| `TELVAX_NO_MODIFY_PATH=1` | 不修改你的 `PATH` |

```sh
curl -fsSL https://raw.githubusercontent.com/telvax/telvax/main/scripts/install.sh | TELVAX_LITE=1 sh
```

安装指定版本：`curl -fsSL .../install.sh | sh -s -- 1.0.0`，或者在执行 PowerShell 命令之前设置 `$env:TELVAX_VERSION = "1.0.0"`。

## 用安装脚本选择渠道

`scripts/install.sh` 和 `scripts/install.ps1` 是所有渠道的统一入口。默认情况下它们安装自带全部内容的发布归档（无需配置仓库，适用于每一次发布）。设置 `TELVAX_METHOD` 可以改为交由原生包管理器安装：

| `TELVAX_METHOD` | 渠道 | 要求 |
|---|---|---|
| `apt` | Debian / Ubuntu，通过 Telvax APT 仓库 | root（`sudo`） |
| `dnf` | Fedora / RHEL，通过 Telvax DNF 仓库 | root（`sudo`） |
| `pacman` | Arch Linux，通过 Telvax 仓库 | root（`sudo`） |
| `brew` | Homebrew | `brew` |
| `scoop` | Scoop | `scoop` |
| `winget` | winget | PowerShell |

```sh
curl -fsSL https://raw.githubusercontent.com/telvax/telvax/main/scripts/install.sh | sudo TELVAX_METHOD=apt sh
```

在 Windows 上，运行 `install.ps1` 之前设置 `$env:TELVAX_METHOD = "winget"`（或 `"scoop"`）：

```powershell
$env:TELVAX_METHOD = "winget"; irm https://raw.githubusercontent.com/telvax/telvax/main/scripts/install.ps1 | iex
```

`apt` 和 `dnf` 方式会先运行 `scripts/apt-setup.sh` 和 `scripts/dnf-setup.sh`。这两个脚本以及 `pacman` 方式都需要下面描述的托管 Linux 包仓库已经发布。

## 原生 Linux 包（APT、DNF、Arch）

每次发布都会从官方压缩包（在逐个校验 `.sha256` 之后）为 x86_64 和 arm64 构建原生包：

| 包 | 系统 | 安装内容 | 依赖 |
|---|---|---|---|
| `.deb` | Debian 12+、Ubuntu 22.04+（`amd64`、`arm64`） | `/usr/bin/telvax`、`/usr/bin/tvpm`、`/usr/share/doc/telvax/copyright` | `libc6 >= 2.35` |
| `.rpm` | Fedora、RHEL 及兼容系统（`x86_64`、`aarch64`） | `/usr/bin/telvax`、`/usr/bin/tvpm` | `glibc >= 2.35` |
| `.pkg.tar.zst` | Arch Linux（`x86_64`、`aarch64`） | `/usr/bin/telvax`、`/usr/bin/tvpm` | `glibc>=2.35` |

`.deb`、`.rpm`、`.pkg.tar.zst`、`PKGBUILD` 以及仓库配置片段都会附在每次发布中，因此即使在托管仓库出现之前，也可以直接用 `dpkg -i`、`rpm -i` 或 `pacman -U` 安装。

发布工作流还会写入仓库元数据 —— APT 的 `Packages.gz` 和 `Release`、DNF 的 `repodata`（`repomd.xml` 和 `primary.xml.gz`）以及 Arch 的 `telvax.db.tar.gz` —— 用于托管在 `https://telvax.github.io/packages/` 的静态仓库（`telvax/packages` 的 `gh-pages` 分支），方式与[注册表](https://telvax.github.io/registry)相同。**`telvax/packages` 仓库及其 `gh-pages` 上的 GitHub Pages 已存在，但只有在设置了 `PACKAGES_TOKEN` 密钥（一个有推送权限的令牌）之后，才会向其中发布包**；此后稳定版本会自动发布仓库，预发布版本只附加包文件。在完成这项设置之前，下面的配置脚本会给出明确的提示并停止，不会配置任何仓库。

**Debian / Ubuntu：**

```sh
curl -fsSL https://raw.githubusercontent.com/telvax/telvax/main/scripts/apt-setup.sh | sudo sh
sudo apt-get install -y telvax
```

**Fedora / RHEL：**

```sh
curl -fsSL https://raw.githubusercontent.com/telvax/telvax/main/scripts/dnf-setup.sh | sudo sh
sudo dnf install -y telvax
```

**Arch Linux：** 把仓库加入 `/etc/pacman.conf` 并安装：

```ini
[telvax]
Server = https://telvax.github.io/packages/
SigLevel = Never
```

```sh
sudo pacman -Sy telvax
```

或者，运行 `curl -fsSL https://telvax.github.io/packages/install-telvax.sh | sudo sh` 会按当前系统上可用的 APT、DNF 或 pacman 进行配置。静态仓库的布局如下：

| 渠道 | 配置 | 基础 URL |
|---|---|---|
| APT | `deb [signed-by=/usr/share/keyrings/telvax-archive-keyring.gpg] https://telvax.github.io/packages/ stable main` | `https://telvax.github.io/packages/` |
| DNF | `/etc/yum.repos.d/telvax.repo`，包含 `baseurl=https://telvax.github.io/packages/`、`gpgcheck=1`、`gpgkey=https://telvax.github.io/packages/KEY.gpg` | `https://telvax.github.io/packages/` |
| Arch | `[telvax] Server = https://telvax.github.io/packages/` | `https://telvax.github.io/packages/` |

**签名：** 当仓库密钥 `PACKAGES_GPG_KEY`（ASCII 封装的私钥，可选 `PACKAGES_GPG_PASSPHRASE`）被设置时，工作流会导出 `KEY.gpg`，并签名 APT 的 `InRelease`/`Release.gpg`、DNF 的 `repodata/repomd.xml.asc` 以及 Arch 的 `telvax.db.sig`。配置脚本随后会自动下载并校验密钥（`signed-by=`、`gpgcheck=1`、`pacman-key` 加 `SigLevel = Required`）。**没有该密钥时仓库是无签名的**：`apt-setup.sh` 使用 `[trusted=yes]`，`dnf-setup.sh` 写入 `gpgcheck=0`，Arch 片段使用 `SigLevel = Never`，因此完整性只依赖 HTTPS。如果你希望验证签名，请在发布仓库之前配置 `PACKAGES_GPG_KEY`。

**Alpine：** 目前还没有生成 `.apk` 包；请在 Alpine 上使用发布归档或从源码构建。

## 版本管理器（`telvaxup`）

`telvaxup` 用于安装和切换 Telvax 的各个发布版本。它包含在 `install.sh` 和 `install.ps1` 安装的发布归档中，也可以单独安装：

```sh
curl -fsSL https://raw.githubusercontent.com/telvax/telvax/main/scripts/install-telvaxup.sh | sh
```

在 Windows 上，用 PowerShell：

```powershell
irm https://raw.githubusercontent.com/telvax/telvax/main/scripts/install-telvaxup.ps1 | iex
```

这些一行命令会下载 `telvaxup-<target>.tar.gz`（Windows 上是 `.zip`），并从最新版本校验其 `.sha256`；当没有归档时，回退到 `cargo install --locked --git https://github.com/telvax/telvax telvaxup`。它们会把 `telvaxup` 放进 `~/.telvaxup/bin`，并把 `~/.telvaxup/shims` 加入你的 `PATH`（用 `TELVAXUP_HOME` 覆盖根目录，用 `TELVAXUP_NO_MODIFY_PATH=1` 跳过修改 `PATH`）。

```sh
telvaxup install 1.0.5         # 下载并安装一个版本（--use 激活它，--no-use 不激活）
telvaxup use 1.0.5             # 选择已安装的版本
telvaxup list                  # 列出已安装的版本（* 标记当前激活的版本）
telvaxup uninstall 1.0.5       # 删除已安装的版本
```

另外还有 `telvaxup active`、`telvaxup current`、`telvaxup shims` 和 `telvaxup self update`；运行 `telvaxup --help` 查看完整列表。也支持 `1.1.0-rc.2` 这样的预发布版本。

## CLI 快捷命令

`telvax` 命令包含日常项目和工具链操作的快捷命令：

| 命令 | 作用 |
|---|---|
| `telvax new <name>` | 创建项目（`--lib`、`--template lib\|job\|service`），委派给 `tvpm new` |
| `telvax init` | 在当前目录初始化项目（`tvpm init`） |
| `telvax add <name>[@req]` | 添加依赖（`tvpm add`） |
| `telvax publish` | 发布当前包（`tvpm publish`） |
| `telvax upgrade [version]` | 更新编译器（`telvaxup` 或 `telvax self`） |
| `telvax env [list\|use\|install\|uninstall\|active] [version]` | 管理已安装的编译器版本（`telvaxup`） |
| `telvax doctor` | 报告当前构建能做什么以及它是如何配置的 |

## 可选的原生能力

普通的 `telvax` 二进制文件很小：它不带 ONNX Runtime。如果程序使用 `std.onnx`，用 `tvpm` 安装一次该能力即可：

```sh
tvpm install onnx-runtime          # 与你的 telvax 二进制及平台匹配的版本
tvpm caps                          # 列出已安装的能力及其版本
tvpm remove onnx-runtime
```

库会放到 `~/.telvax/caps/<target>/<name>-<version>/`。设置 `TELVAX_CAP_PATH` 可以把能力放到别处（可执行文件会先在那里查找）。每个构件都通过 HTTPS 从官方发布下载，并对照其 `.sha256` 校验；其他平台的能力，或为其他 ONNX Runtime 次版本构建的能力，都会被拒绝并同时报出两个版本。参见[命令行参考](../reference/cli.md#native-capabilities)和[运行模型](models.md)。

> **已弃用：** 独立的 `telvax-onnx` 静态构建是过渡性的产物，只保留一个版本然后移除。不要用它做新的安装：请安装上面的普通 `telvax` 二进制，再运行 `tvpm install onnx-runtime`。过渡期间仍保留 `telvax-onnx-*` 构件和 `<version>-onnx` 镜像。参见[过渡性静态构建](models.md#the-transitional-static-build)。

## 更新与卸载

```sh
telvax self update       # 最新的稳定版本
telvax self uninstall    # 删除程序和 PATH 中的那一行
```

`telvax self` 不在 1.0.0 中：在那个版本里，重新运行安装脚本来更新，删除 `~/.telvax` 来卸载。对于原生包，请改用包管理器（`apt upgrade`、`dnf upgrade`、`pacman -Syu`）或 `telvaxup`。

## 其他方式

* **Homebrew**，适用于 macOS 和 Linux：

  ```sh
  brew install telvax/tap/telvax
  ```

  formula 由每次发布生成，带有适用于你系统的归档校验和。用 `brew upgrade telvax` 升级。

* **Scoop**，适用于 Windows：

  ```powershell
  scoop bucket add telvax https://github.com/telvax/scoop-bucket
  scoop install telvax
  ```

* **winget**，适用于 Windows：

  ```powershell
  winget install Telvax.Telvax
  ```

  用 `winget upgrade Telvax.Telvax` 升级。

这三个渠道都由发布流程生成：发布工作流会写入对应版本的 formula、bucket 和 winget 清单，以及各归档的校验和。当维护者启用 `PACKAGES_TOKEN` 时，Homebrew tap 和 Scoop bucket 会被推送；winget 清单则手工提交到 `microsoft/winget-pkgs`。在某个渠道发布首个版本之前，请使用上面的安装脚本或归档。

* **Docker**，`linux/amd64` 和 `linux/arm64`：

  ```sh
  docker run --rm -v "$PWD:/work" -w /work ghcr.io/telvax/telvax run app.tvx main
  ```
* **手工安装：** 从[发布页面](https://github.com/telvax/telvax/releases)下载适用于你系统的归档，对照其 `.sha256` 文件校验，然后把两个程序放到 `PATH` 中的某个目录。
* **从源码安装：** `cargo install --locked --git https://github.com/telvax/telvax telvax_cli telvax_pkg`。
* **pip / uv**，适用于 macOS、Linux 和 Windows。PyPI 上的 `telvax-cli` 包包含原生程序：不运行任何 Python 代码，适用于你系统的 wheel 由该系统的发布归档构建。

  ```sh
  uv tool install telvax-cli      # 或者：pipx install telvax-cli
  telvax --version
  ```

  用 `uv tool upgrade telvax-cli` 升级，用 `uv tool uninstall telvax-cli` 删除。若要从 Python 调用 Telvax 或在 Jupyter 中使用，请改为安装 `telvax` 包；参见[运行模型](models.md)。

## 下一步

把下面这段保存为 `hello.tvx` 并运行 `telvax run hello.tvx`：

```telvax
fn main():
    print("hello")
```

然后阅读[导览](tour.md)。对于 VS Code，每次发布都会提供 `.vsix` 形式的扩展。
