<!-- Written from coverage.json by tools/coverage/docs.py when the Coverage workflow publishes. Do not edit. -->

# WGSL

Measured on commit [`5457034`](https://github.com/CrossGL/crosstl/commit/54570342da77e68e535536ebc41ee7459acfb9e6) at 2026-12-24T01:35:00Z (CrossTL 3.9.1) by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). The Coverage workflow writes this page from `coverage.json` each time it publishes; [COVERAGE.md](../COVERAGE.md) defines each outcome. Score = supported / (supported + refused + wrong).

The [backend guide](https://github.com/CrossGL/crosstl/blob/main/docs/source/backends/wgsl.rst) describes how CrossTL translates WGSL.

| Direction | Score | Supported | Refused | Wrong | Untested | Executed | Reference tool |
|---|---:|---:|---:|---:|---:|---|---|
| output | 98.8 % | 412 | 4 | 1 | 1 | 368 on vulkan-lavapipe | naga (30.0.1) |
| input | 100.0 % | 417 | 0 | 0 | 1 | 375 on vulkan-lavapipe | naga (30.0.1) |

## Feature lists

- [Tint's WGSL built-in function definitions](https://github.com/google/dawn/blob/ff7c6960f62d4249f967a78448918eec21705a86/src/tint/lang/wgsl/wgsl.def), pinned at `ff7c6960f62d`

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones.

| Category | output | input |
|---|---:|---:|
| compute | 30/34 | 34/34 |
| control-flow | 56/56 | 56/56 |
| function | 145/145 | 145/145 |
| graphics | 16/16 | 16/16 |
| operator | 48/48 | 48/48 |
| resource | 58/59 | 59/59 |
| stage | 3/3 | 3/3 |
| type | 56/56 | 56/56 |

## Translation pairs

The cells of the translation matrix that translate WGSL straight to another language or another language straight to it, measured on commit [`99dedf7`](https://github.com/CrossGL/crosstl/commit/99dedf7132ebd1a0377189127f0e13bcf3a18b80) at 2026-12-23T19:59:30Z. Each cell measures the features of the source's input row that the target has too, and its page lists the gaps.

| Source | Target | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| WGSL | CUDA | [94.8 %](../pairs/wgsl-to-cuda.md) | 217 | 12 | 0 | 0 | compile-only |
| WGSL | GLSL ES | [97.8 %](../pairs/wgsl-to-gles.md) | 359 | 8 | 0 | 2 | compile-only |
| WGSL | GLSL | [97.9 %](../pairs/wgsl-to-glsl.md) | 369 | 8 | 0 | 1 | yes |
| WGSL | HIP | [94.8 %](../pairs/wgsl-to-hip.md) | 220 | 12 | 0 | 0 | compile-only |
| WGSL | HLSL | [98.6 %](../pairs/wgsl-to-hlsl.md) | 355 | 3 | 2 | 1 | yes |
| WGSL | Metal | [99.2 %](../pairs/wgsl-to-metal.md) | 356 | 3 | 0 | 1 | compile-only |
| WGSL | Mojo | [87.4 %](../pairs/wgsl-to-mojo.md) | 202 | 24 | 5 | 0 | compile-only |
| WGSL | Rust | [79.1 %](../pairs/wgsl-to-rust.md) | 283 | 10 | 65 | 1 | yes |
| WGSL | Slang | [96.5 %](../pairs/wgsl-to-slang.md) | 360 | 8 | 5 | 1 | yes |
| WGSL | SPIR-V | [98.7 %](../pairs/wgsl-to-spirv.md) | 373 | 5 | 0 | 1 | yes |
| WGSL | WebGL | [100.0 %](../pairs/wgsl-to-webgl.md) | 15 | 0 | 0 | 0 | compile-only |
| CUDA | WGSL | [94.4 %](../pairs/cuda-to-wgsl.md) | 221 | 13 | 0 | 0 | yes |
| GLSL ES | WGSL | [98.9 %](../pairs/gles-to-wgsl.md) | 363 | 4 | 0 | 2 | compile-only |
| GLSL | WGSL | [97.9 %](../pairs/glsl-to-wgsl.md) | 371 | 5 | 3 | 1 | yes |
| HIP | WGSL | [94.1 %](../pairs/hip-to-wgsl.md) | 222 | 14 | 0 | 0 | yes |
| HLSL | WGSL | [88.0 %](../pairs/hlsl-to-wgsl.md) | 405 | 55 | 0 | 1 | yes |
| Metal | WGSL | [92.7 %](../pairs/metal-to-wgsl.md) | 341 | 25 | 2 | 1 | yes |
| Mojo | WGSL | [61.2 %](../pairs/mojo-to-wgsl.md) | 142 | 83 | 7 | 0 | yes |
| OpenCL C | WGSL | [84.2 %](../pairs/opencl-to-wgsl.md) | 203 | 33 | 5 | 0 | yes |
| Rust | WGSL | [77.5 %](../pairs/rust-to-wgsl.md) | 299 | 63 | 24 | 1 | yes |
| Slang | WGSL | [87.6 %](../pairs/slang-to-wgsl.md) | 340 | 16 | 32 | 1 | yes |
| SPIR-V | WGSL | [99.5 %](../pairs/spirv-to-wgsl.md) | 375 | 2 | 0 | 1 | yes |
| WebGL | WGSL | [100.0 %](../pairs/webgl-to-wgsl.md) | 257 | 0 | 0 | 0 | compile-only |

## Gaps

A diagnostic drops its line numbers and writes the probe's own variables as `<probe>`, and one that several features share writes each feature's name as `<feature>`.

### Output

Wrong, by cause ([open bug issues](https://github.com/CrossGL/crosstl/issues?q=is:issue%20is:open%20label:coverage%20label:bug%20label:backend:wgsl%20label:direction:output)):

- `on vulkan-lavapipe as SPIR-V from naga, the translation computes different results from the native probe`: `texture-1d`

Refused, by diagnostic:

- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support direct builtin identifier(s) in helper function builtin_value: <feature>; pass builtin values through entry-point parameters instead` (4): `num-subgroups-in-helper`, `subgroup-id-in-helper`, `subgroup-invocation-id-in-helper`, `subgroup-size-in-helper`

Untested, by reason:

- `the probe itself is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroupElect`

### Input

Untested, by reason:

- `the probe itself is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroupElect`
