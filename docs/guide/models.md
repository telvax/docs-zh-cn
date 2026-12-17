<a id="the-transitional-static-build"></a>

> 译自 [telvax/telvax@a8d67dd](https://github.com/telvax/telvax/commit/a8d67ddec0cf22a982a658a00e3e4b5bbb1198b3)（`docs/guide/models.md`）。

# 运行预训练模型（ONNX）

Telvax 使用 `std.onnx` 运行导出为 [ONNX](https://onnx.ai) 格式的模型，并用 `std.tokenize` 把文本转换成模型读取的 id。用 PyTorch 或 Hugging Face Transformers 训练的模型只需用 Optimum 导出一次，之后就不再需要 Python：程序、模型和分词器文件就足够了。翻译（MarianMT）和命名实体识别（BERT、DistilBERT）是基于这两个模块用 Telvax 编写的包。

## 构建

`std.onnx` 和 `std.tokenize` 会把 ONNX Runtime 链接进二进制文件，因此默认构建和 `lite` 构建不包含它们：在这些构建中，这两个模块的所有函数都会报错说明这一点。它们位于 `telvax-onnx` 构建中，该构建在 CPU 上运行。每个版本都为 Linux（x86_64 和 arm64）、macOS（Apple 芯片）和 Windows（x86_64）提供该构建，形式为 `telvax-onnx-<target>.tar.gz` 及其 `.sha256`，以及镜像 `ghcr.io/telvax/telvax:<version>-onnx`（或 `latest-onnx`）：

```sh
# the release assets: telvax-onnx-x86_64-unknown-linux-gnu, telvax-onnx-aarch64-unknown-linux-gnu,
# telvax-onnx-aarch64-apple-darwin, telvax-onnx-x86_64-pc-windows-msvc
curl -fsSLO https://github.com/telvax/telvax/releases/latest/download/telvax-onnx-x86_64-unknown-linux-gnu.tar.gz
tar -xzf telvax-onnx-x86_64-unknown-linux-gnu.tar.gz        # telvax and tvpm

docker run --rm ghcr.io/telvax/telvax:latest-onnx --version
```

在 Windows 上，压缩包包含 `telvax.exe` 和 `tvpm.exe`。x86-64 构建要求 CPU 支持 [x86-64-v3](https://en.wikipedia.org/wiki/X86-64#Microarchitecture_levels) 指令集（Haswell/Excavator 或更新）：这是 `ort` 使用的预编译 ONNX Runtime 二进制文件的最低要求。

发布中不包含 Intel Mac：`ort` 在 2.0.0-rc.11 中移除了 `x86_64-apple-darwin` 预编译库，到 rc.15 仍未提供。在 Intel Mac 上，请使用 `onnx` feature 从源码构建（或提供自己的 Intel ONNX Runtime 动态库，并使用 ort 的 `load-dynamic` 模式）：

```sh
cargo install telvax_cli --features onnx
```

## 导出模型

```sh
pip install "optimum[onnxruntime]" transformers sentencepiece torch
optimum-cli export onnx --model Helsinki-NLP/opus-mt-en-es --task text2text-generation-with-past models/en-es
optimum-cli export onnx --model dslim/distilbert-NER --task token-classification models/ner
```

这一步在 Python 中只做一次，用来生成文件；之后不再运行任何 Python 代码。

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
* `model.run({name: value})` 按名称返回输出。值是一个 `OnnxValue`，即按 ONNX Runtime 的方式保存的张量，因此输出可以直接作为输入返回（解码器的键值缓存），无需经过 Telvax 列表。`std.onnx.ints` 和 `std.onnx.floats` 从列表和形状创建这样的值；`floats()`、`ints()` 和 `shape()` 读取它们。
* `top_k` 和 `take_rows` 直接在值上运行：在束搜索的每一步从 6 万个词的词表中选出最佳 token，以及对束重新排序。
* `std.tokenize.load("tokenizer.json")` 读取 Hugging Face 模型附带的文件；`std.tokenize.sentencepiece(model, vocab)` 读取 SentencePiece 模型（MarianMT 使用的那种）。`encode(text)` 给出 `ids()`、`tokens()`、`offsets()` 和 `words()`，`decode(ids)` 把 id 转换回文本。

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
