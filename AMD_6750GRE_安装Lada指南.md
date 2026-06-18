# AMD 6750 GRE 安装 Lada 完整指南

> 本文档记录在 Ubuntu 22.04 + AMD Radeon RX 6750 GRE 10GB 上成功安装 Lada 视频修复工具的完整步骤。

## 系统环境

| 项目 | 配置 |
|------|------|
| 操作系统 | Ubuntu 22.04.5 LTS (Jammy Jellyfish) |
| 显卡 | AMD Radeon RX 6750 GRE 10GB |
| GPU 架构 | RDNA2 (gfx1031) |
| Python | 3.12.13 |
| ROCm | 7.14.0 (TheRock 社区版) |
| PyTorch | 2.12.0+rocm7.14.0 |

---

## 一、安装系统依赖

### 1.1 添加 Python 3.12 PPA

Ubuntu 22.04 默认仓库没有 Python 3.12，需要添加 deadsnakes PPA：

```bash
sudo add-apt-repository -y ppa:deadsnakes/ppa
sudo apt update
```

### 1.2 安装所有依赖

```bash
sudo apt install -y python3.12 python3.12-venv python3.12-dev \
    git ffmpeg patch gcc pkg-config libgirepository1.0-dev \
    libcairo2-dev gir1.2-gstreamer-1.0 \
    gstreamer1.0-plugins-good gstreamer1.0-plugins-bad \
    gstreamer1.0-plugins-ugly gstreamer1.0-pulseaudio \
    gstreamer1.0-alsa gstreamer1.0-tools gstreamer1.0-libav \
    curl
```

**注意：**
- `libgirepository1.0-dev` 是 Ubuntu 22.04 的包名，24.04 改为 `libgirepository-2.0-dev`
- 如果 `gstreamer1.0-plugins-bad` 报 libdrm 依赖冲突，先去掉它安装其余包

---

## 二、安装 uv 包管理器

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source $HOME/.local/bin/env
```

---

## 三、克隆 Lada 仓库并创建虚拟环境

```bash
mkdir -p ~/project && cd ~/project
git clone https://codeberg.org/ladaapp/lada.git
cd lada

# 使用 uv 创建 Python 3.12 虚拟环境
uv venv --python 3.12
source .venv/bin/activate

# 安装 pip（uv 创建的 venv 默认没有 pip）
python -m ensurepip --upgrade
python -m pip install --upgrade pip
```

---

## 四、安装 ROCm PyTorch（关键步骤）

### 4.1 问题说明

AMD 6750 GRE 的 GPU 代号是 **gfx1031**，但 ROCm 官方**不支持 gfx1031**（仅支持 gfx1030 的 W6800/V620）。TheRock 社区版虽然能编译 gfx1031 的包，但**运行时内核验证未通过**，会导致 `device kernel image is invalid` 错误。

### 4.2 解决方案

**安装 gfx1030 的设备包 + 设置环境变量伪装 GPU**

```bash
# 安装 gfx1030 的 PyTorch 设备包（官方支持，内核已验证）
pip install --index-url https://rocm.nightlies.amd.com/whl-multi-arch/ \
    "torch[device-gfx1030]" "torchvision[device-gfx1030]" torchaudio

# 设置环境变量，将 gfx1031 伪装成 gfx1030
export HSA_OVERRIDE_GFX_VERSION=10.3.0
```

### 4.3 持久化环境变量

将以下内容添加到 `~/.bashrc` 和虚拟环境的 activate 脚本：

```bash
# 添加到 ~/.bashrc
echo 'export HSA_OVERRIDE_GFX_VERSION=10.3.0' >> ~/.bashrc

# 添加到虚拟环境 activate 脚本
echo 'export HSA_OVERRIDE_GFX_VERSION=10.3.0' >> ~/project/lada/.venv/bin/activate
```

### 4.4 验证 GPU 识别

```bash
python -c "import torch; print('CUDA available:', torch.cuda.is_available()); print('Device:', torch.cuda.get_device_name(0))"
```

应输出：
```
CUDA available: True
Device: AMD Radeon RX 6750 GRE 10GB
```

---

## 五、用户权限配置

ROCm 需要用户属于 `render` 组才能访问 GPU：

```bash
sudo usermod -a -G render,video $USER
```

**重要：** 执行后需要**重新登录**才能生效。可以用 `groups` 命令检查是否包含 `render`。

---

## 六、安装 Lada 依赖

```bash
cd ~/project/lada
source .venv/bin/activate

pip install ultralytics==8.4.4 mmengine==0.10.7 \
    opencv-python==4.12.0.88 "av>=16.1.0" tqdm wcwidth
```

---

## 七、应用 Lada 补丁

```bash
cd ~/project/lada

patch -u -p1 -d .venv/lib/python3.12/site-packages < patches/increase_mms_time_limit.patch
patch -u -p1 -d .venv/lib/python3.12/site-packages < patches/remove_ultralytics_telemetry.patch
patch -u -p1 -d .venv/lib/python3.12/site-packages < patches/fix_loading_mmengine_weights_on_torch26_and_higher.diff
```

---

## 八、安装 Lada

```bash
cd ~/project/lada
source .venv/bin/activate
pip install -e .
```

---

## 九、下载模型权重

```bash
cd ~/project/lada
mkdir -p model_weights/3rd_party

wget 'https://huggingface.co/ladaapp/lada/resolve/main/lada_mosaic_detection_model_v2.pt?download=true' \
    -O model_weights/lada_mosaic_detection_model_v2.pt

wget 'https://huggingface.co/ladaapp/lada/resolve/main/lada_mosaic_detection_model_v4_accurate.pt?download=true' \
    -O model_weights/lada_mosaic_detection_model_v4_accurate.pt

wget 'https://huggingface.co/ladaapp/lada/resolve/main/lada_mosaic_detection_model_v4_fast.pt?download=true' \
    -O model_weights/lada_mosaic_detection_model_v4_fast.pt

wget 'https://huggingface.co/ladaapp/lada/resolve/main/lada_mosaic_restoration_model_generic_v1.2.pth?download=true' \
    -O model_weights/lada_mosaic_restoration_model_generic_v1.2.pth
```

---

## 十、验证安装

```bash
cd ~/project/lada
source .venv/bin/activate

# 检查可用设备
lada-cli --list-devices

# 检查可用编码器
lada-cli --list-encoders

# 检查可用检测模型
lada-cli --list-mosaic-detection-models

# 检查可用修复模型
lada-cli --list-mosaic-restoration-models
```

---

## 十一、使用 Lada

### 11.1 基本用法

```bash
cd ~/project/lada
source .venv/bin/activate

# 默认处理
lada-cli --input ~/视频/input.mp4

# 指定输出目录
lada-cli --input ~/视频/input.mp4 --output ~/视频/output/

# 批量处理文件夹
lada-cli --input ~/视频/ --output ~/视频/output/
```

### 11.2 高质量模式

```bash
lada-cli --input ~/视频/input.mp4 \
    --mosaic-detection-model v2 \
    --max-clip-length 300 \
    --encoder libx265 \
    --encoder-options "-crf 20 -preset slow" \
    --no-fp16
```

### 11.3 可用参数

| 参数 | 说明 | 推荐值 |
|------|------|--------|
| `--mosaic-detection-model` | 检测模型 | `v2`（最准）、`v4-fast`（默认，快）、`v4-accurate`（平衡） |
| `--mosaic-restoration-model` | 修复模型 | `basicvsrpp-v1.2`（默认，目前唯一） |
| `--max-clip-length` | 帧缓冲长度 | `300`（默认 180，越大时间稳定性越好） |
| `--encoder` | 编码器 | `libx265`（推荐）、`libx264` |
| `--encoder-options` | 编码参数 | `-crf 20 -preset slow`（高质量） |
| `--no-fp16` | 关闭半精度 | 可能提升质量但更慢 |
| `--device` | 计算设备 | `cuda:0`（默认，即 6750 GRE） |

---

## 十二、注意事项

### 12.1 必须从项目目录运行

Lada 默认从当前目录的 `./model_weights` 查找模型，所以必须 `cd ~/project/lada` 后运行，或设置环境变量：

```bash
export LADA_MODEL_WEIGHTS_DIR=~/project/lada/model_weights
```

### 12.2 AMF 硬件编码不可用

AMD AMF 硬件编码（`hevc_amf`、`h264_amf`、`av1_amf`）需要 `libamfrt64.so.1` 库，该库不在 Ubuntu 开源驱动中，需要安装 AMDGPU-PRO 专有驱动。

**当前方案：** 使用 CPU 编码（`libx265`），AI 处理已在 GPU 上完成，编码速度可接受。

如需 AMF 加速，需从 AMD 官网下载 AMDGPU-PRO 驱动（可能影响系统稳定性）。

### 12.3 环境变量必须设置

每次使用 Lada 前必须确保：
1. `HSA_OVERRIDE_GFX_VERSION=10.3.0` 已设置
2. 用户属于 `render` 组

已写入 `~/.bashrc` 和 venv activate 脚本，新终端自动生效。

### 12.4 系统备份建议

安装完成后建议创建 Timeshift 快照：

```bash
sudo apt install -y timeshift
sudo timeshift --create --comments "lada安装完成"
```

恢复方法：
```bash
sudo timeshift --restore
```

---

## 十三、故障排查

### 问题 1：`device kernel image is invalid`

**原因：** 使用了 gfx1031 设备包，内核未验证。

**解决：** 卸载 gfx1031 包，安装 gfx1030 包 + 设置 `HSA_OVERRIDE_GFX_VERSION=10.3.0`

```bash
pip uninstall amd-torch-device-gfx1031 amd-torchvision-device-gfx1031 rocm-sdk-device-gfx1031
pip install --index-url https://rocm.nightlies.amd.com/whl-multi-arch/ \
    "torch[device-gfx1030]" "torchvision[device-gfx1030]"
```

### 问题 2：`Permission denied` 访问 GPU

**原因：** 用户不在 `render` 组。

**解决：**
```bash
sudo usermod -a -G render,video $USER
# 重新登录
```

### 问题 3：`Invalid mosaic detection model`

**原因：** 不在项目目录运行，找不到模型。

**解决：** `cd ~/project/lada` 后再运行，或设置 `LADA_MODEL_WEIGHTS_DIR` 环境变量。

### 问题 4：`Could not open libnuma`

**原因：** 缺少 libnuma 库（警告，不影响功能）。

**解决：** 可忽略，或安装 `sudo apt install libnuma-dev`

---

## 十四、后处理建议

Lada 输出后可结合其他工具进一步提升质量：

### 14.1 FFmpeg 滤镜

```bash
# 锐化 + 去噪
ffmpeg -i input.restored.mp4 -vf "unsharp=5:5:1.0:5:5:0.0" -c:v libx265 -crf 20 output.mp4
```

### 14.2 Real-ESRGAN 超分辨率

```bash
# 安装 Real-ESRGAN
pip install realesrgan

# 对视频做超分（需要额外脚本）
```

### 14.3 Topaz Video AI（商业软件）

效果最好的超分辨率 + 去噪 + 插帧方案，但需要付费。

---

## 十五、完整命令速查

```bash
# 1. 激活环境
cd ~/project/lada
source .venv/bin/activate

# 2. 基本使用
lada-cli --input ~/视频/input.mp4

# 3. 高质量模式
lada-cli --input ~/视频/input.mp4 \
    --mosaic-detection-model v2 \
    --max-clip-length 300 \
    --encoder libx265 \
    --encoder-options "-crf 20 -preset slow" \
    --no-fp16

# 4. 批量处理
lada-cli --input ~/视频/ --output ~/视频/output/ --encoder libx265

# 5. 恢复系统（如出问题）
sudo timeshift --restore
```

---

## 参考链接

- Lada 官方仓库：https://codeberg.org/ladaapp/lada
- Lada GitHub 镜像：https://github.com/ladaapp/lada
- TheRock ROCm 社区版：https://github.com/ROCm/TheRock
- ROCm 官方文档：https://rocm.docs.amd.com/
- PyTorch ROCm 支持：https://pytorch.org/get-started/locally/

---

**文档版本：** 1.0  
**创建日期：** 2026-06-17  
**适用系统：** Ubuntu 22.04 + AMD Radeon RX 6750 GRE 10GB
