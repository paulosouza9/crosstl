# CrossTL translation matrix: WGSL to Rust

Measured on commit [`99dedf7`](https://github.com/CrossGL/crosstl/commit/99dedf7132ebd1a0377189127f0e13bcf3a18b80) at 2026-12-23T19:59:30Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native WGSL probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 79.1 %: 283 supported, 10 refused, 65 wrong, 1 untested.

## Gaps

<details>
<summary>75 gaps: 10 refused, 65 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe as SPIR-V from naga and rust-gpu, the translation computes different results from the native probe` (60): `abs`, `acos`, `acosh`, `asin`, `asinh`, `atan`, `atan2`, `atanh`, `ceil`, `clamp`, `cos`, `cosh`, `cross`, `exp`, `exp2`, `floor`, `fma`, `fract`, `integer-literal-limits`, `log`, `log2`, `max`, `min`, `mix`, `normalize`, `pow`, `quadBroadcast`, `quadSwapX`, `reflect`, `refract`, `saturate`, `signed-division`, `signed-shift`, `sin`, `sinh`, `sqrt`, `step`, `subgroupAdd`, `subgroupAnd`, `subgroupBroadcast`, `subgroupBroadcastFirst`, `subgroupExclusiveAdd`, `subgroupExclusiveMul`, `subgroupInclusiveAdd`, `subgroupInclusiveMul`, `subgroupMax`, `subgroupMin`, `subgroupMul`, `subgroupOr`, `subgroupShuffle`, `subgroupShuffleDown`, `subgroupShuffleUp`, `subgroupShuffleXor`, `subgroupXor`, `tan`, `tanh`, `trunc`, `uniform-integer`, `uniform-integer-vector`, `vector-shift`
- `error[E0384]: cannot assign to immutable argument '<probe>'` (5): `barrier-in-loop`, `shared-memory`, `shared-memory-in-helper`, `shared-struct-array`, `shared-vector-array`

Refused, by diagnostic:

- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'float[N][N]' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]` (2): `array-of-arrays`, `shared-2d-array`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'atomicSub' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `atomicSub`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: storage buffer '<probe>': its Aligned elements have the std430 array stride N, rust-gpu lays them out with stride N (target rust) [project.translate.rust-lowering-unsupported]`: `struct-buffer-metal-vector`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: uniform 'params': 'Params.b' is at std140 offset N, rust-gpu lays it out at offset N (target rust) [project.translate.rust-lowering-unsupported]`: `uniform-std140-vector`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: uniform 'params': 'Params.m column N' is at std140 offset N, rust-gpu lays it out at offset N (target rust) [project.translate.rust-lowering-unsupported]`: `uniform-matrix3`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: stage: built-in gl_SampleMaskIn is not a rust-gpu fragment input (target rust) [project.translate.rust-lowering-unsupported]`: `sample-mask-input`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: stage: built-in gl_SampleMask is not a rust-gpu fragment output (target rust) [project.translate.rust-lowering-unsupported]`: `sample-mask`
- `project.translate.rust-refused: RustRefusal: type: glam has no 2x3 matrix of f32 (Mat2x3<f32>); rust-gpu shaders have square f32 and f64 matrices`: `matrix-resize`
- `project.translate.wgsl-import-unsupported: WgslImportError: WGSL input: atomicCompareExchangeWeak is not supported (WGSL line N) (target cgl) [project.translate.wgsl-import-unsupported]`: `atomic-compare-exchange`

</details>

<details>
<summary>1 untested: function 1</summary>

- `untested in the wgsl input row: the probe itself is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroupElect`

</details>
