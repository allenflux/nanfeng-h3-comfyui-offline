# Nanfeng H3 · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### MiniMax H3/Native Audio

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [MiniMaxH3NativeAudioLock](ports-01.md#node-1) | `MiniMaxH3NativeAudioLock` | 4 / 0 | `MODEL` · `LATENT` · `AUDIO` |

<a name="group-2"></a>

### 南风节点/内部

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [NanFengH3ClearUpscalerCacheResident](ports-01.md#node-2) | `NanFengH3ClearUpscalerCacheResident` | 2 / 0 | `LATENT` · `CONDITIONING` |
| [NanFengH3KJPreviewBridge](ports-01.md#node-3) | `NanFengH3KJPreviewBridge` | 6 / 0 | `MODEL` |
| [NanFengH3LimitImageLongEdge](ports-01.md#node-4) | `NanFengH3LimitImageLongEdge` | 2 / 0 | `IMAGE` |
| [NanFengH3LoadSecondModelAfterCleanup](ports-01.md#node-5) | `NanFengH3LoadSecondModelAfterCleanup` | 3 / 0 | `MODEL` |
| [NanFengH3LowPeakLatentUpscaler](ports-01.md#node-6) | `NanFengH3LowPeakLatentUpscaler` | 7 / 0 | `LATENT` |
| [NanFengH3RebuildRefConditioningForUpscaledLatent](ports-01.md#node-7) | `NanFengH3RebuildRefConditioningForUpscaledLatent` | 22 / 0 | `LATENT` · `CONDITIONING` |
| [NanFengH3ReleaseBeforeLatentUpscale](ports-01.md#node-8) | `NanFengH3ReleaseBeforeLatentUpscale` | 1 / 0 | `LATENT` |
| [NanFengH3ReleaseBeforeSecondModel](ports-01.md#node-9) | `NanFengH3ReleaseBeforeSecondModel` | 3 / 0 | `STRING` · `CONDITIONING` · `LATENT` |
| [NanFengH3ReleaseLatentUpscalerBeforeSecondPass](ports-01.md#node-10) | `NanFengH3ReleaseLatentUpscalerBeforeSecondPass` | 2 / 0 | `LATENT` · `CONDITIONING` |
| [NanFengH3RTXVideoSuperResolution](ports-02.md#node-11) | `NanFengH3RTXVideoSuperResolution` | 6 / 0 | `IMAGE` |
| [NanFengH3TimedAudioVAEDecode](ports-02.md#node-12) | `NanFengH3TimedAudioVAEDecode` | 2 / 0 | `AUDIO` |
| [NanFengH3TimedVideoVAEDecode](ports-02.md#node-13) | `NanFengH3TimedVideoVAEDecode` | 2 / 0 | `IMAGE` |
| [NanFengH3TrimSigmasAtStart](ports-02.md#node-14) | `NanFengH3TrimSigmasAtStart` | 2 / 0 | `SIGMAS` |
| [南风H3 FL2VA条件前释放显存](ports-02.md#node-15) | `NanFengH3ReleaseBeforeConditioning` | 2 / 0 | `CLIP` · `VAE` |
| [南风H3 V3条件模型加载前释放显存](ports-02.md#node-16) | `NanFengH3ReleaseBeforeConditionLoaders` | 3 / 0 | `STRING` |
| [南风H3 VAE前释放显存](ports-02.md#node-17) | `NanFengH3ReleaseBeforeDecode` | 1 / 0 | `LATENT` |
| [南风H3 分块处理（Block Offload）](ports-02.md#node-18) | `NanFengH3BlockOffloadPatch` | 3 / 0 | `MODEL` |
| [南风H3 原生4步LoRA加载器](ports-02.md#node-19) | `NanFengH3NativePrefixLoraLoader` | 3 / 0 | `MODEL` |
| [南风H3 开始前释放显存](ports-02.md#node-20) | `NanFengH3ReleaseAtStart` | 5 / 0 | `STRING` |
| [南风H3 条件后采样前释放显存](ports-03.md#node-21) | `NanFengH3ReleaseBeforeSampling` | 3 / 0 | `MODEL` · `CONDITIONING` · `LATENT` |
| [南风H3 音频尾段静音补齐](ports-03.md#node-22) | `NanFengAudioPadToDuration` | 2 / 0 | `AUDIO` |

<a name="group-3"></a>

### 南风节点/视频生成

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [NanFengH3UpscaleForSecondPass](ports-03.md#node-23) | `NanFengH3UpscaleForSecondPass` | 3 / 0 | `IMAGE` · `INT` |
| [南风H3 FL2VA末段微量Sigma修复](ports-03.md#node-24) | `NanFengH3AddFinalSigmaStep` | 1 / 0 | `SIGMAS` |
| [南风H3 V10 多参视频生成](ports-03.md#node-25) | `NanFengH3MultiReferenceGeneratorV10` | 172 / 0 | `IMAGE` · `AUDIO` |
| [南风H3 V8 UniBlockSwap延迟安装](ports-03.md#node-26) | `NanFengH3ApplyUniBlockSwap` | 3 / 0 | `MODEL` |
| [南风H3 原图比例画布尺寸](ports-03.md#node-27) | `NanFengH3ImageCanvasSize32` | 2 / 0 | `INT` |
