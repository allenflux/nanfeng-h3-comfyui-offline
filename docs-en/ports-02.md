# Nanfeng H3 · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `NanFengH3RTXVideoSuperResolution` · Menu `南风节点/内部`

![NanFengH3RTXVideoSuperResolution · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `resize_mode` | `COMBO` | Dropdown |
| Required | `scale` | `FLOAT` | 1.0 to 4.0 |
| Required | `width` | `INT` | 64 to 8192 |
| Required | `height` | `INT` | 64 to 8192 |
| Required | `quality` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-12"></a>

### NanFengH3TimedAudioVAEDecode

Workflow ID `NanFengH3TimedAudioVAEDecode` · Menu `南风节点/内部`

![NanFengH3TimedAudioVAEDecode · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `samples` | `LATENT` | Latent samples |
| Required | `vae` | `VAE` | VAE |
| Output 1 | `AUDIO` | `AUDIO` | Audio |

<a name="node-13"></a>

### NanFengH3TimedVideoVAEDecode

Workflow ID `NanFengH3TimedVideoVAEDecode` · Menu `南风节点/内部`

![NanFengH3TimedVideoVAEDecode · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `samples` | `LATENT` | Latent samples |
| Required | `vae` | `VAE` | VAE |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-14"></a>

### NanFengH3TrimSigmasAtStart

Workflow ID `NanFengH3TrimSigmasAtStart` · Menu `南风节点/内部`

![NanFengH3TrimSigmasAtStart · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `start_sigma` | `FLOAT` | 0.01 to 1.0 |
| Output 1 | `SIGMAS` | `SIGMAS` | Sigma schedule |

<a name="node-15"></a>

### 南风H3 FL2VA条件前释放显存

Workflow ID `NanFengH3ReleaseBeforeConditioning` · Menu `南风节点/内部`

![南风H3 FL2VA条件前释放显存 · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip` | `CLIP` | Text encoder |
| Required | `vae` | `VAE` | VAE |
| Output 1 | `clip` | `CLIP` | Text encoder |
| Output 2 | `vae` | `VAE` | VAE |

<a name="node-16"></a>

### 南风H3 V3条件模型加载前释放显存

Workflow ID `NanFengH3ReleaseBeforeConditionLoaders` · Menu `南风节点/内部`

![南风H3 V3条件模型加载前释放显存 · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip_name` | `STRING` | Text |
| Required | `video_vae_name` | `STRING` | Text |
| Required | `audio_vae_name` | `STRING` | Text |
| Output 1 | `clip_name` | `STRING` | Text |
| Output 2 | `video_vae_name` | `STRING` | Text |
| Output 3 | `audio_vae_name` | `STRING` | Text |

<a name="node-17"></a>

### 南风H3 VAE前释放显存

Workflow ID `NanFengH3ReleaseBeforeDecode` · Menu `南风节点/内部`

![南风H3 VAE前释放显存 · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `samples` | `LATENT` | Latent samples |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-18"></a>

### 南风H3 分块处理（Block Offload）

Workflow ID `NanFengH3BlockOffloadPatch` · Menu `南风节点/内部`

![南风H3 分块处理（Block Offload） · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `enabled` | `BOOLEAN` | Boolean |
| Required | `blocks_to_offload` | `INT` | 50 to 50 |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-19"></a>

### 南风H3 原生4步LoRA加载器

Workflow ID `NanFengH3NativePrefixLoraLoader` · Menu `南风节点/内部`

![南风H3 原生4步LoRA加载器 · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `lora_name` | `COMBO` | Dropdown |
| Required | `strength_model` | `FLOAT` | -2.0 to 2.0 |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-20"></a>

### 南风H3 开始前释放显存

Workflow ID `NanFengH3ReleaseAtStart` · Menu `南风节点/内部`

![南风H3 开始前释放显存 · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `unet_name` | `STRING` | Text |
| Required | `clip_name` | `STRING` | Text |
| Required | `video_vae_name` | `STRING` | Text |
| Required | `audio_vae_name` | `STRING` | Text |
| Required | `reserved_vram_gb` | `FLOAT` | 0.0 to 24.0 |
| Output 1 | `unet_name` | `STRING` | Text |
| Output 2 | `clip_name` | `STRING` | Text |
| Output 3 | `video_vae_name` | `STRING` | Text |
| Output 4 | `audio_vae_name` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
