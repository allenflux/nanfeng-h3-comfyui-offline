# Nanfeng H3 · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [NanFengH3RTXVideoSuperResolution](#node-11) | `NanFengH3RTXVideoSuperResolution` | 6 / 0 | `IMAGE` |
| [NanFengH3TimedAudioVAEDecode](#node-12) | `NanFengH3TimedAudioVAEDecode` | 2 / 0 | `AUDIO` |
| [NanFengH3TimedVideoVAEDecode](#node-13) | `NanFengH3TimedVideoVAEDecode` | 2 / 0 | `IMAGE` |
| [NanFengH3TrimSigmasAtStart](#node-14) | `NanFengH3TrimSigmasAtStart` | 2 / 0 | `SIGMAS` |
| [南风H3 FL2VA条件前释放显存](#node-15) | `NanFengH3ReleaseBeforeConditioning` | 2 / 0 | `CLIP` · `VAE` |
| [南风H3 V3条件模型加载前释放显存](#node-16) | `NanFengH3ReleaseBeforeConditionLoaders` | 3 / 0 | `STRING` |
| [南风H3 VAE前释放显存](#node-17) | `NanFengH3ReleaseBeforeDecode` | 1 / 0 | `LATENT` |
| [南风H3 分块处理（Block Offload）](#node-18) | `NanFengH3BlockOffloadPatch` | 3 / 0 | `MODEL` |
| [南风H3 原生4步LoRA加载器](#node-19) | `NanFengH3NativePrefixLoraLoader` | 3 / 0 | `MODEL` |
| [南风H3 开始前释放显存](#node-20) | `NanFengH3ReleaseAtStart` | 5 / 0 | `STRING` |

<a name="node-11"></a>

### NanFengH3RTXVideoSuperResolution

工作流标识 `NanFengH3RTXVideoSuperResolution`　·　菜单 `南风节点/内部`

![NanFengH3RTXVideoSuperResolution · 接线图](art/node-011.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `resize_mode` | `COMBO` | 下拉选项 |
| 必填 | `scale` | `FLOAT` | 1.0 ～ 4.0 |
| 必填 | `width` | `INT` | 64 ～ 8192 |
| 必填 | `height` | `INT` | 64 ～ 8192 |
| 必填 | `quality` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-12"></a>

### NanFengH3TimedAudioVAEDecode

工作流标识 `NanFengH3TimedAudioVAEDecode`　·　菜单 `南风节点/内部`

![NanFengH3TimedAudioVAEDecode · 接线图](art/node-012.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `samples` | `LATENT` | 潜空间样本 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 输出 1 | `AUDIO` | `AUDIO` | 音频 |

<a name="node-13"></a>

### NanFengH3TimedVideoVAEDecode

工作流标识 `NanFengH3TimedVideoVAEDecode`　·　菜单 `南风节点/内部`

![NanFengH3TimedVideoVAEDecode · 接线图](art/node-013.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `samples` | `LATENT` | 潜空间样本 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-14"></a>

### NanFengH3TrimSigmasAtStart

工作流标识 `NanFengH3TrimSigmasAtStart`　·　菜单 `南风节点/内部`

![NanFengH3TrimSigmasAtStart · 接线图](art/node-014.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `start_sigma` | `FLOAT` | 0.01 ～ 1.0 |
| 输出 1 | `SIGMAS` | `SIGMAS` | 噪声强度序列 |

<a name="node-15"></a>

### 南风H3 FL2VA条件前释放显存

工作流标识 `NanFengH3ReleaseBeforeConditioning`　·　菜单 `南风节点/内部`

![南风H3 FL2VA条件前释放显存 · 接线图](art/node-015.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 输出 1 | `clip` | `CLIP` | 文本编码器 |
| 输出 2 | `vae` | `VAE` | 图像编解码器 |

<a name="node-16"></a>

### 南风H3 V3条件模型加载前释放显存

工作流标识 `NanFengH3ReleaseBeforeConditionLoaders`　·　菜单 `南风节点/内部`

![南风H3 V3条件模型加载前释放显存 · 接线图](art/node-016.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip_name` | `STRING` | 文本 |
| 必填 | `video_vae_name` | `STRING` | 文本 |
| 必填 | `audio_vae_name` | `STRING` | 文本 |
| 输出 1 | `clip_name` | `STRING` | 文本 |
| 输出 2 | `video_vae_name` | `STRING` | 文本 |
| 输出 3 | `audio_vae_name` | `STRING` | 文本 |

<a name="node-17"></a>

### 南风H3 VAE前释放显存

工作流标识 `NanFengH3ReleaseBeforeDecode`　·　菜单 `南风节点/内部`

![南风H3 VAE前释放显存 · 接线图](art/node-017.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `samples` | `LATENT` | 潜空间样本 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-18"></a>

### 南风H3 分块处理（Block Offload）

工作流标识 `NanFengH3BlockOffloadPatch`　·　菜单 `南风节点/内部`

![南风H3 分块处理（Block Offload） · 接线图](art/node-018.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `enabled` | `BOOLEAN` | 布尔值 |
| 必填 | `blocks_to_offload` | `INT` | 50 ～ 50 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-19"></a>

### 南风H3 原生4步LoRA加载器

工作流标识 `NanFengH3NativePrefixLoraLoader`　·　菜单 `南风节点/内部`

![南风H3 原生4步LoRA加载器 · 接线图](art/node-019.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `strength_model` | `FLOAT` | -2.0 ～ 2.0 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-20"></a>

### 南风H3 开始前释放显存

工作流标识 `NanFengH3ReleaseAtStart`　·　菜单 `南风节点/内部`

![南风H3 开始前释放显存 · 接线图](art/node-020.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `unet_name` | `STRING` | 文本 |
| 必填 | `clip_name` | `STRING` | 文本 |
| 必填 | `video_vae_name` | `STRING` | 文本 |
| 必填 | `audio_vae_name` | `STRING` | 文本 |
| 必填 | `reserved_vram_gb` | `FLOAT` | 0.0 ～ 24.0 |
| 输出 1 | `unet_name` | `STRING` | 文本 |
| 输出 2 | `clip_name` | `STRING` | 文本 |
| 输出 3 | `video_vae_name` | `STRING` | 文本 |
| 输出 4 | `audio_vae_name` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
