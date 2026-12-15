# Patches ll

简体中文 · [English](README.en.md)

## 简介

在模型前向计算中接入 First Block Cache 或 TeaCache。

**主要功能**

- 可选择 First Block Cache 或 TeaCache
- 首块缓存可按残差变化阈值决定是否复用结果
- 两种缓存均提供基础与高级设置节点

<a name="catalog"></a>

[查看全部 7 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>测量首块缓存的采样耗时</summary>

相关节点　[ApplyFirstBlockCachePatch](docs-cn/ports-01.md#node-4)

![测量首块缓存的采样耗时](docs-cn/art/workflow.svg)

![ApplyFirstBlockCachePatch 接线图](docs-cn/art/node-004.svg)

</details>

<details>
<summary>对比 FLUX 启用 TeaCache 前后的画面</summary>

![对比 FLUX 启用 TeaCache 前后的画面](example/workflow_base.png)

</details>

<details>
<summary>为 LTX-Video 配置推理缓存</summary>

![为 LTX-Video 配置推理缓存](example/workflow_ltxvideo.png)

</details>

## ComfyUI 工作流

在画布上添加 [ApplyFirstBlockCachePatch](docs-cn/ports-01.md#node-4)。

固定提示词、种子和采样参数，先记录原始耗时。接入首块缓存或其他缓存策略后重新采样，对照耗时并检查画面细节的变化。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-patches-ll-offline@1.1.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `ApplyFirstBlockCachePatch`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-patches-ll-offline

Offline-ready, memory-guarded repackaging of [ComfyUI_Patches_ll](https://github.com/lldacing/ComfyUI_Patches_ll) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
