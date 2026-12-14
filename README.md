# Comfyui SceneDetect

用 PySceneDetect 从视频或图像批次中寻找镜头切换点。调节检测阈值和最短镜头长度，输出代表帧、场景总数及可供分段处理的 JSON。

[节点索引](#catalog)　·　[示例工作流 ↗](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/087-detect-scenes.json)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["载入待拆分视频"] --> B["选择转场检测方式"] --> C["调整阈值与最短镜头长度"] --> D["导出代表帧和镜头列表"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.3.4**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-scenedetect-offline@1.3.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **PySceneDetect: Scenes → Images (Legacy VHS)**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [PySceneDetect: Scenes → Images (Legacy VHS)](#node-1) | `PySceneDetectToImages` | 7 / 21 | `IMAGE` · `STRING` · `INT` |
| [PySceneDetect: Video → Scenes](#node-2) | `PySceneDetectVideo` | 6 / 22 | `IMAGE` · `STRING` · `INT` |

<a name="node-1"></a>

### PySceneDetect: Scenes → Images (Legacy VHS)

工作流标识 `PySceneDetectToImages`　·　菜单 `Video/PySceneDetect`

```mermaid
flowchart LR
    N["PySceneDetect  Scenes   Images (Legacy VHS)"]
    A["image · IMAGE<br/>video_info · VHS_VIDEOINFO<br/>method · COMBO<br/>threshold · FLOAT<br/>另有 3 项"] -->|必填| N
    B["representative · COMBO<br/>max_width · INT<br/>max_height · INT<br/>limit_scenes · INT<br/>另有 17 项"] -->|可选| N
    N -->|输出| Z["images · IMAGE<br/>scenes_json · STRING<br/>scene_count · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

<a name="node-2"></a>

### PySceneDetect: Video → Scenes

工作流标识 `PySceneDetectVideo`　·　菜单 `Video/PySceneDetect`

```mermaid
flowchart LR
    N["PySceneDetect  Video   Scenes"]
    A["video · VIDEO<br/>method · COMBO<br/>threshold · FLOAT<br/>min_scene_len_sec · FLOAT<br/>另有 2 项"] -->|必填| N
    B["representative · COMBO<br/>max_width · INT<br/>max_height · INT<br/>limit_scenes · INT<br/>另有 18 项"] -->|可选| N
    N -->|输出| Z["images · IMAGE<br/>scenes_json · STRING<br/>scene_count · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

<a name="original"></a>

## 原版说明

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
