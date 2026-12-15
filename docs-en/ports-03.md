# Nanfeng H3 · Node reference

[Node index](nodes.md) · [Previous](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [南风H3 条件后采样前释放显存](#node-21) | `NanFengH3ReleaseBeforeSampling` | 3 / 0 | `MODEL` · `CONDITIONING` · `LATENT` |
| [南风H3 音频尾段静音补齐](#node-22) | `NanFengAudioPadToDuration` | 2 / 0 | `AUDIO` |
| [NanFengH3UpscaleForSecondPass](#node-23) | `NanFengH3UpscaleForSecondPass` | 3 / 0 | `IMAGE` · `INT` |
| [南风H3 FL2VA末段微量Sigma修复](#node-24) | `NanFengH3AddFinalSigmaStep` | 1 / 0 | `SIGMAS` |
| [南风H3 V10 多参视频生成](#node-25) | `NanFengH3MultiReferenceGeneratorV10` | 172 / 0 | `IMAGE` · `AUDIO` |
| [南风H3 V8 UniBlockSwap延迟安装](#node-26) | `NanFengH3ApplyUniBlockSwap` | 3 / 0 | `MODEL` |
| [南风H3 原图比例画布尺寸](#node-27) | `NanFengH3ImageCanvasSize32` | 2 / 0 | `INT` |

<a name="node-21"></a>

### 南风H3 条件后采样前释放显存

Workflow ID `NanFengH3ReleaseBeforeSampling` · Menu `南风节点/内部`

![南风H3 条件后采样前释放显存 · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `conditioning` | `CONDITIONING` | Conditioning |
| Required | `latent` | `LATENT` | Latent samples |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `conditioning` | `CONDITIONING` | Conditioning |
| Output 3 | `latent` | `LATENT` | Latent samples |

<a name="node-22"></a>

### 南风H3 音频尾段静音补齐

Workflow ID `NanFengAudioPadToDuration` · Menu `南风节点/内部`

![南风H3 音频尾段静音补齐 · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `audio` | `AUDIO` | Audio |
| Required | `duration` | `FLOAT` | 1.0 to 15.0 |
| Output 1 | `AUDIO` | `AUDIO` | Audio |

<a name="node-23"></a>

### NanFengH3UpscaleForSecondPass

Workflow ID `NanFengH3UpscaleForSecondPass` · Menu `南风节点/视频生成`

![NanFengH3UpscaleForSecondPass · wiring diagram](../docs-cn/art/node-023.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `megapixels` | `FLOAT` | 0.2 to 2.0 |
| Required | `method` | `COMBO` | `lanczos` / `bicubic` / `bilinear` / `nearest-exact` |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `width` | `INT` | Integer |
| Output 3 | `height` | `INT` | Integer |

<a name="node-24"></a>

### 南风H3 FL2VA末段微量Sigma修复

Workflow ID `NanFengH3AddFinalSigmaStep` · Menu `南风节点/视频生成`

![南风H3 FL2VA末段微量Sigma修复 · wiring diagram](../docs-cn/art/node-024.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Output 1 | `SIGMAS` | `SIGMAS` | Sigma schedule |

<a name="node-25"></a>

### 南风H3 V10 多参视频生成

Workflow ID `NanFengH3MultiReferenceGeneratorV10` · Menu `南风节点/视频生成`

![南风H3 V10 多参视频生成 · wiring diagram](../docs-cn/art/node-025.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `模型` | `COMBO` | Dropdown |
| Required | `文本编码器` | `COMBO` | Dropdown |
| Required | `文本编码器类型` | `COMBO` | Dropdown |
| Required | `文本编码器设备` | `COMBO` | Dropdown |
| Required | `视频VAE` | `COMBO` | Dropdown |
| Required | `音频VAE` | `COMBO` | Dropdown |
| Required | `模型权重精度` | `COMBO` | Dropdown |
| Required | `SageAttention` | `COMBO` | Dropdown |
| Required | `允许编译` | `BOOLEAN` | Boolean |
| Required | `画面比例` | `COMBO` | Dropdown |
| Required | `百万像素` | `COMBO` | Dropdown |
| Required | `尺寸倍数` | `COMBO` | Dropdown |
| Required | `时长秒` | `FLOAT` | 1.0 to 15.0 |
| Required | `提示词` | `STRING` | Text |
| Required | `随机种子` | `INT` | Integer |
| Required | `采样器` | `COMBO` | Dropdown |
| Required | `调度器` | `COMBO` | Dropdown |
| Required | `采样步数` | `INT` | 1 to 100 |
| Required | `降噪强度` | `FLOAT` | 0.0 to 1.0 |
| Required | `参考图尺寸` | `COMBO` | Dropdown |
| Required | `图片1` | `COMBO` | Dropdown |
| Required | `图片2` | `COMBO` | Dropdown |
| Required | `图片3` | `COMBO` | Dropdown |
| Required | `图片4` | `COMBO` | Dropdown |
| Required | `图片5` | `COMBO` | Dropdown |
| Required | `图片6` | `COMBO` | Dropdown |
| Required | `图片7` | `COMBO` | Dropdown |
| Required | `图片8` | `COMBO` | Dropdown |
| Required | `图片9` | `COMBO` | Dropdown |
| Required | `视频1` | `COMBO` | Dropdown |
| Required | `视频2` | `COMBO` | Dropdown |
| Required | `视频3` | `COMBO` | Dropdown |
| Required | `音频1` | `COMBO` | Dropdown |
| Required | `音频2` | `COMBO` | Dropdown |
| Required | `音频3` | `COMBO` | Dropdown |
| Required | `文生视频` | `BOOLEAN` | Boolean |
| Required | `图生视频` | `BOOLEAN` | Boolean |
| Required | `首尾帧` | `BOOLEAN` | Boolean |
| Required | `启用LoRA` | `BOOLEAN` | Boolean |
| Required | `LoRA1` | `COMBO` | Dropdown |
| Required | `LoRA1强度` | `FLOAT` | -4.0 to 4.0 |
| Required | `LoRA2` | `COMBO` | Dropdown |
| Required | `LoRA2强度` | `FLOAT` | -4.0 to 4.0 |
| Required | `LoRA3` | `COMBO` | Dropdown |
| Required | `LoRA3强度` | `FLOAT` | -4.0 to 4.0 |
| Required | `启用SolAttn` | `BOOLEAN` | Boolean |
| Required | `SolAttn_tau` | `FLOAT` | 0.1 to 5.0 |
| Required | `SolAttn阈值类型` | `COMBO` | Dropdown |
| Required | `SolAttn精确模式` | `COMBO` | Dropdown |
| Required | `SolAttn完整末步` | `INT` | 0 to 100 |
| Required | `SolAttn末段比例` | `FLOAT` | 0.0 to 1.0 |
| Required | `SolAttn前缀Token` | `INT` | 0 to 1000000 |
| Required | `启用T8缓存` | `BOOLEAN` | Boolean |
| Required | `T8残差阈值` | `FLOAT` | 0.0 to 1.0 |
| Required | `T8开始比例` | `FLOAT` | 0.0 to 1.0 |
| Required | `T8结束比例` | `FLOAT` | 0.0 to 1.0 |
| Required | `T8连续命中` | `INT` | 1 to 10 |
| Required | `T8缓存设备` | `COMBO` | Dropdown |
| Required | `T8指标步幅` | `INT` | 1 to 32 |
| Required | `T8详细日志` | `BOOLEAN` | Boolean |
| Required | `固定随机种子` | `BOOLEAN` | Boolean |
| Required | `启用西格玛调节` | `BOOLEAN` | Boolean |
| Required | `视频西格玛偏移` | `FLOAT` | 0.01 to 100.0 |
| Required | `音频西格玛偏移` | `FLOAT` | 0.01 to 100.0 |
| Required | `西格玛模式` | `COMBO` | Dropdown |
| Required | `低西格玛开始` | `FLOAT` | 0.0 to 1.0 |
| Required | `低西格玛结束` | `FLOAT` | 0.0 to 1.0 |
| Required | `每区间细分` | `INT` | 1 to 8 |
| Required | `加密曲线` | `COMBO` | Dropdown |
| Required | `手动西格玛` | `STRING` | Text |
| Required | `启用双采样` | `BOOLEAN` | Boolean |
| Required | `双采后段比例` | `FLOAT` | 0.05 to 0.95 |
| Required | `双采后段采样器` | `COMBO` | Dropdown |
| Required | `启用高清二采` | `BOOLEAN` | Boolean |
| Required | `一采步数` | `INT` | 1 to 100 |
| Required | `二采百万像素` | `COMBO` | Dropdown |
| Required | `二采放大方法` | `COMBO` | Dropdown |
| Required | `二采步数` | `INT` | 1 to 30 |
| Required | `二采降噪` | `FLOAT` | 0.05 to 0.6 |
| Required | `二采采样器` | `COMBO` | Dropdown |
| Required | `二采调度器` | `COMBO` | Dropdown |
| Required | `二采模型` | `COMBO` | Dropdown |
| Required | `二采起始Sigma` | `FLOAT` | 0.01 to 1.0 |
| Required | `H3专用注意力` | `COMBO` | Dropdown |
| Required | `启动准备` | `COMBO` | Dropdown |
| Required | `单人小脸修复` | `BOOLEAN` | Boolean |
| Required | `多人小脸修复` | `BOOLEAN` | Boolean |
| Required | `人物1身份参考` | `COMBO` | Dropdown |
| Required | `人物2身份参考` | `COMBO` | Dropdown |
| Required | `人物1图中位置` | `COMBO` | Dropdown |
| Required | `人物2图中位置` | `COMBO` | Dropdown |
| Required | `全局修复` | `BOOLEAN` | Boolean |
| Required | `全局修复倍率` | `COMBO` | Dropdown |
| Required | `Sigma策略` | `COMBO` | Dropdown |
| Required | `分块处理（节约显存）` | `COMBO` | Dropdown |
| Required | `分块卸载层数` | `INT` | 0 to 50 |
| Required | `全局修复LoRA模式` | `COMBO` | Dropdown |
| Required | `全局修复LoRA` | `COMBO` | Dropdown |
| Required | `全局修复LoRA强度` | `FLOAT` | -2.0 to 2.0 |
| Required | `全局修复步数` | `INT` | 1 to 20 |
| Required | `全局修复降噪` | `FLOAT` | 0.01 to 1.0 |
| Required | `全局修复Sigma策略` | `COMBO` | Dropdown |
| Required | `全局修复范围` | `COMBO` | Dropdown |
| Required | `低显存注意力分头数` | `INT` | 1 to 56 |
| Required | `运行时预留显存GB` | `FLOAT` | 0.0 to 24.0 |
| Required | `启用运行时预留显存` | `BOOLEAN` | Boolean |
| Required | `启用UniBlockSwap` | `BOOLEAN` | Boolean |
| Required | `UniBlockSwap常驻块数` | `INT` | 1 to 49 |
| Required | `启用H3潜空间放大二采` | `BOOLEAN` | Boolean |
| Required | `H3潜空间放大模型` | `COMBO` | Dropdown |
| Required | `H3潜空间目标百万像素` | `FLOAT` | 0.1 to 8.0 |
| Required | `H3潜空间对齐` | `COMBO` | Dropdown |
| Required | `H3潜空间精度` | `COMBO` | Dropdown |
| Required | `H3二采Sigma` | `STRING` | Text |
| Required | `H3二采LoRA模式` | `COMBO` | Dropdown |
| Required | `H3二采LoRA` | `STRING` | Text |
| Required | `H3二采LoRA强度` | `FLOAT` | -2.0 to 2.0 |
| Required | `H3一采步数` | `INT` | 1 to 20 |
| Required | `H3二采步数` | `INT` | 1 to 12 |
| Required | `H3完整Sigma序列` | `STRING` | Text |
| Required | `参考图最长边` | `COMBO` | Dropdown |
| Required | `V81一采使用手动Sigma` | `BOOLEAN` | Boolean |
| Required | `启用实时预览` | `BOOLEAN` | Boolean |
| Required | `实时预览最长边` | `INT` | 128 to 2048 |
| Required | `实时预览帧数` | `INT` | 1 to 48 |
| Required | `实时预览帧率` | `INT` | 1 to 24 |
| Required | `实时预览JPEG质量` | `INT` | 30 to 100 |
| Required | `启用RTX视频超分` | `BOOLEAN` | Boolean |
| Required | `RTX缩放方式` | `COMBO` | Dropdown |
| Required | `RTX缩放倍数` | `FLOAT` | 1.0 to 4.0 |
| Required | `RTX目标宽度` | `INT` | 64 to 8192 |
| Required | `RTX目标高度` | `INT` | 64 to 8192 |
| Required | `RTX质量` | `COMBO` | Dropdown |
| Required | `启用H3 SLA` | `BOOLEAN` | Boolean |
| Required | `SLA稀疏率` | `FLOAT` | 0.0 to 0.95 |
| Required | `SLA块大小` | `COMBO` | Dropdown |
| Required | `SLA最短序列` | `INT` | 0 to 1000000 |
| Required | `SLA末尾稠密步数` | `INT` | 0 to 8 |
| Required | `SLA保护音频` | `BOOLEAN` | Boolean |
| Required | `SLA指定稠密步` | `STRING` | Text |
| Required | `SLA稠密后端` | `COMBO` | Dropdown |
| Required | `SLA关闭FP16累加` | `BOOLEAN` | Boolean |
| Required | `SLA稳定运动` | `BOOLEAN` | Boolean |
| Required | `LoRA1启用` | `BOOLEAN` | Boolean |
| Required | `LoRA2启用` | `BOOLEAN` | Boolean |
| Required | `LoRA3启用` | `BOOLEAN` | Boolean |
| Required | `LoRA4` | `COMBO` | Dropdown |
| Required | `LoRA4强度` | `FLOAT` | -4.0 to 4.0 |
| Required | `LoRA4启用` | `BOOLEAN` | Boolean |
| Required | `LoRA5` | `COMBO` | Dropdown |
| Required | `LoRA5强度` | `FLOAT` | -4.0 to 4.0 |
| Required | `LoRA5启用` | `BOOLEAN` | Boolean |
| Required | `LoRA6` | `COMBO` | Dropdown |
| Required | `LoRA6强度` | `FLOAT` | -4.0 to 4.0 |
| Required | `LoRA6启用` | `BOOLEAN` | Boolean |
| Required | `LoRA7` | `COMBO` | Dropdown |
| Required | `LoRA7强度` | `FLOAT` | -4.0 to 4.0 |
| Required | `LoRA7启用` | `BOOLEAN` | Boolean |
| Required | `LoRA8` | `COMBO` | Dropdown |
| Required | `LoRA8强度` | `FLOAT` | -4.0 to 4.0 |
| Required | `LoRA8启用` | `BOOLEAN` | Boolean |
| Required | `启用锁音频` | `BOOLEAN` | Boolean |
| Required | `开启音频驱动模式` | `BOOLEAN` | Boolean |
| Required | `音频驱动文件` | `STRING` | Text |
| Required | `音频驱动打点` | `STRING` | Text |
| Required | `音频驱动分段图片` | `STRING` | Text |
| Required | `音频驱动分段分镜` | `STRING` | Text |
| Required | `音频驱动创意` | `STRING` | Text |
| Required | `音频驱动排除范围` | `STRING` | Text |
| Required | `音频驱动当前起点` | `FLOAT` | 0.0 to 86400.0 |
| Required | `音频驱动当前终点` | `FLOAT` | 0.0 to 86400.0 |
| Required | `恒定触发词` | `STRING` | Text |
| Output 1 | `图像` | `IMAGE` | Image batch |
| Output 2 | `音频` | `AUDIO` | Audio |

<a name="node-26"></a>

### 南风H3 V8 UniBlockSwap延迟安装

Workflow ID `NanFengH3ApplyUniBlockSwap` · Menu `南风节点/视频生成`

![南风H3 V8 UniBlockSwap延迟安装 · wiring diagram](../docs-cn/art/node-026.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `conditioning_dependency` | `CONDITIONING` | Conditioning |
| Required | `num_blocks` | `INT` | 1 to 49 |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-27"></a>

### 南风H3 原图比例画布尺寸

Workflow ID `NanFengH3ImageCanvasSize32` · Menu `南风节点/视频生成`

![南风H3 原图比例画布尺寸 · wiring diagram](../docs-cn/art/node-027.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `megapixels` | `FLOAT` | 0.2 to 2.0 |
| Output 1 | `width` | `INT` | Integer |
| Output 2 | `height` | `INT` | Integer |

[Node index](nodes.md) · [Previous](ports-02.md)
