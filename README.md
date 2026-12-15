# SceneDetect

简体中文 · [English](README.en.md)

## 简介

用 PySceneDetect 从视频或图像批次中寻找镜头切换点。

**主要功能**

- 支持视频文件和图像批次两种输入
- 可按秒数或帧数指定最短镜头长度
- 同时导出代表帧、镜头数量和场景 JSON

<details>
<summary>常用参数的可选值</summary>

- [PySceneDetect: Video → Scenes](#node-2) · `method`  
  `content` · `adaptive` · `threshold` · `hash` · `histogram`
- [PySceneDetect: Video → Scenes](#node-2) · `threshold_method`  
  `floor` · `ceiling`

</details>

<a name="catalog"></a>

[查看全部 2 个节点及接线图](#ports)

## 示例

<details>
<summary>检测转场并导出代表帧</summary>

选择转场检测方式后，调整灵敏度和最短镜头长度，减少闪光或短暂运动带来的误判。导出每个镜头的代表帧与列表，方便逐段检查。

相关节点　[PySceneDetect: Video → Scenes](#node-2)

![检测转场并导出代表帧](docs-cn/art/workflow.svg)

![PySceneDetect: Video → Scenes 接线图](docs-cn/art/node-002.svg)

</details>

<details>
<summary>仅按亮度检测镜头切换</summary>

对六帧纯色画面启用 `content` 模式和亮度检测，将阈值设为 `27`、最短镜头设为 `2` 帧。

示例节点　[PySceneDetect: Scenes → Images (Legacy VHS)](#node-1)

![仅按亮度检测镜头切换](docs-cn/art/node-001.svg)

</details>

<details>
<summary>用 Video Helper Suite 预览分镜</summary>

![用 Video Helper Suite 预览分镜](assets/2025-10-25-235141.png)

</details>

## ComfyUI 工作流

[仅按亮度检测镜头切换 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/087-detect-scenes.json)

预览图尺寸应为 `64 × 64` 像素。

[提取每个镜头的首帧 · JSON](workflow/pyscene_workflow.json) · [用 Video Helper Suite 预览分镜 · JSON](workflow/pyscene_workflow_legacy_vhs.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-scenedetect-offline@1.3.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `PySceneDetect: Video → Scenes`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>PySceneDetect: Scenes → Images (Legacy VHS)</summary>

工作流标识 `PySceneDetectToImages`　·　菜单 `Video/PySceneDetect`

![PySceneDetect: Scenes → Images (Legacy VHS) · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `video_info` | `VHS_VIDEOINFO` | — |
| 必填 | `method` | `COMBO` | `content` / `adaptive` / `threshold` / `hash` / `histogram` |
| 必填 | `threshold` | `FLOAT` | 0.0 ～ 1000.0 |
| 必填 | `min_scene_len_sec` | `FLOAT` | 浮点数 |
| 必填 | `min_scene_len_frames` | `INT` | 整数 |
| 必填 | `luma_only` | `BOOLEAN` | 布尔值 |
| 可选 | `representative` | `COMBO` | 下拉选项 |
| 可选 | `max_width` | `INT` | 整数 |
| 可选 | `max_height` | `INT` | 整数 |
| 可选 | `limit_scenes` | `INT` | 整数 |
| 可选 | `write_thumbs` | `BOOLEAN` | 布尔值 |
| 可选 | `thumbs_dir` | `STRING` | 文本 |
| 可选 | `hash_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `hist_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `downscale` | `INT` | 整数 |
| 可选 | `detector_settings` | `COMBO` | 下拉选项 |
| 可选 | `adaptive_threshold` | `FLOAT` | 浮点数 |
| 可选 | `window_width` | `INT` | 整数 |
| 可选 | `min_content_val` | `FLOAT` | 浮点数 |
| 可选 | `delta_hue` | `FLOAT` | 浮点数 |
| 可选 | `delta_sat` | `FLOAT` | 浮点数 |
| 可选 | `delta_lum` | `FLOAT` | 浮点数 |
| 可选 | `delta_edges` | `FLOAT` | 浮点数 |
| 可选 | `kernel_size` | `INT` | 整数 |
| 可选 | `fade_bias` | `FLOAT` | -1.0 ～ 1.0 |
| 可选 | `add_final_scene` | `BOOLEAN` | 布尔值 |
| 可选 | `threshold_method` | `COMBO` | 下拉选项 |
| 输出 1 | `images` | `IMAGE` | 图像批次 |
| 输出 2 | `scenes_json` | `STRING` | 文本 |
| 输出 3 | `scene_count` | `INT` | 整数 |

</details>

<a name="node-2"></a>

<details>
<summary>PySceneDetect: Video → Scenes</summary>

工作流标识 `PySceneDetectVideo`　·　菜单 `Video/PySceneDetect`

![PySceneDetect: Video → Scenes · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `video` | `VIDEO` | 视频 |
| 必填 | `method` | `COMBO` | `content` / `adaptive` / `threshold` / `hash` / `histogram` |
| 必填 | `threshold` | `FLOAT` | 0.0 ～ 1000.0 |
| 必填 | `min_scene_len_sec` | `FLOAT` | 浮点数 |
| 必填 | `min_scene_len_frames` | `INT` | 整数 |
| 必填 | `luma_only` | `BOOLEAN` | 布尔值 |
| 可选 | `representative` | `COMBO` | 下拉选项 |
| 可选 | `max_width` | `INT` | 整数 |
| 可选 | `max_height` | `INT` | 整数 |
| 可选 | `limit_scenes` | `INT` | 整数 |
| 可选 | `write_thumbs` | `BOOLEAN` | 布尔值 |
| 可选 | `thumbs_dir` | `STRING` | 文本 |
| 可选 | `hash_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `hist_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `downscale` | `INT` | 整数 |
| 可选 | `detector_settings` | `COMBO` | 下拉选项 |
| 可选 | `adaptive_threshold` | `FLOAT` | 浮点数 |
| 可选 | `window_width` | `INT` | 整数 |
| 可选 | `min_content_val` | `FLOAT` | 浮点数 |
| 可选 | `delta_hue` | `FLOAT` | 浮点数 |
| 可选 | `delta_sat` | `FLOAT` | 浮点数 |
| 可选 | `delta_lum` | `FLOAT` | 浮点数 |
| 可选 | `delta_edges` | `FLOAT` | 浮点数 |
| 可选 | `kernel_size` | `INT` | 整数 |
| 可选 | `fade_bias` | `FLOAT` | -1.0 ～ 1.0 |
| 可选 | `add_final_scene` | `BOOLEAN` | 布尔值 |
| 可选 | `threshold_method` | `COMBO` | 下拉选项 |
| 可选 | `backend` | `COMBO` | 下拉选项 |
| 输出 1 | `images` | `IMAGE` | 图像批次 |
| 输出 2 | `scenes_json` | `STRING` | 文本 |
| 输出 3 | `scene_count` | `INT` | 整数 |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-scenedetect-offline

Offline-ready, memory-guarded repackaging of [Comfyui-SceneDetect](https://github.com/hndrr/Comfyui-SceneDetect.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`2` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
