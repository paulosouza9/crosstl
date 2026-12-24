# CrossTL translation matrix: Metal to HLSL

Measured on commit [`99dedf7`](https://github.com/CrossGL/crosstl/commit/99dedf7132ebd1a0377189127f0e13bcf3a18b80) at 2026-12-23T19:59:30Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature HLSL has too straight to HLSL, and dxc checked the result. The compute probes of its language constructs also ran on a runtime, compared with HLSL's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.5 %: 397 supported, 1 refused, 1 wrong, 0 untested.

## Gaps

<details>
<summary>2 gaps: 1 refused, 1 wrong</summary>

Wrong, by cause:

- `object 'Texture2D' is not allowed in builtin template parameters`: `unsized-array-of-textures`

Refused, by diagnostic:

- `project.translate.directx-refused: DirectXRefusal: DirectX atomicCompareExchangeWeak requires writable buffer or groupshared storage`: `atomic-compare-exchange`

</details>
