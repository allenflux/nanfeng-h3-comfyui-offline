# nanfeng-h3-comfyui · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `NanFengH3ReleaseBeforeSampling`　·　菜单 `南风节点/内部`

```mermaid
flowchart LR
    N["南风H3 条件后采样前释放显存"]
    A["model · MODEL<br/>conditioning · CONDITIONING<br/>latent · LATENT"] -->|必填| N
    N -->|输出| Z["model · MODEL<br/>conditioning · CONDITIONING<br/>latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `conditioning` | `CONDITIONING` | 条件数据 |
| 输出 3 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-22"></a>

### 南风H3 音频尾段静音补齐

工作流标识 `NanFengAudioPadToDuration`　·　菜单 `南风节点/内部`

```mermaid
flowchart LR
    N["南风H3 音频尾段静音补齐"]
    A["audio · AUDIO<br/>duration · FLOAT"] -->|必填| N
    N -->|输出| Z["AUDIO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `audio` | `AUDIO` | 音频 |
| 必填 | `duration` | `FLOAT` | 1.0 ～ 15.0 |
| 输出 1 | `AUDIO` | `AUDIO` | 音频 |

<a name="node-23"></a>

### NanFengH3UpscaleForSecondPass

工作流标识 `NanFengH3UpscaleForSecondPass`　·　菜单 `南风节点/视频生成`

```mermaid
flowchart LR
    N["NanFengH3UpscaleForSecondPass"]
    A["image · IMAGE<br/>megapixels · FLOAT<br/>method · COMBO"] -->|必填| N
    N -->|输出| Z["image · IMAGE<br/>width · INT<br/>height · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `megapixels` | `FLOAT` | 0.2 ～ 2.0 |
| 必填 | `method` | `COMBO` | `lanczos` / `bicubic` / `bilinear` / `nearest-exact` |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `width` | `INT` | 整数 |
| 输出 3 | `height` | `INT` | 整数 |

<a name="node-24"></a>

### 南风H3 FL2VA末段微量Sigma修复

工作流标识 `NanFengH3AddFinalSigmaStep`　·　菜单 `南风节点/视频生成`

```mermaid
flowchart LR
    N["南风H3 FL2VA末段微量Sigma修复"]
    A["sigmas · SIGMAS"] -->|必填| N
    N -->|输出| Z["SIGMAS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 输出 1 | `SIGMAS` | `SIGMAS` | 噪声强度序列 |

<a name="node-25"></a>

### 南风H3 V10 多参视频生成

工作流标识 `NanFengH3MultiReferenceGeneratorV10`　·　菜单 `南风节点/视频生成`

```mermaid
flowchart LR
    N["南风H3 V10 多参视频生成"]
    A["模型 · COMBO<br/>文本编码器 · COMBO<br/>文本编码器类型 · COMBO<br/>文本编码器设备 · COMBO<br/>另有 168 项"] -->|必填| N
    N -->|输出| Z["图像 · IMAGE<br/>音频 · AUDIO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `模型` | `COMBO` | 下拉选项 |
| 必填 | `文本编码器` | `COMBO` | 下拉选项 |
| 必填 | `文本编码器类型` | `COMBO` | 下拉选项 |
| 必填 | `文本编码器设备` | `COMBO` | 下拉选项 |
| 必填 | `视频VAE` | `COMBO` | 下拉选项 |
| 必填 | `音频VAE` | `COMBO` | 下拉选项 |
| 必填 | `模型权重精度` | `COMBO` | 下拉选项 |
| 必填 | `SageAttention` | `COMBO` | 下拉选项 |
| 必填 | `允许编译` | `BOOLEAN` | 布尔值 |
| 必填 | `画面比例` | `COMBO` | 下拉选项 |
| 必填 | `百万像素` | `COMBO` | 下拉选项 |
| 必填 | `尺寸倍数` | `COMBO` | 下拉选项 |
| 必填 | `时长秒` | `FLOAT` | 1.0 ～ 15.0 |
| 必填 | `提示词` | `STRING` | 文本 |
| 必填 | `随机种子` | `INT` | 整数 |
| 必填 | `采样器` | `COMBO` | 下拉选项 |
| 必填 | `调度器` | `COMBO` | 下拉选项 |
| 必填 | `采样步数` | `INT` | 1 ～ 100 |
| 必填 | `降噪强度` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `参考图尺寸` | `COMBO` | 下拉选项 |
| 必填 | `图片1` | `COMBO` | 下拉选项 |
| 必填 | `图片2` | `COMBO` | 下拉选项 |
| 必填 | `图片3` | `COMBO` | 下拉选项 |
| 必填 | `图片4` | `COMBO` | 下拉选项 |
| 必填 | `图片5` | `COMBO` | 下拉选项 |
| 必填 | `图片6` | `COMBO` | 下拉选项 |
| 必填 | `图片7` | `COMBO` | 下拉选项 |
| 必填 | `图片8` | `COMBO` | 下拉选项 |
| 必填 | `图片9` | `COMBO` | 下拉选项 |
| 必填 | `视频1` | `COMBO` | 下拉选项 |
| 必填 | `视频2` | `COMBO` | 下拉选项 |
| 必填 | `视频3` | `COMBO` | 下拉选项 |
| 必填 | `音频1` | `COMBO` | 下拉选项 |
| 必填 | `音频2` | `COMBO` | 下拉选项 |
| 必填 | `音频3` | `COMBO` | 下拉选项 |
| 必填 | `文生视频` | `BOOLEAN` | 布尔值 |
| 必填 | `图生视频` | `BOOLEAN` | 布尔值 |
| 必填 | `首尾帧` | `BOOLEAN` | 布尔值 |
| 必填 | `启用LoRA` | `BOOLEAN` | 布尔值 |
| 必填 | `LoRA1` | `COMBO` | 下拉选项 |
| 必填 | `LoRA1强度` | `FLOAT` | -4.0 ～ 4.0 |
| 必填 | `LoRA2` | `COMBO` | 下拉选项 |
| 必填 | `LoRA2强度` | `FLOAT` | -4.0 ～ 4.0 |
| 必填 | `LoRA3` | `COMBO` | 下拉选项 |
| 必填 | `LoRA3强度` | `FLOAT` | -4.0 ～ 4.0 |
| 必填 | `启用SolAttn` | `BOOLEAN` | 布尔值 |
| 必填 | `SolAttn_tau` | `FLOAT` | 0.1 ～ 5.0 |
| 必填 | `SolAttn阈值类型` | `COMBO` | 下拉选项 |
| 必填 | `SolAttn精确模式` | `COMBO` | 下拉选项 |
| 必填 | `SolAttn完整末步` | `INT` | 0 ～ 100 |
| 必填 | `SolAttn末段比例` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `SolAttn前缀Token` | `INT` | 0 ～ 1000000 |
| 必填 | `启用T8缓存` | `BOOLEAN` | 布尔值 |
| 必填 | `T8残差阈值` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `T8开始比例` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `T8结束比例` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `T8连续命中` | `INT` | 1 ～ 10 |
| 必填 | `T8缓存设备` | `COMBO` | 下拉选项 |
| 必填 | `T8指标步幅` | `INT` | 1 ～ 32 |
| 必填 | `T8详细日志` | `BOOLEAN` | 布尔值 |
| 必填 | `固定随机种子` | `BOOLEAN` | 布尔值 |
| 必填 | `启用西格玛调节` | `BOOLEAN` | 布尔值 |
| 必填 | `视频西格玛偏移` | `FLOAT` | 0.01 ～ 100.0 |
| 必填 | `音频西格玛偏移` | `FLOAT` | 0.01 ～ 100.0 |
| 必填 | `西格玛模式` | `COMBO` | 下拉选项 |
| 必填 | `低西格玛开始` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `低西格玛结束` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `每区间细分` | `INT` | 1 ～ 8 |
| 必填 | `加密曲线` | `COMBO` | 下拉选项 |
| 必填 | `手动西格玛` | `STRING` | 文本 |
| 必填 | `启用双采样` | `BOOLEAN` | 布尔值 |
| 必填 | `双采后段比例` | `FLOAT` | 0.05 ～ 0.95 |
| 必填 | `双采后段采样器` | `COMBO` | 下拉选项 |
| 必填 | `启用高清二采` | `BOOLEAN` | 布尔值 |
| 必填 | `一采步数` | `INT` | 1 ～ 100 |
| 必填 | `二采百万像素` | `COMBO` | 下拉选项 |
| 必填 | `二采放大方法` | `COMBO` | 下拉选项 |
| 必填 | `二采步数` | `INT` | 1 ～ 30 |
| 必填 | `二采降噪` | `FLOAT` | 0.05 ～ 0.6 |
| 必填 | `二采采样器` | `COMBO` | 下拉选项 |
| 必填 | `二采调度器` | `COMBO` | 下拉选项 |
| 必填 | `二采模型` | `COMBO` | 下拉选项 |
| 必填 | `二采起始Sigma` | `FLOAT` | 0.01 ～ 1.0 |
| 必填 | `H3专用注意力` | `COMBO` | 下拉选项 |
| 必填 | `启动准备` | `COMBO` | 下拉选项 |
| 必填 | `单人小脸修复` | `BOOLEAN` | 布尔值 |
| 必填 | `多人小脸修复` | `BOOLEAN` | 布尔值 |
| 必填 | `人物1身份参考` | `COMBO` | 下拉选项 |
| 必填 | `人物2身份参考` | `COMBO` | 下拉选项 |
| 必填 | `人物1图中位置` | `COMBO` | 下拉选项 |
| 必填 | `人物2图中位置` | `COMBO` | 下拉选项 |
| 必填 | `全局修复` | `BOOLEAN` | 布尔值 |
| 必填 | `全局修复倍率` | `COMBO` | 下拉选项 |
| 必填 | `Sigma策略` | `COMBO` | 下拉选项 |
| 必填 | `分块处理（节约显存）` | `COMBO` | 下拉选项 |
| 必填 | `分块卸载层数` | `INT` | 0 ～ 50 |
| 必填 | `全局修复LoRA模式` | `COMBO` | 下拉选项 |
| 必填 | `全局修复LoRA` | `COMBO` | 下拉选项 |
| 必填 | `全局修复LoRA强度` | `FLOAT` | -2.0 ～ 2.0 |
| 必填 | `全局修复步数` | `INT` | 1 ～ 20 |
| 必填 | `全局修复降噪` | `FLOAT` | 0.01 ～ 1.0 |
| 必填 | `全局修复Sigma策略` | `COMBO` | 下拉选项 |
| 必填 | `全局修复范围` | `COMBO` | 下拉选项 |
| 必填 | `低显存注意力分头数` | `INT` | 1 ～ 56 |
| 必填 | `运行时预留显存GB` | `FLOAT` | 0.0 ～ 24.0 |
| 必填 | `启用运行时预留显存` | `BOOLEAN` | 布尔值 |
| 必填 | `启用UniBlockSwap` | `BOOLEAN` | 布尔值 |
| 必填 | `UniBlockSwap常驻块数` | `INT` | 1 ～ 49 |
| 必填 | `启用H3潜空间放大二采` | `BOOLEAN` | 布尔值 |
| 必填 | `H3潜空间放大模型` | `COMBO` | 下拉选项 |
| 必填 | `H3潜空间目标百万像素` | `FLOAT` | 0.1 ～ 8.0 |
| 必填 | `H3潜空间对齐` | `COMBO` | 下拉选项 |
| 必填 | `H3潜空间精度` | `COMBO` | 下拉选项 |
| 必填 | `H3二采Sigma` | `STRING` | 文本 |
| 必填 | `H3二采LoRA模式` | `COMBO` | 下拉选项 |
| 必填 | `H3二采LoRA` | `STRING` | 文本 |
| 必填 | `H3二采LoRA强度` | `FLOAT` | -2.0 ～ 2.0 |
| 必填 | `H3一采步数` | `INT` | 1 ～ 20 |
| 必填 | `H3二采步数` | `INT` | 1 ～ 12 |
| 必填 | `H3完整Sigma序列` | `STRING` | 文本 |
| 必填 | `参考图最长边` | `COMBO` | 下拉选项 |
| 必填 | `V81一采使用手动Sigma` | `BOOLEAN` | 布尔值 |
| 必填 | `启用实时预览` | `BOOLEAN` | 布尔值 |
| 必填 | `实时预览最长边` | `INT` | 128 ～ 2048 |
| 必填 | `实时预览帧数` | `INT` | 1 ～ 48 |
| 必填 | `实时预览帧率` | `INT` | 1 ～ 24 |
| 必填 | `实时预览JPEG质量` | `INT` | 30 ～ 100 |
| 必填 | `启用RTX视频超分` | `BOOLEAN` | 布尔值 |
| 必填 | `RTX缩放方式` | `COMBO` | 下拉选项 |
| 必填 | `RTX缩放倍数` | `FLOAT` | 1.0 ～ 4.0 |
| 必填 | `RTX目标宽度` | `INT` | 64 ～ 8192 |
| 必填 | `RTX目标高度` | `INT` | 64 ～ 8192 |
| 必填 | `RTX质量` | `COMBO` | 下拉选项 |
| 必填 | `启用H3 SLA` | `BOOLEAN` | 布尔值 |
| 必填 | `SLA稀疏率` | `FLOAT` | 0.0 ～ 0.95 |
| 必填 | `SLA块大小` | `COMBO` | 下拉选项 |
| 必填 | `SLA最短序列` | `INT` | 0 ～ 1000000 |
| 必填 | `SLA末尾稠密步数` | `INT` | 0 ～ 8 |
| 必填 | `SLA保护音频` | `BOOLEAN` | 布尔值 |
| 必填 | `SLA指定稠密步` | `STRING` | 文本 |
| 必填 | `SLA稠密后端` | `COMBO` | 下拉选项 |
| 必填 | `SLA关闭FP16累加` | `BOOLEAN` | 布尔值 |
| 必填 | `SLA稳定运动` | `BOOLEAN` | 布尔值 |
| 必填 | `LoRA1启用` | `BOOLEAN` | 布尔值 |
| 必填 | `LoRA2启用` | `BOOLEAN` | 布尔值 |
| 必填 | `LoRA3启用` | `BOOLEAN` | 布尔值 |
| 必填 | `LoRA4` | `COMBO` | 下拉选项 |
| 必填 | `LoRA4强度` | `FLOAT` | -4.0 ～ 4.0 |
| 必填 | `LoRA4启用` | `BOOLEAN` | 布尔值 |
| 必填 | `LoRA5` | `COMBO` | 下拉选项 |
| 必填 | `LoRA5强度` | `FLOAT` | -4.0 ～ 4.0 |
| 必填 | `LoRA5启用` | `BOOLEAN` | 布尔值 |
| 必填 | `LoRA6` | `COMBO` | 下拉选项 |
| 必填 | `LoRA6强度` | `FLOAT` | -4.0 ～ 4.0 |
| 必填 | `LoRA6启用` | `BOOLEAN` | 布尔值 |
| 必填 | `LoRA7` | `COMBO` | 下拉选项 |
| 必填 | `LoRA7强度` | `FLOAT` | -4.0 ～ 4.0 |
| 必填 | `LoRA7启用` | `BOOLEAN` | 布尔值 |
| 必填 | `LoRA8` | `COMBO` | 下拉选项 |
| 必填 | `LoRA8强度` | `FLOAT` | -4.0 ～ 4.0 |
| 必填 | `LoRA8启用` | `BOOLEAN` | 布尔值 |
| 必填 | `启用锁音频` | `BOOLEAN` | 布尔值 |
| 必填 | `开启音频驱动模式` | `BOOLEAN` | 布尔值 |
| 必填 | `音频驱动文件` | `STRING` | 文本 |
| 必填 | `音频驱动打点` | `STRING` | 文本 |
| 必填 | `音频驱动分段图片` | `STRING` | 文本 |
| 必填 | `音频驱动分段分镜` | `STRING` | 文本 |
| 必填 | `音频驱动创意` | `STRING` | 文本 |
| 必填 | `音频驱动排除范围` | `STRING` | 文本 |
| 必填 | `音频驱动当前起点` | `FLOAT` | 0.0 ～ 86400.0 |
| 必填 | `音频驱动当前终点` | `FLOAT` | 0.0 ～ 86400.0 |
| 必填 | `恒定触发词` | `STRING` | 文本 |
| 输出 1 | `图像` | `IMAGE` | 图像批次 |
| 输出 2 | `音频` | `AUDIO` | 音频 |

<a name="node-26"></a>

### 南风H3 V8 UniBlockSwap延迟安装

工作流标识 `NanFengH3ApplyUniBlockSwap`　·　菜单 `南风节点/视频生成`

```mermaid
flowchart LR
    N["南风H3 V8 UniBlockSwap延迟安装"]
    A["model · MODEL<br/>conditioning_dependency · CONDITIONING<br/>num_blocks · INT"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `conditioning_dependency` | `CONDITIONING` | 条件数据 |
| 必填 | `num_blocks` | `INT` | 1 ～ 49 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-27"></a>

### 南风H3 原图比例画布尺寸

工作流标识 `NanFengH3ImageCanvasSize32`　·　菜单 `南风节点/视频生成`

```mermaid
flowchart LR
    N["南风H3 原图比例画布尺寸"]
    A["image · IMAGE<br/>megapixels · FLOAT"] -->|必填| N
    N -->|输出| Z["width · INT<br/>height · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `megapixels` | `FLOAT` | 0.2 ～ 2.0 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)
