# Nanfeng H3

[简体中文](README.md) · English

## About

Prepare reference images, canvas dimensions, and audio duration for MiniMax H3. Rebuild reference conditioning after latent upscaling for a second pass.

**Features**

- Canvas dimensions aligned to 32 pixels with a configurable long edge limit
- Reference inputs for up to nine images, three videos and three audio clips
- Conditioning reconstruction after latent upscaling

<a name="catalog"></a>

[Browse all 27 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Align the canvas for multiple references</summary>

1. Load the reference images.
2. Limit the longest image edge.
3. Align the canvas dimensions.
4. Prepare conditioning from multiple references.

Nodes · [NanFengH3LimitImageLongEdge](docs-en/ports-01.md#node-4) · [南风H3 原图比例画布尺寸](docs-en/ports-03.md#node-27) · [南风H3 V10 多参视频生成](docs-en/ports-03.md#node-25)

![Align the canvas for multiple references (Chinese diagram)](docs-cn/art/workflow.svg)

![NanFengH3LimitImageLongEdge wiring diagram](docs-cn/art/node-004.svg)

</details>

<details>
<summary>Scale to a long-edge limit</summary>

The `max_long_edge` limit scales down the longer side of a `128 × 96` image and keeps the aspect ratio intact.

Example node · [NanFengH3LimitImageLongEdge](docs-en/ports-01.md#node-4)

![Scale to a long-edge limit](docs-cn/art/node-004.svg)

</details>

## ComfyUI workflow

[Scale to a long-edge limit · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/174-h3-long-edge.json)

The preview should measure `64 × 48` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install nanfeng-h3-comfyui-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `南风H3 V10 多参视频生成`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
