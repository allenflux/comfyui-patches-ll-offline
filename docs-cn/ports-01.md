# Patches ll · 接线图册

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

![DitForwardOverrider · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-2"></a>

### FluxForwardOverrider

工作流标识 `FluxForwardOverrider`　·　菜单 `patches/dit`

![FluxForwardOverrider · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-3"></a>

### VideoForwardOverrider

工作流标识 `VideoForwardOverrider`　·　菜单 `patches/dit`

![VideoForwardOverrider · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-4"></a>

### ApplyFirstBlockCachePatch

工作流标识 `ApplyFirstBlockCachePatch`　·　菜单 `patches/speed`

![ApplyFirstBlockCachePatch · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `residual_diff_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-5"></a>

### ApplyFirstBlockCachePatchAdvanced

工作流标识 `ApplyFirstBlockCachePatchAdvanced`　·　菜单 `patches/speed`

![ApplyFirstBlockCachePatchAdvanced · 接线图](art/node-005.svg)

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

![ApplyTeaCachePatch · 接线图](art/node-006.svg)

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

![ApplyTeaCachePatchAdvanced · 接线图](art/node-007.svg)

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
