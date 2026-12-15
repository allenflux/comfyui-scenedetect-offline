# SceneDetect

[简体中文](README.md) · English

## About

Detect shot boundaries in videos or frame batches with PySceneDetect. Export representative frames and a JSON scene list for downstream processing.

**Features**

- Detect cuts in video files or image batches
- Set minimum shot length in seconds or frames
- Export representative frames, shot count, and scene JSON

<details>
<summary>Supported options for common parameters</summary>

- [PySceneDetect: Video → Scenes](#node-2) · `method`  
  `content` · `adaptive` · `threshold` · `hash` · `histogram`
- [PySceneDetect: Video → Scenes](#node-2) · `threshold_method`  
  `floor` · `ceiling`

</details>

<a name="catalog"></a>

[Browse all 2 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Detect shot boundaries and export keyframes</summary>

1. Load the source video.
2. Choose a transition detector.
3. Set threshold and minimum shot length.
4. Export representative frames and the shot list.

Nodes · [PySceneDetect: Video → Scenes](#node-2)

![Detect shot boundaries and export keyframes (Chinese diagram)](docs-cn/art/workflow.svg)

![PySceneDetect: Video → Scenes wiring diagram](docs-cn/art/node-002.svg)

</details>

<details>
<summary>Detect cuts using luminance</summary>

Run luminance-only `content` detection on six solid frames with threshold `27` and a minimum shot length of `2` frames.

Example node · [PySceneDetect: Scenes → Images (Legacy VHS)](#node-1)

![Detect cuts using luminance](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Preview detected shots with Video Helper Suite</summary>

![Preview detected shots with Video Helper Suite](assets/2025-10-25-235141.png)

</details>

## ComfyUI workflow

[Detect cuts using luminance · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/087-detect-scenes.json)

The preview should measure `64 × 64` pixels.

[Extract the first frame of each shot · JSON](workflow/pyscene_workflow.json) · [Preview detected shots with Video Helper Suite · JSON](workflow/pyscene_workflow_legacy_vhs.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-scenedetect-offline@1.3.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `PySceneDetect: Video → Scenes`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>PySceneDetect: Scenes → Images (Legacy VHS)</summary>

Workflow ID `PySceneDetectToImages` · Menu `Video/PySceneDetect`

![PySceneDetect: Scenes → Images (Legacy VHS) · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `video_info` | `VHS_VIDEOINFO` | — |
| Required | `method` | `COMBO` | `content` / `adaptive` / `threshold` / `hash` / `histogram` |
| Required | `threshold` | `FLOAT` | 0.0 to 1000.0 |
| Required | `min_scene_len_sec` | `FLOAT` | Float |
| Required | `min_scene_len_frames` | `INT` | Integer |
| Required | `luma_only` | `BOOLEAN` | Boolean |
| Optional | `representative` | `COMBO` | Dropdown |
| Optional | `max_width` | `INT` | Integer |
| Optional | `max_height` | `INT` | Integer |
| Optional | `limit_scenes` | `INT` | Integer |
| Optional | `write_thumbs` | `BOOLEAN` | Boolean |
| Optional | `thumbs_dir` | `STRING` | Text |
| Optional | `hash_threshold` | `FLOAT` | 0.0 to 1.0 |
| Optional | `hist_threshold` | `FLOAT` | 0.0 to 1.0 |
| Optional | `downscale` | `INT` | Integer |
| Optional | `detector_settings` | `COMBO` | Dropdown |
| Optional | `adaptive_threshold` | `FLOAT` | Float |
| Optional | `window_width` | `INT` | Integer |
| Optional | `min_content_val` | `FLOAT` | Float |
| Optional | `delta_hue` | `FLOAT` | Float |
| Optional | `delta_sat` | `FLOAT` | Float |
| Optional | `delta_lum` | `FLOAT` | Float |
| Optional | `delta_edges` | `FLOAT` | Float |
| Optional | `kernel_size` | `INT` | Integer |
| Optional | `fade_bias` | `FLOAT` | -1.0 to 1.0 |
| Optional | `add_final_scene` | `BOOLEAN` | Boolean |
| Optional | `threshold_method` | `COMBO` | Dropdown |
| Output 1 | `images` | `IMAGE` | Image batch |
| Output 2 | `scenes_json` | `STRING` | Text |
| Output 3 | `scene_count` | `INT` | Integer |

</details>

<a name="node-2"></a>

<details>
<summary>PySceneDetect: Video → Scenes</summary>

Workflow ID `PySceneDetectVideo` · Menu `Video/PySceneDetect`

![PySceneDetect: Video → Scenes · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `video` | `VIDEO` | Video |
| Required | `method` | `COMBO` | `content` / `adaptive` / `threshold` / `hash` / `histogram` |
| Required | `threshold` | `FLOAT` | 0.0 to 1000.0 |
| Required | `min_scene_len_sec` | `FLOAT` | Float |
| Required | `min_scene_len_frames` | `INT` | Integer |
| Required | `luma_only` | `BOOLEAN` | Boolean |
| Optional | `representative` | `COMBO` | Dropdown |
| Optional | `max_width` | `INT` | Integer |
| Optional | `max_height` | `INT` | Integer |
| Optional | `limit_scenes` | `INT` | Integer |
| Optional | `write_thumbs` | `BOOLEAN` | Boolean |
| Optional | `thumbs_dir` | `STRING` | Text |
| Optional | `hash_threshold` | `FLOAT` | 0.0 to 1.0 |
| Optional | `hist_threshold` | `FLOAT` | 0.0 to 1.0 |
| Optional | `downscale` | `INT` | Integer |
| Optional | `detector_settings` | `COMBO` | Dropdown |
| Optional | `adaptive_threshold` | `FLOAT` | Float |
| Optional | `window_width` | `INT` | Integer |
| Optional | `min_content_val` | `FLOAT` | Float |
| Optional | `delta_hue` | `FLOAT` | Float |
| Optional | `delta_sat` | `FLOAT` | Float |
| Optional | `delta_lum` | `FLOAT` | Float |
| Optional | `delta_edges` | `FLOAT` | Float |
| Optional | `kernel_size` | `INT` | Integer |
| Optional | `fade_bias` | `FLOAT` | -1.0 to 1.0 |
| Optional | `add_final_scene` | `BOOLEAN` | Boolean |
| Optional | `threshold_method` | `COMBO` | Dropdown |
| Optional | `backend` | `COMBO` | Dropdown |
| Output 1 | `images` | `IMAGE` | Image batch |
| Output 2 | `scenes_json` | `STRING` | Text |
| Output 3 | `scene_count` | `INT` | Integer |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
