# FastLLM Hub

在自己的电脑或 GPU 服务器上运行大模型。用桌面和网页管理模型、对话、Agent 与媒体工作台，也可以只用命令行完成部署、调参和测速。

[下载与版本记录](https://github.com/ztxz16/fastllm-hub/releases) · [官网](https://fastllm.com.cn) · [反馈问题](https://github.com/ztxz16/fastllm-hub/issues)

可以先在[社区配置库](https://fastllm.com.cn/bench/configs/)搜索显卡和模型，查看参数和实测速率。安装后打开「模型库 → 查找配置」或粘贴配置码，核对所需资源再启动。

## 选择安装包

| 环境 | 选择方法 |
|---|---|
| Linux x86_64 + NVIDIA | 下载一个 `fastllm-hub-linux-x86_64.tar.xz`，Hub 自动匹配 SM70、75、80、86、89、120 |
| Windows x64 | 解压客户端包后运行 `FastLLM Hub.exe`，需要 WebView2。本机推理还需要对应的 Windows 引擎 |
| 本机没有合适的 GPU | 在有 GPU 的 Linux 服务器部署，通过 SSH 使用命令行，或用浏览器打开服务器上的 Hub |

以所选版本实际提供的附件和架构为准。FastDSV41 目前需要 SM120。FastMAGI2 需要 SM80 或更新架构，生成视频需要另行安装支持 libx264 和 AAC 的 FFmpeg。按发布页的 `SHA256SUMS` 核对文件。保留完整目录结构。Linux 绿色包内含对应架构的引擎、共享运行库和 Agent，模型权重另行下载或导入。

### 解压 Ubuntu 绿色包

从 GitHub Releases 下载同一版本的压缩包和 `SHA256SUMS`，核对整包后解压。请在空目录操作，升级前保留旧目录中的 Agent 数据。

```sh
grep '  fastllm-hub-linux-x86_64\.tar\.xz$' SHA256SUMS | sha256sum -c - &&
tar -xJf fastllm-hub-linux-x86_64.tar.xz &&
cd fastllm-hub-linux-x86_64
```

## 运行第一个模型

### 桌面或网页

1. 打开「模型库 → 模型管理」，在「模型库」页按模型和精度下载权重。「已下载」列出已有权重，「下载任务」显示进度。自己下载的模型可在「新增启动项」中导入文件夹或 GGUF 首个分片。
2. 回到「模型库」，点「新增启动项」。选择模型与高速、长上下文或多并发场景，需要时限制使用的显卡和显存。
3. 点击「启动」，就绪后进入「对话」或「Agent」。在「仪表盘」查看首字时间、预填充和解码速度以及前缀缓存命中。

Linux 无桌面服务器在解压目录执行 `./fastllm-hub serve 17861`。要使用网页，在自己的电脑上执行下面的命令并保持连接，用实际 SSH 账号和地址替换 `user@server`。

```sh
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:17861:127.0.0.1:17861 user@server
```

打开 [http://127.0.0.1:17861/](http://127.0.0.1:17861/)。显卡、权重和下载都在服务器上。管理端口只适合可信的单用户本机环境，请勿直接对外开放。

### 纯命令行

在 Linux 解压目录运行。已有 Qwen4 NVFP4 时，可用 `./fastllm-hub storage import /data/models/Qwen4-35B-A3B-NVFP4` 代替下载。若只想临时运行，也可以把 `serve` 后的名称换成完整权重目录。

```sh
./fastllm-hub list
./fastllm-hub doctor --model qwen4
./fastllm-hub pull qwen4
./fastllm-hub run qwen4 --profile speed --dry-run
./fastllm-hub serve qwen4 --profile speed --port 8000
```

出现 `ready` 后在同机另一终端执行以下命令。

```sh
./fastllm-hub ps --connect 8000
./fastllm-hub run qwen4 --connect 8000 --prompt "用一句话介绍自己"
./fastllm-hub bench --connect 8000
```

推理 API 地址为 `http://127.0.0.1:8000/v1`。在可信终端用 `./fastllm-hub api-key --connect 8000` 查看密钥，`/v1/models` 返回当前模型 ID。用 `./fastllm-hub stop --connect 8000` 卸载模型，前台服务按 Ctrl+C 退出。

### 常用调参

| 需求 | 加到 `run MODEL` 或 `serve MODEL` 后的参数 |
|---|---|
| 高速对话，优先动态推测 | `--profile speed` |
| 尽量用满模型支持的上下文 | `--profile long` |
| 多个请求同时推理 | `--profile api --concurrency 4` |
| 固定 GPU 和内存预算 | `--devices 0 --gpu-memory 24G --host-memory 64G` |
| 调整上下文与预填充分块 | `--context 64K --chunk 2048` |
| 保留 128K 上下文，显存只常驻 16K KV | `--context 128K --kvmem 16K` |
| 比较关闭推测后的速度 | `--speculative off` |

### 长文档如何节省显存

「启动配置」中的上下文可选自动、64K、128K、256K、1M，也可手动填写 token 数。模型上限和可用资源决定哪些长度可以启动。想自动选择尽可能长的上下文，选择「长上下文」并把长度留在自动。

显存紧张且系统内存充足时，在「高级参数 → KVMem（GPU 常驻 KV）」选择 4K、8K、16K、32K 或 64K。其余 KV 由主存承载，长对话生成可能变慢。先查看启动预览中的每卡显存峰值和整机主存用量。选择「自动」可取消手动限制。

例如，在支持分层 KV 的单卡 Qwen4 上，先检查 128K 上下文和 16K 常驻量能否满足预算。

```sh
./fastllm-hub run qwen4 --context 128K --kvmem 16K --dry-run
```

Qwen4 启用分层 KV 时使用内存池，请将内存管理保留为自动。双卡、严格模式和堆叠 BF16 不支持这一组合。具体选项以安装版本为准。若旧版无法识别 `--kvmem`，可改用 `--resident`，两者只填一个。

### 离线帮助

用 `./fastllm-hub --help` 查看本包命令。支持 `help cli` 的版本内置完整中文手册，离线可查参数范围、预设、媒体部署、API 和故障排查。

```sh
./fastllm-hub help --chunk
./fastllm-hub help --kvmem
./fastllm-hub help --gpu-memory
./fastllm-hub help media
./fastllm-hub help cli > FastLLM-Hub-CLI.md
```

## 支持范围与更新

- 文本模型包括 Qwen4、Muse Glimmer 1.5、NemoChonk Nano、DeepSeek V4.1 Flash 和腾讯混元 Hy4.1 Flash。媒体工作台覆盖图片、视频和世界模型。引擎、硬件与权重版本共同决定可用功能。
- Agent 包括 FastAgent、DeepSeek Harness、Codex 和 OpenCode。启用相应的文本和媒体模型后，FastAgent 可使用媒体工具。
- Ubuntu 正式包可在「运行管理 → 更新中心」单独更新引擎、Hub、模型目录和 FastAgent。无桌面环境可运行 `./fastllm-hub update check --json` 查看可用版本，再运行 `./fastllm-hub update install <id>` 更新指定组件。更新 Hub 后请从原入口重新启动。
- 替换整包前先退出运行中的服务，保留原数据目录和 `agents/` 中的用户数据，在新目录解压并验证后再清理旧版。
- 此仓库用于分发。请从 Releases 查看已有版本和支持的平台。反馈时请附 Hub 版本、操作系统、显卡、引擎版本和复现命令，请移除密钥、对话和私人路径。
