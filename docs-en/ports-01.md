# Patches ll · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `DitForwardOverrider` · Menu `patches/dit`

![DitForwardOverrider · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Output 1 | `model` | `MODEL` | Diffusion model |

<a name="node-2"></a>

### FluxForwardOverrider

Workflow ID `FluxForwardOverrider` · Menu `patches/dit`

![FluxForwardOverrider · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Output 1 | `model` | `MODEL` | Diffusion model |

<a name="node-3"></a>

### VideoForwardOverrider

Workflow ID `VideoForwardOverrider` · Menu `patches/dit`

![VideoForwardOverrider · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Output 1 | `model` | `MODEL` | Diffusion model |

<a name="node-4"></a>

### ApplyFirstBlockCachePatch

Workflow ID `ApplyFirstBlockCachePatch` · Menu `patches/speed`

![ApplyFirstBlockCachePatch · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `residual_diff_threshold` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `model` | `MODEL` | Diffusion model |

<a name="node-5"></a>

### ApplyFirstBlockCachePatchAdvanced

Workflow ID `ApplyFirstBlockCachePatchAdvanced` · Menu `patches/speed`

![ApplyFirstBlockCachePatchAdvanced · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `residual_diff_threshold` | `FLOAT` | 0.0 to 1.0 |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `model` | `MODEL` | Diffusion model |

<a name="node-6"></a>

### ApplyTeaCachePatch

Workflow ID `ApplyTeaCachePatch` · Menu `patches/speed`

![ApplyTeaCachePatch · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `rel_l1_thresh` | `FLOAT` | 0.0 to 5.0 |
| Optional | `cache_device` | `COMBO` | Dropdown |
| Optional | `wan_coefficients` | `COMBO` | Dropdown |
| Output 1 | `model` | `MODEL` | Diffusion model |

<a name="node-7"></a>

### ApplyTeaCachePatchAdvanced

Workflow ID `ApplyTeaCachePatchAdvanced` · Menu `patches/speed`

![ApplyTeaCachePatchAdvanced · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `rel_l1_thresh` | `FLOAT` | 0.0 to 5.0 |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Optional | `cache_device` | `COMBO` | Dropdown |
| Optional | `wan_coefficients` | `COMBO` | Dropdown |
| Output 1 | `model` | `MODEL` | Diffusion model |

[Node index](nodes.md)
