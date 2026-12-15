# Patches ll

[简体中文](README.md) · English

## About

Apply First Block Cache or TeaCache during model inference and compare sampling time and image detail with a fixed prompt and seed.

**Features**

- Choose First Block Cache or TeaCache
- Control first-block reuse with a residual difference threshold
- Use basic or advanced controls for either cache

<a name="catalog"></a>

[Browse all 7 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Benchmark sampling with First Block Cache</summary>

Nodes · [ApplyFirstBlockCachePatch](docs-en/ports-01.md#node-4)

![Benchmark sampling with First Block Cache (Chinese diagram)](docs-cn/art/workflow.svg)

![ApplyFirstBlockCachePatch wiring diagram](docs-cn/art/node-004.svg)

</details>

<details>
<summary>Compare FLUX outputs with and without TeaCache</summary>

![Compare FLUX outputs with and without TeaCache](example/workflow_base.png)

</details>

<details>
<summary>Configure inference caching for LTX-Video</summary>

![Configure inference caching for LTX-Video](example/workflow_ltxvideo.png)

</details>

## ComfyUI workflow

Start with [ApplyFirstBlockCachePatch](docs-en/ports-01.md#node-4).

1. Fix the prompt and seed.
2. Record baseline sampling time.
3. Resample with First Block Cache.
4. Compare speed and image detail.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-patches-ll-offline@1.1.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `ApplyFirstBlockCachePatch`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
