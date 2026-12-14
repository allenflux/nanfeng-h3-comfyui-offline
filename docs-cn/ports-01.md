# Nanfeng H3 · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [MiniMaxH3NativeAudioLock](#node-1) | `MiniMaxH3NativeAudioLock` | 4 / 0 | `MODEL` · `LATENT` · `AUDIO` |
| [NanFengH3ClearUpscalerCacheResident](#node-2) | `NanFengH3ClearUpscalerCacheResident` | 2 / 0 | `LATENT` · `CONDITIONING` |
| [NanFengH3KJPreviewBridge](#node-3) | `NanFengH3KJPreviewBridge` | 6 / 0 | `MODEL` |
| [NanFengH3LimitImageLongEdge](#node-4) | `NanFengH3LimitImageLongEdge` | 2 / 0 | `IMAGE` |
| [NanFengH3LoadSecondModelAfterCleanup](#node-5) | `NanFengH3LoadSecondModelAfterCleanup` | 3 / 0 | `MODEL` |
| [NanFengH3LowPeakLatentUpscaler](#node-6) | `NanFengH3LowPeakLatentUpscaler` | 7 / 0 | `LATENT` |
| [NanFengH3RebuildRefConditioningForUpscaledLatent](#node-7) | `NanFengH3RebuildRefConditioningForUpscaledLatent` | 22 / 0 | `LATENT` · `CONDITIONING` |
| [NanFengH3ReleaseBeforeLatentUpscale](#node-8) | `NanFengH3ReleaseBeforeLatentUpscale` | 1 / 0 | `LATENT` |
| [NanFengH3ReleaseBeforeSecondModel](#node-9) | `NanFengH3ReleaseBeforeSecondModel` | 3 / 0 | `STRING` · `CONDITIONING` · `LATENT` |
| [NanFengH3ReleaseLatentUpscalerBeforeSecondPass](#node-10) | `NanFengH3ReleaseLatentUpscalerBeforeSecondPass` | 2 / 0 | `LATENT` · `CONDITIONING` |

<a name="node-1"></a>

### MiniMaxH3NativeAudioLock

工作流标识 `MiniMaxH3NativeAudioLock`　·　菜单 `MiniMax H3/Native Audio`

![MiniMaxH3NativeAudioLock · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `av_latent` | `LATENT` | 潜空间样本 |
| 必填 | `audio_vae` | `VAE` | 图像编解码器 |
| 必填 | `audio` | `AUDIO` | 音频 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `av_latent` | `LATENT` | 潜空间样本 |
| 输出 3 | `exact_audio` | `AUDIO` | 音频 |

<a name="node-2"></a>

### NanFengH3ClearUpscalerCacheResident

工作流标识 `NanFengH3ClearUpscalerCacheResident`　·　菜单 `南风节点/内部`

![NanFengH3ClearUpscalerCacheResident · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |
| 输出 2 | `conditioning` | `CONDITIONING` | 条件数据 |

<a name="node-3"></a>

### NanFengH3KJPreviewBridge

工作流标识 `NanFengH3KJPreviewBridge`　·　菜单 `南风节点/内部`

![NanFengH3KJPreviewBridge · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `target_node_id` | `STRING` | 文本 |
| 必填 | `max_resolution` | `INT` | 128 ～ 2048 |
| 必填 | `jpeg_quality` | `INT` | 30 ～ 100 |
| 必填 | `preview_frames` | `INT` | 1 ～ 48 |
| 必填 | `preview_fps` | `INT` | 1 ～ 24 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-4"></a>

### NanFengH3LimitImageLongEdge

工作流标识 `NanFengH3LimitImageLongEdge`　·　菜单 `南风节点/内部`

![NanFengH3LimitImageLongEdge · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `max_long_edge` | `INT` | 32 ～ 8192 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-5"></a>

### NanFengH3LoadSecondModelAfterCleanup

工作流标识 `NanFengH3LoadSecondModelAfterCleanup`　·　菜单 `南风节点/内部`

![NanFengH3LoadSecondModelAfterCleanup · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `unet_name` | `STRING` | 文本 |
| 必填 | `weight_dtype` | `COMBO` | 下拉选项 |
| 必填 | `dependency` | `LATENT` | 潜空间样本 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-6"></a>

### NanFengH3LowPeakLatentUpscaler

工作流标识 `NanFengH3LowPeakLatentUpscaler`　·　菜单 `南风节点/内部`

![NanFengH3LowPeakLatentUpscaler · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 必填 | `target_megapixels` | `FLOAT` | 0.1 ～ 8.0 |
| 必填 | `align` | `INT` | 整数 |
| 必填 | `device` | `COMBO` | 下拉选项 |
| 必填 | `precision` | `COMBO` | `fp16` / `bf16` |
| 必填 | `aspect_ratio` | `COMBO` | 下拉选项 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-7"></a>

### NanFengH3RebuildRefConditioningForUpscaledLatent

工作流标识 `NanFengH3RebuildRefConditioningForUpscaledLatent`　·　菜单 `南风节点/内部`

![NanFengH3RebuildRefConditioningForUpscaledLatent · 接线图](art/node-007.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip_name` | `STRING` | 文本 |
| 必填 | `video_vae_name` | `STRING` | 文本 |
| 必填 | `audio_vae_name` | `STRING` | 文本 |
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `length` | `INT` | 5 ～ 3600 |
| 必填 | `reference_size` | `COMBO` | 下拉选项 |
| 必填 | `image_1` | `STRING` | 文本 |
| 必填 | `image_2` | `STRING` | 文本 |
| 必填 | `image_3` | `STRING` | 文本 |
| 必填 | `image_4` | `STRING` | 文本 |
| 必填 | `image_5` | `STRING` | 文本 |
| 必填 | `image_6` | `STRING` | 文本 |
| 必填 | `image_7` | `STRING` | 文本 |
| 必填 | `image_8` | `STRING` | 文本 |
| 必填 | `image_9` | `STRING` | 文本 |
| 必填 | `video_1` | `STRING` | 文本 |
| 必填 | `video_2` | `STRING` | 文本 |
| 必填 | `video_3` | `STRING` | 文本 |
| 必填 | `audio_1` | `STRING` | 文本 |
| 必填 | `audio_2` | `STRING` | 文本 |
| 必填 | `audio_3` | `STRING` | 文本 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |
| 输出 2 | `conditioning` | `CONDITIONING` | 条件数据 |

<a name="node-8"></a>

### NanFengH3ReleaseBeforeLatentUpscale

工作流标识 `NanFengH3ReleaseBeforeLatentUpscale`　·　菜单 `南风节点/内部`

![NanFengH3ReleaseBeforeLatentUpscale · 接线图](art/node-008.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-9"></a>

### NanFengH3ReleaseBeforeSecondModel

工作流标识 `NanFengH3ReleaseBeforeSecondModel`　·　菜单 `南风节点/内部`

![NanFengH3ReleaseBeforeSecondModel · 接线图](art/node-009.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `unet_name` | `STRING` | 文本 |
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 输出 1 | `unet_name` | `STRING` | 文本 |
| 输出 2 | `conditioning` | `CONDITIONING` | 条件数据 |
| 输出 3 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-10"></a>

### NanFengH3ReleaseLatentUpscalerBeforeSecondPass

工作流标识 `NanFengH3ReleaseLatentUpscalerBeforeSecondPass`　·　菜单 `南风节点/内部`

![NanFengH3ReleaseLatentUpscalerBeforeSecondPass · 接线图](art/node-010.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |
| 输出 2 | `conditioning` | `CONDITIONING` | 条件数据 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
