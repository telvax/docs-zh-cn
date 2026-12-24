> 译自 [telvax/telvax@94d3c4f](https://github.com/telvax/telvax/commit/94d3c4f66bf8fcc1f3f4bbd556827c6e55a4dc02)（`docs/guide/models.md`）。

# 运行预训练模型（ONNX）

Telvax 使用 `std.onnx` 运行导出为 [ONNX](https://onnx.ai) 格式的模型，并用 `std.tokenize` 把文本转换成模型读取的 id。用 PyTorch 或 Hugging Face Transformers 训练的模型只需用 Optimum 导出一次，之后就不再需要 Python：程序、模型和分词器文件就足够了。翻译（MarianMT）和命名实体识别（BERT、DistilBERT）是基于这两个模块用 Telvax 编写的包。

## 运行时与能力

`std.onnx` 和 `std.tokenize` 属于普通的 `telvax` 二进制文件：函数签名始终存在，程序照常检查。ONNX Runtime 本身并不链接进二进制文件。首次使用模型时，Telvax 会从 `TELVAX_CAP_PATH`（一个文件或目录）加载共享库，或者默认从

```sh
~/.telvax/caps/<target>/onnx-runtime-<version>/
```

加载。用 `tvpm` 安装：

```sh
tvpm install onnx-runtime            # 当前目标最新的兼容构件
tvpm install onnx-runtime@1.32.0     # 指定版本
tvpm caps                            # 列出已安装的能力及版本
tvpm remove onnx-runtime
```

如果没有安装库，或者找到的库不兼容，`std.onnx.load` 会返回一条错误：

```text
std.onnx: ONNX Runtime is not installed; run `tvpm install onnx-runtime`
```

错误还会列出所有搜索过的路径以及最后一次失败的原因。`std.tokenize` 不需要任何库：tokenizers 是纯 Rust 实现，留在核心中，所以即使尚未安装任何东西，普通二进制文件也能使用它。

`<target>` 目录是你这个二进制文件的 Rust 目标三元组（例如 `aarch64-unknown-linux-gnu`），`<version>` 是 `ort` 构建时对应的 ONNX Runtime 次版本（本版本是 `1.32.0`）；其他已安装的版本也会尝试，`ort` 会在接受之前检查库自身的版本。

<a id="the-transitional-static-build"></a>

### 过渡性静态构建

> **已弃用：** 独立的 `telvax-onnx` 构建是过渡性的产物。它只保留一个版本，然后会被移除。请改用普通二进制文件加 `tvpm install onnx-runtime`：这样可避免旧的静态链接及其 glibc、libstdc++ 兼容问题，并且只给用到它的平台下载运行时。`ghcr.io/telvax/telvax:<version>-onnx` 镜像在过渡期间仍保留。

在 `telvax-onnx` 移除之前，`onnx` Cargo feature 仍会在构建时把 ONNX Runtime 链接进二进制文件。关闭动态能力来构建它，以免两者冲突：

```sh
cargo build -p telvax_cli --no-default-features --features live,tables,onnx
```

`telvax-onnx-*` 发布构件和 `ghcr.io/telvax/telvax:<version>-onnx` 镜像仍来自该构建；它们已弃用。新程序应使用普通二进制文件加 `tvpm install onnx-runtime`。Docker 镜像通过构建参数获取该能力，Colab 则安装普通二进制文件后运行 `tvpm install onnx-runtime`。

在 Windows 上，静态归档包含 `telvax.exe` 和 `tvpm.exe`。x86-64 构建要求 CPU 支持 [x86-64-v3](https://en.wikipedia.org/wiki/X86-64#Microarchitecture_levels) 指令集（Haswell/Excavator 或更新）：这是 `ort` 使用的预编译 ONNX Runtime 二进制文件的最低要求。

发布中不包含 Intel Mac：`ort` 在 2.0.0-rc.11 中移除了 `x86_64-apple-darwin` 预编译库，到 rc.15 仍未提供。使用普通二进制文件时，请自备 Intel 版 ONNX Runtime 动态库并让 `TELVAX_CAP_PATH` 指向它；上面那个静态构建已不再需要：

```sh
TELVAX_CAP_PATH=/path/to/libonnxruntime.dylib telvax run app.tvx main
```

## 导出模型

```sh
pip install "optimum[onnxruntime]" transformers sentencepiece torch
optimum-cli export onnx --model Helsinki-NLP/opus-mt-en-es --task text2text-generation-with-past models/en-es
optimum-cli export onnx --model dslim/distilbert-NER --task token-classification models/ner
```

这一步在 Python 中只做一次，用来生成文件；之后不再运行任何 Python 代码。

## 图像预处理与 Python 的一致性

迁移过来的图像流水线通常会先用 Pillow 或 `tf.image` 预处理，再送入 ONNX 模型。`std.image` 生成的张量与默认 `antialias=False` 的 `tf.image.resize` 相同，其 `normalize` 也使用相同的算术。下表是 Kaggle 水果基准上的实测对比（真实的 200x200 和非方形 JPEG/PNG 源缩放到 160x160，ImageNet 均值/标准差，NHWC `f32`）；差值是 12 张图像中观察到的最大逐像素绝对差，除特别说明外以 8 位色阶计。

| 步骤 | Telvax | Python 参照 | 实测差值 |
|---|---|---|---|
| 解码 | RGB `f32`，字节/255 | Pillow `convert("RGB")`、`np.asarray / 255` | PNG 完全一致；JPEG 为解码器级别（几个 /255） |
| `normalize` | 在 `f64` 中计算 `(t - mean) / std`，最后一次转换为 `f32` | 在 `float32` 中同样计算 | 一个 `f32` ulp：归一化单位下 2.4e-7 |
| `resize`，放大 | 在 `f64` 中做中心对齐的双线性插值，最后一次转换 | Pillow BILINEAR | 最多 1/255（Pillow 将输出舍入到 8 位） |
| `resize`，缩小 | 在 `f64` 中做中心对齐的双线性插值，最后一次转换 | Pillow BILINEAR | 在水果图像上最高约 80/255 |

最后一行解释了两条水果分类流水线之间较小的准确率差距。`std.image.resize` 与
`tf.image.resize(..., method="bilinear", antialias=False)` 的差在 0.0025/255 以内（纯 `f32` 舍入），
而 Pillow 的 BILINEAR **在缩小时会按缩小倍数加宽滤波器**，也就是做了抗锯齿：Pillow 的输出与
`tf.image.resize(..., antialias=True)` 的差在 1/255 以内。因此 Telvax 和 Pillow 基线使用的是两种
不同但同样有效的重采样器，缩小阶段的差异经过冻结的主干网络和拟合的分类头之后，体现为很小的准确率差。
通道顺序（RGB、NHWC）和 `normalize` 并不是原因。

若要让两条流水线的数值对齐：

* 要在 Python 中复现 Telvax，请用 `tf.image.resize(x, (160, 160), method="bilinear", antialias=False)` 缩放，
  并以 `float32` 归一化；一个 ulp 的 `normalize` 差异可以忽略。
* 要在 Telvax 中复现 Pillow 基线，请在 Python 侧先用 Pillow 缩放并导出图像，把得到的像素当作固定输入。
  `resize` 内核本身是确定性的：一个展平通道值为 `j/48` 的 4x4 张量缩放到 2x2 会得到
  `[[0.15625, 0.177083, 0.197917], [0.28125, 0.302083, 0.322917]], [[0.65625, 0.677083, 0.697917], [0.78125, 0.802083, 0.822917]]`；
  `runtime/tests/image.rs` 中的回归测试检查该张量，`docs/guide/images.md` 记录了插值的约定。

## `std.onnx` 和 `std.tokenize`

```telvax
from std.onnx import OnnxModel

fn main() -> Result[Text, Text]:
    let model = std.onnx.load("models/classifier.onnx")?
    std.io.println(std.json.stringify(model.inputs()))    # [["input", "float32", [1, 16, 96]]]
    let x = std.onnx.floats(values, [1, 16, 96])
    let out = model.run({"input": x})?
    Ok(f"{out["scores"].floats()}")
```

* `std.onnx.load(path)` 返回一个模型；`inputs()` 和 `outputs()` 列出每个名称、元素类型和形状。
* `model.run({name: value})` 按名称返回输出。值是一个 `OnnxValue`，即按 ONNX Runtime 的方式保存的张量，因此输出可以直接作为输入返回（解码器的键值缓存），无需经过 Telvax 列表。`std.onnx.ints` 和 `std.onnx.floats` 从列表和形状创建这样的值；`std.onnx.from_tensor(t)` 不复制缓冲区即可包装一个 f32 `Tensor`；`floats()`、`ints()` 和 `shape()` 读取它们。
* 对于多张图像，`std.tensor.stack(images)` 组成一个批次张量，`model.run_batch(t, chunk?)` 以每次 `chunk` 行的 ONNX Runtime 调用对其进行分类，返回第一个输出，其中每行按列表顺序对应一张图像。省略 `chunk` 时根据张量形状选择（每次调用约 16 MB 输入，限制在 32–128 行）；`0` 表示一次调用处理整个批次。调用次数少可以省去分发开销，但堆叠和拆分成本更高，所以 32–128 是开始调优的区间：在 Kaggle 水果验证集上，一次处理 5000 张图像比按 64 行分块慢 2 倍（#581）。`out.rows(width)` 在本地把连续的 f32 缓冲区拆成特征行，无需在解释器中做 `floats()` + `slice` 循环（#580）。
* `top_k` 和 `take_rows` 直接在值上运行：在束搜索的每一步从 6 万个词的词表中选出最佳 token，以及对束重新排序。
* `std.tokenize.load("tokenizer.json")` 读取 Hugging Face 模型附带的文件；`std.tokenize.sentencepiece(model, vocab)` 读取 SentencePiece 模型（MarianMT 使用的那种）。`encode(text)` 给出 `ids()`、`tokens()`、`offsets()` 和 `words()`，`decode(ids)` 把 id 转换回文本。

## 常驻设备的张量与 Telvax 自己的内核

`std.onnx` 通过执行提供器运行整个模型（RFC 0038）。对于用 Telvax 自己写的算术，张量也可以从一个操作到下一个一直留在 GPU 上。这需要启用 `gpu` 特性的构建（`wgpu`：Linux 和 Windows 上是 Vulkan，macOS 上是 Metal，可用时还有 DirectX）：

```telvax
fn forward(a: Tensor[f32, 4, 4], b: Tensor[f32, 4, 4]) -> Tensor[f32, 4, 4]:
    let x = std.tensor.to_device(a)          # the one host-to-device copy
    let y = std.tensor.to_device(b)
    std.tensor.matmul(std.tensor.scale(std.tensor.add(x, y), 0.5), y)
```

`to_device` 给出一个元素存放在设备缓冲区中的张量。本地值记录其形状、拥有该缓冲区的设备，以及一个设备地址（对 Telvax 分配的缓冲区是不透明句柄，对接收的缓冲区则是真正的 CUDA/DLPack 指针）。克隆会共享该缓冲区。下面的内核让操作数和结果都留在这个缓冲区上；链式表达式的中间结果也留在那里：

| 操作 | 内核 |
|---|---|
| `std.tensor.add`、`std.tensor.mul` | 每个输出元素一个 `f32`，逐元素计算 |
| `std.tensor.scale` | 每个元素乘以一个标量 |
| `std.tensor.matmul` | 行优先 `[M, K] x [K, N]`（或 `[K]`），分块 `f32` 乘积 |
| `std.tensor.sub`、`div`、`relu`、`sigmoid`、`softmax` | 也可用于设备缓冲区 |

主机缓冲区上的解释器是正确性的参照：对于同一颗种子，设备结果与它在单精度容差内一致（CPU 路径以 `f64` 累加，设备内核以 `f32` 累加）。用 `cargo test -p telvax_runtime --features gpu --test device_tensor` 运行测试。

### 设备复制规则

* **只有 `to_device` 和 `to_host` 会做传输。** 内核绝不会经由主机复制操作数或中间结果。`telvax build --emit device` 打印程序所需的内核和传输，并指出使某个函数不受支持的 `std.tensor` 调用。
* **不会隐式复制到其他 API。** 设备张量是本地对象，不是主机 `Tensor`。要传给模型、表或 JSON，必须先调用 `std.tensor.to_host(t)`，这是唯一一次显式的设备到主机复制。`std.onnx.from_tensor` 不复制即可包装主机 f32 张量；它不接收设备张量。
* **外来指针只传递，不改动。** Python 桥接把 `__cuda_array_interface__` 缓冲区和 CUDA DLPack capsule 接收为本地设备张量：指针、设备序号和形状在穿过 Telvax 程序往返后原样保留（指针相等性测试覆盖 NumPy、PyTorch 和 JAX 的主机 capsule，以及真实的 PyTorch CUDA 张量）。Telvax 不会在自己未分配的缓冲区上运行内核，也不会悄悄把它复制到主机：请先用 `telvax.to_device` 显式上传。Telvax 管理的 wgpu 缓冲区只有不透明句柄，没有 CUDA 地址，所以它的 `__cuda_array_interface__` 和 `__dlpack__` 会被拒绝，而不是把一个不可用的指针交给框架。要直接在驱动分配的 CUDA 缓冲区上运行内核需要 CUDA 主机启动器，本次改动没有加入它；Windows 上的设备路径是 wgpu 的 Vulkan/DX12 内核。这与 CPU DLPack 导入已遵循的“不静默复制”规则一致。
* **Vulkan 覆盖 NVIDIA 和 AMD。** 在 Windows 和 Linux 上，wgpu 的 Vulkan 后端可在两家厂商的 GPU 上运行这些内核。`cuda_array_interface` 仅适用于 NVIDIA；AMD 互操作通过 DLPack 或 Vulkan 进行。在选择受支持的 AMD GPU 与发行版之前，没有 ROCm 内核路径（Radeon RX 5600 XT / gfx1010 不在 MIGraphX 的支持列表中）。RFC 0038 的模型提供器仍留在 `std.onnx`：本节讲的是 Telvax 自己的张量内核，而不是模型推理。

### 与 `std.onnx` 的比较

`std.onnx` 是另一条路径：它通过 ONNX Runtime 的执行提供器（`cpu`、`cuda`、`tensorrt`、`directml`、`coreml`，RFC 0038）运行整个导出的模型，而上面这些是 Telvax 自己的 f32 张量内核。要在同一份数据上比较两者，导出一个单输入 `[256, 256]` f32 `x` 产生 `MatMul(x, x)` 的小模型：

```sh
python -c "import onnx; from onnx import helper, TensorProto; x=helper.make_tensor_value_info('x',TensorProto.FLOAT,[256,256]); y=helper.make_tensor_value_info('y',TensorProto.FLOAT,[256,256]); g=helper.make_graph([helper.make_node('MatMul',['x','x'],['y'])],'mm',[x],[y]); m=helper.make_model(g,opset_imports=[helper.make_opsetid('',17)]); onnx.save(m,'mm.onnx')"
tvpm install onnx-runtime
TELVAX_ONNX_MODEL=mm.onnx TELVAX_CAP_PATH=/path/to/libonnxruntime.so.1.32.0 \
  cargo run -p telvax_bench --features gpu --bin device_kernels --release
```

基准程序会在同一批带种子的数据上打印解释器、设备内核路径与 `std.onnx` 的结果，以及相对 `std.onnx` 的最大绝对差值。`TELVAX_ONNX_PROVIDER=cuda` 需要 `tvpm install onnx-runtime-cuda` 和一块 NVIDIA GPU；在 Windows 上提供器可以是 `directml`。PyTorch/CUDA 张量可以通过 `telvax.from_dlpack` 和一个原样返回输入的程序（指针相等性往返）不经主机复制交给设备内核，或者用 `telvax.to_device` 一次性上传后做算术运算。

`telvax build --emit ptx`（需要 LLVM）会为 CUDA 驱动 API 生成等价的 PTX 内核，并报告每一个没有对应内核的 `std.tensor` 操作。原生 CPU 后端不能拥有设备缓冲区，所以使用 `to_device`/`to_host` 的函数会报告该构造不受支持，并留在解释器路径上；参见 `docs/design/open-issues.md`。

## 包

| 包 | 功能 | 对照验证 |
|---|---|---|
| [`marian`](https://github.com/telvax/marian) | 针对 `opus-mt` 模型的 `load(dir)` 和 `translate(translator, text)`，使用 `generate` 的束搜索 | `transformers`：50 句中有 50 句完全相同，英语到西班牙语 |
| [`ner`](https://github.com/telvax/ner) | `load(dir, rename)` 和 `entities(recognizer, text)`，即 token-classification 流水线的 `simple` 聚合方式 | `transformers`：相同的片段、标签和分数（四位小数） |

这两个包读取由 `optimum-cli export onnx` 写入的文件夹，不下载任何内容，并且只用 Telvax 标准库实现。`model-multilingual-translator` 和 `personal-data-pseudonymizer` 的移植版本使用的就是它们。

## 速度

在 2 个核心上端到端测量，取 5 次的中位数，包含模型加载，与 Python 中的相同程序对比（`transformers` 基于 PyTorch，CPU）：

| 程序 | Python | Telvax |
|---|---|---|
| 翻译 50 个句子，英语到西班牙语 | 29.8 s | 14.1 s |
| 对一段文本做假名化（用 BERT 模型识别人名和地名） | 5.21 s | 0.68 s |

具体数字取决于机器和模型；脚本位于仓库的 `benchmarks/ports/` 中。

## 梯度检查点（激活重计算）

`std.autograd.checkpoint(tape, segment)` 把训练步骤中的一段绑定到一个临时的局部 tape：外部图中只保存该段从外部读取的张量（捕获的输入）和这一段闭包。在 `backward` 期间，该段会在新的局部 tape 上重新执行，其伴随变量在那里传播，然后丢弃局部 tape，再继续反向遍历。梯度与不使用检查点的路径逐位一致，因为同样的内核和伴随变量以同样的顺序运行；`no_grad` 和 `freeze` 可与它组合使用。

权衡是用激活内存换取重计算时间。在一个 4 块的 `[4 -> 4]` CPU 夹具上
（`autograd::tests::checkpoint_reduces_retained_activations_with_bit_parity`，2 vCPU aarch64，debug 构建，3 次取最好）：

| 记录方式 | 图节点数 | 保留的激活字节数 | 前向 + 反向 |
|---|---:|---:|---:|
| 普通 | 14 | 3688 | 736 us |
| 4 块全部检查点 | 9 | 2408（-35%） | 1056 us（+43%） |

节省的量随检查点块数和每块激活大小的增长而增长，因为中间结果不会保留在外部 tape 中；代价是在 `backward` 期间对每个检查点段多做一次前向传播。对于长序列的真实解码器，请隔块对 transformer 块做检查点，而不是对每一层线性层都做，以平衡显存和单步时间。

GPU 解码器上的峰值显存降幅，以及检查点段的原生 MLIR 降级尚未测量：常驻设备的自动微分推迟到 RFC 0049 / #622，原生后端目前仍把 `std.autograd` / `std.optim` 调用诊断为不受支持。参见 `docs/design/status.md`。
