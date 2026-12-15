# Nanfeng H3 · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `MiniMaxH3NativeAudioLock` · Menu `MiniMax H3/Native Audio`

![MiniMaxH3NativeAudioLock · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `av_latent` | `LATENT` | Latent samples |
| Required | `audio_vae` | `VAE` | VAE |
| Required | `audio` | `AUDIO` | Audio |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `av_latent` | `LATENT` | Latent samples |
| Output 3 | `exact_audio` | `AUDIO` | Audio |

<a name="node-2"></a>

### NanFengH3ClearUpscalerCacheResident

Workflow ID `NanFengH3ClearUpscalerCacheResident` · Menu `南风节点/内部`

![NanFengH3ClearUpscalerCacheResident · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Required | `conditioning` | `CONDITIONING` | Conditioning |
| Output 1 | `latent` | `LATENT` | Latent samples |
| Output 2 | `conditioning` | `CONDITIONING` | Conditioning |

<a name="node-3"></a>

### NanFengH3KJPreviewBridge

Workflow ID `NanFengH3KJPreviewBridge` · Menu `南风节点/内部`

![NanFengH3KJPreviewBridge · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `target_node_id` | `STRING` | Text |
| Required | `max_resolution` | `INT` | 128 to 2048 |
| Required | `jpeg_quality` | `INT` | 30 to 100 |
| Required | `preview_frames` | `INT` | 1 to 48 |
| Required | `preview_fps` | `INT` | 1 to 24 |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-4"></a>

### NanFengH3LimitImageLongEdge

Workflow ID `NanFengH3LimitImageLongEdge` · Menu `南风节点/内部`

![NanFengH3LimitImageLongEdge · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `max_long_edge` | `INT` | 32 to 8192 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-5"></a>

### NanFengH3LoadSecondModelAfterCleanup

Workflow ID `NanFengH3LoadSecondModelAfterCleanup` · Menu `南风节点/内部`

![NanFengH3LoadSecondModelAfterCleanup · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `unet_name` | `STRING` | Text |
| Required | `weight_dtype` | `COMBO` | Dropdown |
| Required | `dependency` | `LATENT` | Latent samples |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-6"></a>

### NanFengH3LowPeakLatentUpscaler

Workflow ID `NanFengH3LowPeakLatentUpscaler` · Menu `南风节点/内部`

![NanFengH3LowPeakLatentUpscaler · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Required | `model_name` | `COMBO` | Dropdown |
| Required | `target_megapixels` | `FLOAT` | 0.1 to 8.0 |
| Required | `align` | `INT` | Integer |
| Required | `device` | `COMBO` | Dropdown |
| Required | `precision` | `COMBO` | `fp16` / `bf16` |
| Required | `aspect_ratio` | `COMBO` | Dropdown |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-7"></a>

### NanFengH3RebuildRefConditioningForUpscaledLatent

Workflow ID `NanFengH3RebuildRefConditioningForUpscaledLatent` · Menu `南风节点/内部`

![NanFengH3RebuildRefConditioningForUpscaledLatent · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip_name` | `STRING` | Text |
| Required | `video_vae_name` | `STRING` | Text |
| Required | `audio_vae_name` | `STRING` | Text |
| Required | `latent` | `LATENT` | Latent samples |
| Required | `prompt` | `STRING` | Text |
| Required | `length` | `INT` | 5 to 3600 |
| Required | `reference_size` | `COMBO` | Dropdown |
| Required | `image_1` | `STRING` | Text |
| Required | `image_2` | `STRING` | Text |
| Required | `image_3` | `STRING` | Text |
| Required | `image_4` | `STRING` | Text |
| Required | `image_5` | `STRING` | Text |
| Required | `image_6` | `STRING` | Text |
| Required | `image_7` | `STRING` | Text |
| Required | `image_8` | `STRING` | Text |
| Required | `image_9` | `STRING` | Text |
| Required | `video_1` | `STRING` | Text |
| Required | `video_2` | `STRING` | Text |
| Required | `video_3` | `STRING` | Text |
| Required | `audio_1` | `STRING` | Text |
| Required | `audio_2` | `STRING` | Text |
| Required | `audio_3` | `STRING` | Text |
| Output 1 | `latent` | `LATENT` | Latent samples |
| Output 2 | `conditioning` | `CONDITIONING` | Conditioning |

<a name="node-8"></a>

### NanFengH3ReleaseBeforeLatentUpscale

Workflow ID `NanFengH3ReleaseBeforeLatentUpscale` · Menu `南风节点/内部`

![NanFengH3ReleaseBeforeLatentUpscale · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-9"></a>

### NanFengH3ReleaseBeforeSecondModel

Workflow ID `NanFengH3ReleaseBeforeSecondModel` · Menu `南风节点/内部`

![NanFengH3ReleaseBeforeSecondModel · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `unet_name` | `STRING` | Text |
| Required | `conditioning` | `CONDITIONING` | Conditioning |
| Required | `latent` | `LATENT` | Latent samples |
| Output 1 | `unet_name` | `STRING` | Text |
| Output 2 | `conditioning` | `CONDITIONING` | Conditioning |
| Output 3 | `latent` | `LATENT` | Latent samples |

<a name="node-10"></a>

### NanFengH3ReleaseLatentUpscalerBeforeSecondPass

Workflow ID `NanFengH3ReleaseLatentUpscalerBeforeSecondPass` · Menu `南风节点/内部`

![NanFengH3ReleaseLatentUpscalerBeforeSecondPass · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Required | `conditioning` | `CONDITIONING` | Conditioning |
| Output 1 | `latent` | `LATENT` | Latent samples |
| Output 2 | `conditioning` | `CONDITIONING` | Conditioning |

[Node index](nodes.md) · [Next](ports-02.md)
