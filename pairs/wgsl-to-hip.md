# CrossTL translation matrix: WGSL to HIP

Measured on commit [`99dedf7`](https://github.com/CrossGL/crosstl/commit/99dedf7132ebd1a0377189127f0e13bcf3a18b80) at 2026-12-23T19:59:30Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native WGSL probe whose feature HIP has too straight to HIP, and hipcc checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 94.8 %: 220 supported, 12 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>12 gaps: 12 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.array-constructor-unsupported: ArrayConstructorUnsupportedError: array constructor 'float[N]' is assigned to an array; the target builds arrays only in declarations and aggregate initializers, so the value cannot be built where the source builds it (target hip) [project.translate.array-constructor-unsupported]` (3): `barrier-in-loop`, `shared-memory`, `shared-memory-in-helper`
- `project.translate.hip-lowering-unsupported: HipLoweringRefused: HIP cannot lower N constructs: function: call to 'atomicLoad', a built-in function of another shading language that HIP does not define and the program does not declare; function: call to 'atomicStore', a built-in function of another shading language that HIP does not define and the program does not` (3): `atomic-add`, `atomic-exchange`, `atomic-min-max`
- `project.translate.wgsl-import-unsupported: WgslImportError: WGSL input: <feature> is not supported (WGSL line N) (target cgl) [project.translate.wgsl-import-unsupported]` (2): `frexp`, `modf`
- `project.translate.array-constructor-unsupported: ArrayConstructorUnsupportedError: array constructor 'Pair[N]' is assigned to an array; the target builds arrays only in declarations and aggregate initializers, so the value cannot be built where the source builds it (target hip) [project.translate.array-constructor-unsupported]`: `shared-struct-array`
- `project.translate.array-constructor-unsupported: ArrayConstructorUnsupportedError: array constructor 'float[N][N]' is assigned to an array; the target builds arrays only in declarations and aggregate initializers, so the value cannot be built where the source builds it (target hip) [project.translate.array-constructor-unsupported]`: `shared-2d-array`
- `project.translate.array-constructor-unsupported: ArrayConstructorUnsupportedError: array constructor 'vec4[N]' is assigned to an array; the target builds arrays only in declarations and aggregate initializers, so the value cannot be built where the source builds it (target hip) [project.translate.array-constructor-unsupported]`: `shared-vector-array`
- `project.translate.wgsl-import-unsupported: WgslImportError: WGSL input: atomicCompareExchangeWeak is not supported (WGSL line N) (target cgl) [project.translate.wgsl-import-unsupported]`: `atomic-compare-exchange`

</details>
