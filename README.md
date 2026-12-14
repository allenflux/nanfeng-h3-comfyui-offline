<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Nanfeng H3 · 对齐多张参考图的尺寸与视频画布"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/174-h3-long-edge.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

为 MiniMax H3 多参考视频生成准备画布、音频长度和参考条件。放大潜空间后可以重建参考条件，并在切换模型前清理缓存以控制内存峰值。

## 使用示例

![载入参考图像 → 限制图像长边 → 对齐画布尺寸 → 准备多参考生成条件](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.3**　·　**27** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install nanfeng-h3-comfyui-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **MiniMaxH3NativeAudioLock**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [MiniMaxH3NativeAudioLock](docs-cn/ports-01.md#node-1) | `MiniMaxH3NativeAudioLock` | 4 / 0 | `MODEL` · `LATENT` · `AUDIO` |
| [NanFengH3ClearUpscalerCacheResident](docs-cn/ports-01.md#node-2) | `NanFengH3ClearUpscalerCacheResident` | 2 / 0 | `LATENT` · `CONDITIONING` |
| [NanFengH3KJPreviewBridge](docs-cn/ports-01.md#node-3) | `NanFengH3KJPreviewBridge` | 6 / 0 | `MODEL` |
| [NanFengH3LimitImageLongEdge](docs-cn/ports-01.md#node-4) | `NanFengH3LimitImageLongEdge` | 2 / 0 | `IMAGE` |
| [NanFengH3LoadSecondModelAfterCleanup](docs-cn/ports-01.md#node-5) | `NanFengH3LoadSecondModelAfterCleanup` | 3 / 0 | `MODEL` |
| [NanFengH3LowPeakLatentUpscaler](docs-cn/ports-01.md#node-6) | `NanFengH3LowPeakLatentUpscaler` | 7 / 0 | `LATENT` |
| [NanFengH3RebuildRefConditioningForUpscaledLatent](docs-cn/ports-01.md#node-7) | `NanFengH3RebuildRefConditioningForUpscaledLatent` | 22 / 0 | `LATENT` · `CONDITIONING` |
| [NanFengH3ReleaseBeforeLatentUpscale](docs-cn/ports-01.md#node-8) | `NanFengH3ReleaseBeforeLatentUpscale` | 1 / 0 | `LATENT` |
| [NanFengH3ReleaseBeforeSecondModel](docs-cn/ports-01.md#node-9) | `NanFengH3ReleaseBeforeSecondModel` | 3 / 0 | `STRING` · `CONDITIONING` · `LATENT` |
| [NanFengH3ReleaseLatentUpscalerBeforeSecondPass](docs-cn/ports-01.md#node-10) | `NanFengH3ReleaseLatentUpscalerBeforeSecondPass` | 2 / 0 | `LATENT` · `CONDITIONING` |
| [NanFengH3RTXVideoSuperResolution](docs-cn/ports-02.md#node-11) | `NanFengH3RTXVideoSuperResolution` | 6 / 0 | `IMAGE` |
| [NanFengH3TimedAudioVAEDecode](docs-cn/ports-02.md#node-12) | `NanFengH3TimedAudioVAEDecode` | 2 / 0 | `AUDIO` |
| [NanFengH3TimedVideoVAEDecode](docs-cn/ports-02.md#node-13) | `NanFengH3TimedVideoVAEDecode` | 2 / 0 | `IMAGE` |
| [NanFengH3TrimSigmasAtStart](docs-cn/ports-02.md#node-14) | `NanFengH3TrimSigmasAtStart` | 2 / 0 | `SIGMAS` |
| [南风H3 FL2VA条件前释放显存](docs-cn/ports-02.md#node-15) | `NanFengH3ReleaseBeforeConditioning` | 2 / 0 | `CLIP` · `VAE` |
| [南风H3 V3条件模型加载前释放显存](docs-cn/ports-02.md#node-16) | `NanFengH3ReleaseBeforeConditionLoaders` | 3 / 0 | `STRING` |
| [南风H3 VAE前释放显存](docs-cn/ports-02.md#node-17) | `NanFengH3ReleaseBeforeDecode` | 1 / 0 | `LATENT` |
| [南风H3 分块处理（Block Offload）](docs-cn/ports-02.md#node-18) | `NanFengH3BlockOffloadPatch` | 3 / 0 | `MODEL` |
| [南风H3 原生4步LoRA加载器](docs-cn/ports-02.md#node-19) | `NanFengH3NativePrefixLoraLoader` | 3 / 0 | `MODEL` |
| [南风H3 开始前释放显存](docs-cn/ports-02.md#node-20) | `NanFengH3ReleaseAtStart` | 5 / 0 | `STRING` |
| [南风H3 条件后采样前释放显存](docs-cn/ports-03.md#node-21) | `NanFengH3ReleaseBeforeSampling` | 3 / 0 | `MODEL` · `CONDITIONING` · `LATENT` |
| [南风H3 音频尾段静音补齐](docs-cn/ports-03.md#node-22) | `NanFengAudioPadToDuration` | 2 / 0 | `AUDIO` |
| [NanFengH3UpscaleForSecondPass](docs-cn/ports-03.md#node-23) | `NanFengH3UpscaleForSecondPass` | 3 / 0 | `IMAGE` · `INT` |
| [南风H3 FL2VA末段微量Sigma修复](docs-cn/ports-03.md#node-24) | `NanFengH3AddFinalSigmaStep` | 1 / 0 | `SIGMAS` |
| [南风H3 V10 多参视频生成](docs-cn/ports-03.md#node-25) | `NanFengH3MultiReferenceGeneratorV10` | 172 / 0 | `IMAGE` · `AUDIO` |
| [南风H3 V8 UniBlockSwap延迟安装](docs-cn/ports-03.md#node-26) | `NanFengH3ApplyUniBlockSwap` | 3 / 0 | `MODEL` |
| [南风H3 原图比例画布尺寸](docs-cn/ports-03.md#node-27) | `NanFengH3ImageCanvasSize32` | 2 / 0 | `INT` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# nanfeng-h3-comfyui-offline

Offline-ready, memory-guarded repackaging of [nanfeng-h3-comfyui](https://github.com/wwjjqq888888-pixel/nanfeng-h3-comfyui.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`7` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `2` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
