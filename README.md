# llama.cpp b12977 · mmproj GPU Swap

[下载 Windows x64 版](https://github.com/xyxyx718/llama.cpp/releases/tag/b12977-mmproj-swap.1) · [查看本分支改动](https://github.com/xyxyx718/llama.cpp/compare/1579b02545274244eb159d204218d8dfab37baf0...482a44a1b02b6c1359f52c5df521d63527ce0aae)

当显存放得下语言模型和长上下文，却放不下额外的视觉投影器时，可以给 `llama-server` 加上 `--mmproj-gpu-swap`。平时视觉投影器留在 CPU。处理图片时，服务将注意力 KV 缓存暂存到系统内存，释放计算缓冲区，在 GPU 上完成视觉编码，再把投影器移回 CPU、恢复 GPU 上的 KV 缓存。模型层无需随图片请求来回搬运。代价是额外的系统内存和数据传输时间。

### 代码来源与本地修改

- 基于 [ggml-org/llama.cpp b12977](https://github.com/ggml-org/llama.cpp/tree/1579b02545274244eb159d204218d8dfab37baf0)。
- GPU swap 功能来自 [x2d7/llama-cpp-tq-mmproj-swap](https://github.com/x2d7/llama-cpp-tq-mmproj-swap) 的作者 2xd7。本分支移植了 [c2d46c9](https://github.com/x2d7/llama-cpp-tq-mmproj-swap/commit/c2d46c9c62d6448f6949abf69c47e8c5d924e079) 的 KV 缓存迁移和投影器切换，以及 [0becc3f](https://github.com/x2d7/llama-cpp-tq-mmproj-swap/commit/0becc3fe0e9548d4f7e83f07561a5e8f987d014d) 的计算缓冲区释放、多图共用一次切换和日志调整。
- [本地适配 28b8964](https://github.com/xyxyx718/llama.cpp/commit/28b896452) 更新了 KV 缓冲区访问方式、ISWA 参数初始化和服务端请求处理代码，使补丁适配 b12977。
- [本地修复 482a44a](https://github.com/xyxyx718/llama.cpp/commit/482a44a1b) 在释放或重载视觉上下文前，先释放每个 slot 的 `mtmd_batch` 并清空旧上下文指针，修复重复处理图片时遇到的 `mtmd.dll` 访问冲突。

### Windows 快速开始

解压整个 ZIP，保留 EXE 和 DLL 在同一目录。包内含 CUDA 13.5 运行库，目标架构为 **SM 8.9**。需要兼容的 NVIDIA 驱动和 Microsoft Visual C++ x64 运行库。模型和视觉投影器需自行准备。以下为单文件模型的 PowerShell 示例，请替换两个路径。

```powershell
.\llama-server.exe --list-devices
.\llama-server.exe -m ".\model.gguf" --mmproj ".\mmproj.gguf" --mmproj-gpu-swap --ctx-size 8192 --parallel 1 --host 127.0.0.1 --port 8097
```

启动后访问 [健康检查](http://127.0.0.1:8097/health)，通过 `/v1/chat/completions` 发送图片。使用分片模型时按模型要求补充分片参数。此功能仅用于 server，请勿同时加载 draft 模型。

本版在 RTX 4070 Ti SUPER 16 GB 上用 Qwen4-35B-A3B IQ2_S、BF16 mmproj、196608 上下文、Q8_0 KV 缓存验证过文本、单图、一次三图和连续四次图片请求。其他硬件和模型未验证。发布包编译时已包含 482a44a 的修复，当时尚未提交，因此 `--version` 显示 28b896452。

---

# llama.cpp

![llama.cpp](https://raw.githubusercontent.com/ggml-org/llama-brand/refs/heads/master/logo/svg/cover/llama-cpp/cover-llama-cpp-dark.svg)

<div align="center">

<b>LLM inference in C/C++</b>

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Release](https://img.shields.io/github/v/release/ggml-org/llama.cpp?color=brightgreen)](https://github.com/ggml-org/llama.cpp/releases?q=tag:v1)
[![Nightly](https://img.shields.io/github/v/release/ggml-org/llama.cpp?label=nightly&filter=b*&color=orange)](https://github.com/ggml-org/llama.cpp/releases?q=b)
[![Server](https://img.shields.io/github/actions/workflow/status/ggml-org/llama.cpp/server.yml?label=Server)](https://github.com/ggml-org/llama.cpp/actions/workflows/server.yml)
[![Docker](https://img.shields.io/github/actions/workflow/status/ggml-org/llama.cpp/docker.yml?label=Docker)](https://github.com/ggml-org/llama.cpp/actions/workflows/docker.yml)
[![Winget](https://img.shields.io/github/actions/workflow/status/ggml-org/llama.cpp/winget.yml?label=Winget)](https://github.com/ggml-org/llama.cpp/actions/workflows/winget.yml)

[v1.0.0](https://huggingface.co/blog/ggml-org/llama-cpp-v1) / [ggml](https://github.com/ggml-org/ggml) / [ops](https://github.com/ggml-org/llama.cpp/blob/master/docs/ops.md) / [maintainer PRs](https://github.com/ggml-org/llama.cpp/pulls?q=is%3Apr%20is%3Aopen%20draft%3AFalse%20(author%3Asanmai%20OR%20author%3Argerganov%20OR%20author%3AKitaitiMakoto%20OR%20author%3Adanbev%20OR%20author%3Aaldehir%20OR%20author%3Amax-krasnyansky%20OR%20author%3ACISC%20OR%20author%3Aggerganov%20OR%20author%3Aam17an%20OR%20author%3Ajhen0409%20OR%20author%3Abartowski1182%20OR%20author%3Anikwen%20OR%20author%3Ahipudding%20OR%20author%3Aravi9%20OR%20author%3AServeurpersoCom%20OR%20author%3Athelittlefireman%20OR%20author%3Apwilkin%20OR%20author%3Areeselevine%20OR%20author%3Angxson%20OR%20author%3Ajeffbolznv%20OR%20author%3Amarty1885%20OR%20author%3A0cc4m%20OR%20author%3ATitaniumtown%20OR%20author%3Aangt%20OR%20author%3AIMbackK%20OR%20author%3Aarthw%20OR%20author%3AJohannesGaessler%20OR%20author%3AORippler%20OR%20author%3Aruixiang63%20OR%20author%3Axctan%20OR%20author%3AmasterFoad%20OR%20author%3Aallozaur%20OR%20author%3AAndreas-Krebbel%20OR%20author%3Ayomaytk%20OR%20author%3Aaendk%20OR%20author%3Awine99%20OR%20author%3Agaugarg-nv%20OR%20author%3Ataronaeo%20OR%20author%3Aforforever73%20OR%20author%3Achaxu01%20OR%20author%3Alhez%20OR%20author%3AAlekseiNikiforovIBM%20OR%20author%3Anetrunnereve%20OR%20author%3Afairydreaming%20OR%20author%3Aynankani)%20sort%3Aupdated-desc) / [dev stats](https://github.com/ggml-org/llama.cpp-dev) / [lib llama API](https://github.com/ggml-org/llama.cpp/issues/9289) / [llama-server REST API](https://github.com/ggml-org/llama.cpp/issues/9291)

</div>

## Description

The main goal of `llama.cpp` is to enable LLM (and MLLM) inference with minimal setup and state-of-the-art performance on a wide range of hardware - locally and in the cloud.

The `llama.cpp` project is built on top of the [ggml](https://github.com/ggml-org/ggml) library.

## Quick start

A few options to get `llama.cpp` installed on your machine:

```bash
# curl
curl -LsSf https://llama.app/install.sh | sh

# powershell
irm https://llama.app/install.ps1 | iex
```

- Visit https://llama.app and follow the instructions
- Run with Docker - see our [Docker documentation](docs/docker.md)
- Download pre-built binaries from the [releases page](https://github.com/ggml-org/llama.cpp/releases)
- Build from source by cloning this repository - check out [our build guide](docs/build.md)

Once installed:

```sh
# Download and run a model directly from Hugging Face
llama cli -hf ggml-org/Qwen3.5-0.8B-GGUF

# Launch OpenAI-compatible API server
llama serve -hf ggml-org/Qwen3.5-0.8B-GGUF
```

<table align="center">
    <tr>
        <td align="center" width=50%>
            <img width="1310" height="888" alt="VLM session with `llama cli`" src="https://github.com/user-attachments/assets/88726b48-1713-48aa-a525-95a02e78afc4" />
            <i>VLM session with <b>llama cli</b></i>
        </td>
        <td align="center">
            <img width="1392" height="958" alt="Llama Chat, the built-in chat app, against `llama serve` running Qwen 3.6" src="https://github.com/user-attachments/assets/b402f972-2e32-4def-8771-8d849f08cf2e" />
            <i>Llama Chat, the built-in chat app, against <b>llama serve</b></i>
        </td>
    </tr>
<table>

## Documentation

#### Tools

- [cli](tools/cli/README.md)
- [completion](tools/completion/README.md)
- [server](tools/server/README.md)
- [Text-to-speech (TTS) models](docs/multimodal/tts.md)
- [GBNF grammars](grammars/README.md)

#### Development

- [How to build](docs/build.md)
- [Running on Docker](docs/docker.md)
- [Build on Android](docs/android.md)
- [Multi-GPU usage](docs/multi-gpu.md)
- [Performance troubleshooting](docs/development/token_generation_performance_tips.md)
- [GGML tips & tricks](https://github.com/ggml-org/llama.cpp/wiki/GGML-Tips-&-Tricks)
- [XCFramework](docs/xcframework.md)
- [Completions](docs/completions.md)
- [Models](docs/models.md)
- [Release process](docs/release.md)

## Contributing

- Contributors can open PRs
- Collaborators will be invited based on contributions
- Maintainers can push to branches in the `llama.cpp` repo and merge PRs into the `master` branch
- Any help with managing issues, PRs and projects is very appreciated!
- Read the [CONTRIBUTING.md](CONTRIBUTING.md) for more information

## Acknowledgements

- [yhirose/cpp-httplib](https://github.com/yhirose/cpp-httplib) - Single-header HTTP server, used by `llama-server` - MIT license
- [nothings/stb](https://github.com/nothings/stb) - Single-header image format decoder, used by multimodal subsystem - Public domain
- [nlohmann/json](https://github.com/nlohmann/json) - Single-header JSON library, used by various tools/examples - MIT License
- [mackron/miniaudio](https://github.com/mackron/miniaudio) - Single-header audio format decoder, used by multimodal subsystem - Public domain
- [sheredom/subprocess.h](https://github.com/sheredom/subprocess.h) - Single-header process launching solution for C and C++ - Public domain
