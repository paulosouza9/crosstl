# CrossTL translation matrix: Metal to CUDA

Measured on commit [`99dedf7`](https://github.com/CrossGL/crosstl/commit/99dedf7132ebd1a0377189127f0e13bcf3a18b80) at 2026-12-23T19:59:30Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature CUDA has too straight to CUDA, and nvcc checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.6 %: 287 supported, 4 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>4 gaps: 4 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.cuda-lowering-unsupported: CudaLoweringRefused: CUDA cannot lower N constructs: function: call to 'atomicLoad', a built-in function of another shading language that CUDA does not define and the program does not declare; function: call to 'atomicStore', a built-in function of another shading language that CUDA does not define and the program does` (4): `atomic-add`, `atomic-compare-exchange`, `atomic-exchange`, `atomic-min-max`

</details>
