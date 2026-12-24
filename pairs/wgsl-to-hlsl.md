# CrossTL translation matrix: WGSL to HLSL

Measured on commit [`99dedf7`](https://github.com/CrossGL/crosstl/commit/99dedf7132ebd1a0377189127f0e13bcf3a18b80) at 2026-12-23T19:59:30Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native WGSL probe whose feature HLSL has too straight to HLSL, and dxc checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.6 %: 355 supported, 3 refused, 2 wrong, 1 untested.

## Gaps

<details>
<summary>5 gaps: 3 refused, 2 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe as SPIR-V from naga and dxc, the translation computes different results from the native probe`: `uniform-std140-vector`
- `the translation loses Decoration.DescriptorSet`: `descriptor-set`

Refused, by diagnostic:

- `project.translate.wgsl-import-unsupported: WgslImportError: WGSL input: <feature> is not supported (WGSL line N) (target cgl) [project.translate.wgsl-import-unsupported]` (2): `frexp`, `modf`
- `project.translate.wgsl-import-unsupported: WgslImportError: WGSL input: atomicCompareExchangeWeak is not supported (WGSL line N) (target cgl) [project.translate.wgsl-import-unsupported]`: `atomic-compare-exchange`

</details>

<details>
<summary>1 untested: function 1</summary>

- `untested in the wgsl input row: the probe itself is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroupElect`

</details>
