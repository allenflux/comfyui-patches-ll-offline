# ComfyUI\_Patches\_ll · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [DitForwardOverrider](#node-1) | `DitForwardOverrider` | 1 / 0 | `MODEL` |
| [FluxForwardOverrider](#node-2) | `FluxForwardOverrider` | 1 / 0 | `MODEL` |
| [VideoForwardOverrider](#node-3) | `VideoForwardOverrider` | 1 / 0 | `MODEL` |
| [ApplyFirstBlockCachePatch](#node-4) | `ApplyFirstBlockCachePatch` | 2 / 0 | `MODEL` |
| [ApplyFirstBlockCachePatchAdvanced](#node-5) | `ApplyFirstBlockCachePatchAdvanced` | 4 / 0 | `MODEL` |
| [ApplyTeaCachePatch](#node-6) | `ApplyTeaCachePatch` | 2 / 2 | `MODEL` |
| [ApplyTeaCachePatchAdvanced](#node-7) | `ApplyTeaCachePatchAdvanced` | 4 / 2 | `MODEL` |

<a name="node-1"></a>

### DitForwardOverrider

工作流标识 `DitForwardOverrider`　·　菜单 `patches/dit`

```mermaid
flowchart LR
    N["DitForwardOverrider"]
    A["model · MODEL"] -->|必填| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-2"></a>

### FluxForwardOverrider

工作流标识 `FluxForwardOverrider`　·　菜单 `patches/dit`

```mermaid
flowchart LR
    N["FluxForwardOverrider"]
    A["model · MODEL"] -->|必填| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-3"></a>

### VideoForwardOverrider

工作流标识 `VideoForwardOverrider`　·　菜单 `patches/dit`

```mermaid
flowchart LR
    N["VideoForwardOverrider"]
    A["model · MODEL"] -->|必填| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-4"></a>

### ApplyFirstBlockCachePatch

工作流标识 `ApplyFirstBlockCachePatch`　·　菜单 `patches/speed`

```mermaid
flowchart LR
    N["ApplyFirstBlockCachePatch"]
    A["model · MODEL<br/>residual_diff_threshold · FLOAT"] -->|必填| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `residual_diff_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-5"></a>

### ApplyFirstBlockCachePatchAdvanced

工作流标识 `ApplyFirstBlockCachePatchAdvanced`　·　菜单 `patches/speed`

```mermaid
flowchart LR
    N["ApplyFirstBlockCachePatchAdvanced"]
    A["model · MODEL<br/>residual_diff_threshold · FLOAT<br/>start_at · FLOAT<br/>end_at · FLOAT"] -->|必填| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `residual_diff_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-6"></a>

### ApplyTeaCachePatch

工作流标识 `ApplyTeaCachePatch`　·　菜单 `patches/speed`

```mermaid
flowchart LR
    N["ApplyTeaCachePatch"]
    A["model · MODEL<br/>rel_l1_thresh · FLOAT"] -->|必填| N
    B["cache_device · COMBO<br/>wan_coefficients · COMBO"] -->|可选| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `rel_l1_thresh` | `FLOAT` | 0.0 ～ 5.0 |
| 可选 | `cache_device` | `COMBO` | 下拉选项 |
| 可选 | `wan_coefficients` | `COMBO` | 下拉选项 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-7"></a>

### ApplyTeaCachePatchAdvanced

工作流标识 `ApplyTeaCachePatchAdvanced`　·　菜单 `patches/speed`

```mermaid
flowchart LR
    N["ApplyTeaCachePatchAdvanced"]
    A["model · MODEL<br/>rel_l1_thresh · FLOAT<br/>start_at · FLOAT<br/>end_at · FLOAT"] -->|必填| N
    B["cache_device · COMBO<br/>wan_coefficients · COMBO"] -->|可选| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `rel_l1_thresh` | `FLOAT` | 0.0 ～ 5.0 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `cache_device` | `COMBO` | 下拉选项 |
| 可选 | `wan_coefficients` | `COMBO` | 下拉选项 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

[返回节点索引](../README.md#catalog)
