# Patches ll · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<a name="group-1"></a>

### patches/dit

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [DitForwardOverrider](ports-01.md#node-1) | `DitForwardOverrider` | 1 / 0 | `MODEL` |
| [FluxForwardOverrider](ports-01.md#node-2) | `FluxForwardOverrider` | 1 / 0 | `MODEL` |
| [VideoForwardOverrider](ports-01.md#node-3) | `VideoForwardOverrider` | 1 / 0 | `MODEL` |

<a name="group-2"></a>

### patches/speed

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [ApplyFirstBlockCachePatch](ports-01.md#node-4) | `ApplyFirstBlockCachePatch` | 2 / 0 | `MODEL` |
| [ApplyFirstBlockCachePatchAdvanced](ports-01.md#node-5) | `ApplyFirstBlockCachePatchAdvanced` | 4 / 0 | `MODEL` |
| [ApplyTeaCachePatch](ports-01.md#node-6) | `ApplyTeaCachePatch` | 2 / 2 | `MODEL` |
| [ApplyTeaCachePatchAdvanced](ports-01.md#node-7) | `ApplyTeaCachePatchAdvanced` | 4 / 2 | `MODEL` |
