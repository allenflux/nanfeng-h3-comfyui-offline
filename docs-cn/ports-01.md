# nanfeng-h3-comfyui · 接线图册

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

```mermaid
flowchart LR
    N["MiniMaxH3NativeAudioLock"]
    A["model · MODEL<br/>av_latent · LATENT<br/>audio_vae · VAE<br/>audio · AUDIO"] -->|必填| N
    N -->|输出| Z["model · MODEL<br/>av_latent · LATENT<br/>exact_audio · AUDIO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["NanFengH3ClearUpscalerCacheResident"]
    A["latent · LATENT<br/>conditioning · CONDITIONING"] -->|必填| N
    N -->|输出| Z["latent · LATENT<br/>conditioning · CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |
| 输出 2 | `conditioning` | `CONDITIONING` | 条件数据 |

<a name="node-3"></a>

### NanFengH3KJPreviewBridge

工作流标识 `NanFengH3KJPreviewBridge`　·　菜单 `南风节点/内部`

```mermaid
flowchart LR
    N["NanFengH3KJPreviewBridge"]
    A["model · MODEL<br/>target_node_id · STRING<br/>max_resolution · INT<br/>jpeg_quality · INT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["NanFengH3LimitImageLongEdge"]
    A["image · IMAGE<br/>max_long_edge · INT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `max_long_edge` | `INT` | 32 ～ 8192 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-5"></a>

### NanFengH3LoadSecondModelAfterCleanup

工作流标识 `NanFengH3LoadSecondModelAfterCleanup`　·　菜单 `南风节点/内部`

```mermaid
flowchart LR
    N["NanFengH3LoadSecondModelAfterCleanup"]
    A["unet_name · STRING<br/>weight_dtype · COMBO<br/>dependency · LATENT"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `unet_name` | `STRING` | 文本 |
| 必填 | `weight_dtype` | `COMBO` | 下拉选项 |
| 必填 | `dependency` | `LATENT` | 潜空间样本 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-6"></a>

### NanFengH3LowPeakLatentUpscaler

工作流标识 `NanFengH3LowPeakLatentUpscaler`　·　菜单 `南风节点/内部`

```mermaid
flowchart LR
    N["NanFengH3LowPeakLatentUpscaler"]
    A["latent · LATENT<br/>model_name · COMBO<br/>target_megapixels · FLOAT<br/>align · INT<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["NanFengH3RebuildRefConditioningForUpscaledLatent"]
    A["clip_name · STRING<br/>video_vae_name · STRING<br/>audio_vae_name · STRING<br/>latent · LATENT<br/>另有 18 项"] -->|必填| N
    N -->|输出| Z["latent · LATENT<br/>conditioning · CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["NanFengH3ReleaseBeforeLatentUpscale"]
    A["latent · LATENT"] -->|必填| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-9"></a>

### NanFengH3ReleaseBeforeSecondModel

工作流标识 `NanFengH3ReleaseBeforeSecondModel`　·　菜单 `南风节点/内部`

```mermaid
flowchart LR
    N["NanFengH3ReleaseBeforeSecondModel"]
    A["unet_name · STRING<br/>conditioning · CONDITIONING<br/>latent · LATENT"] -->|必填| N
    N -->|输出| Z["unet_name · STRING<br/>conditioning · CONDITIONING<br/>latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["NanFengH3ReleaseLatentUpscalerBeforeSecondPass"]
    A["latent · LATENT<br/>conditioning · CONDITIONING"] -->|必填| N
    N -->|输出| Z["latent · LATENT<br/>conditioning · CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |
| 输出 2 | `conditioning` | `CONDITIONING` | 条件数据 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
