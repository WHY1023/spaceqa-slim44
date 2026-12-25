# SpaceQA Slim 44

空间科学数据集质量评价智能体，提供海光 DCU 和 NVIDIA GPU 两种启动入口。包含六类数据的评价逻辑、缺陷定位、分组评分和可选内部代理评分程序。

**[下载公开代码包](https://github.com/WHY1023/spaceqa-slim44/releases/download/slim44-v1/SpaceQA_Slim44_Public.zip)** · [校验文件](https://github.com/WHY1023/spaceqa-slim44/releases/download/slim44-v1/SpaceQA_Slim44_Public.zip.sha256) · [版本页](https://github.com/WHY1023/spaceqa-slim44/releases/tag/slim44-v1)

### 下载范围

| 访问方式 | 内容 |
| --- | --- |
| 无需登录 | 公开 ZIP，含 Python 源码、设备适配、构建与启动脚本、模型下载工具、复算代码 |
| 仅限邀请 | 可运行交付包，含依赖镜像、专家模型权重、模型参数和内部评估证据 |
| 测试方自行准备 | Qwen3-8B 原始权重和有权使用的输入数据 |

公开 ZIP 供代码审阅和接口准备。单独运行完整推理需要授权包。仓库自动生成的 Source code 压缩包只含仓库说明，请选择上方 **SpaceQA_Slim44_Public.zip**。

### 获取完整包

请通过项目组已有联系渠道向仓库所有者提供 GitHub 用户名。接受邀请后使用该账号登录 [授权下载区](https://github.com/WHY1023/spaceqa-slim44-access/releases/tag/slim44-v1)。未获授权时 GitHub 通常显示 404。请勿在公开 Issue 中上传数据、内部日志、密钥或访问令牌。

在 Linux 或 macOS 上解压公开 ZIP，进入 SpaceQA-Public 目录，使用已登录获邀账号的 GitHub CLI 和 Python 3。预留至少 7 GB 空间用于分片和合并，解压及推理需额外空间。

```bash
gh auth login
bash download.sh
```

脚本在当前工作目录下创建私有子目录，经 GitHub 鉴权下载，逐片核验并合并。请在新目录中解压完整 ZIP，按其顶层 README.md 使用，不要与公开源码目录混放。完整 ZIP 的 SHA-256 为 `a90ffd7b07a8a6512a5ff0817acfb92b480f407ce2e083675b0dd2192b96e873`。

### 外置 Qwen

在联网准备机安装 Hugging Face CLI 后，可以用公开代码包中的接口准备 [Qwen/Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B)。请使用交付目录及数据集外的新目录。如已有完整的五分片模型，只需执行 check。

```bash
export MODEL="$HOME/spaceqa-models/Qwen3-8B"
python3 -B model.py download "$MODEL"
python3 -B model.py check "$MODEL"
```

### 设备选择

以下命令在授权完整包中执行。CARD 为分配给测试方的物理卡号，INPUT 是可读输入包的绝对路径，OUTPUT 必须为尚不存在的独立输出目录。加载和运行使用同一个 BACKEND。海光选择 dcu，NVIDIA 选择 gpu。

```bash
export BACKEND=dcu
export CARD=0
bash load.sh "$BACKEND"
bash run.sh "$BACKEND" "$CARD" "$MODEL" "$INPUT" "$OUTPUT"
```

DCU 使用 Podman 和匹配的 DTK。NVIDIA GPU 使用 Docker、NVIDIA Container Toolkit 和支持 BF16 的 CUDA 设备，首次构建需获取 CUDA PyTorch 依赖。DCU 已完成单包实机复测，NVIDIA 路径尚未完成实机验证。模型确认是可选代理评分，不能用作官方检出指标。

### 权利说明

项目自有代码保留所有权利，公开下载不附带开源许可。第三方组件与模型遵循各自许可。授权材料仅供获邀人员使用，请勿转发。

