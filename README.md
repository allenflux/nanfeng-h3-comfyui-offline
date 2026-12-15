# Nanfeng H3

简体中文 · [English](README.en.md)

## 简介

为 MiniMax H3 多参考视频生成准备画布、音频长度和参考条件。

**主要功能**

- 通过 `max_long_edge` 限制长边，画布尺寸按 32 像素对齐
- 最多支持 9 张图片、3 段视频和 3 段音频作为参考
- 放大潜变量后可重建生成条件

<a name="catalog"></a>

[查看全部 27 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>为多张参考图对齐画幅</summary>

多张参考图的尺寸不一致时，先限制长边，再对齐生成画布。需要二次采样时，可在潜空间放大后重建参考条件，使其适配新的画面尺寸。

相关节点　[NanFengH3LimitImageLongEdge](docs-cn/ports-01.md#node-4) · [南风H3 原图比例画布尺寸](docs-cn/ports-03.md#node-27) · [南风H3 V10 多参视频生成](docs-cn/ports-03.md#node-25)

![为多张参考图对齐画幅](docs-cn/art/workflow.svg)

![NanFengH3LimitImageLongEdge 接线图](docs-cn/art/node-004.svg)

</details>

<details>
<summary>按长边等比缩小</summary>

按 `max_long_edge` 限制 `128 × 96` 输入图的最长边，短边随比例缩小。

示例节点　[NanFengH3LimitImageLongEdge](docs-cn/ports-01.md#node-4)

![按长边等比缩小](docs-cn/art/node-004.svg)

</details>

## ComfyUI 工作流

[按长边等比缩小 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/174-h3-long-edge.json)

预览图尺寸应为 `64 × 48` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install nanfeng-h3-comfyui-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `南风H3 V10 多参视频生成`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md)

<a name="original"></a>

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
