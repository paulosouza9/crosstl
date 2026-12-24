# CrossTL translation matrix: CUDA to WGSL

Measured on commit [`99dedf7`](https://github.com/CrossGL/crosstl/commit/99dedf7132ebd1a0377189127f0e13bcf3a18b80) at 2026-12-23T19:59:30Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native CUDA probe whose feature WGSL has too straight to WGSL, and naga checked the result. The compute probes of its language constructs also ran on a runtime, compared with WGSL's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 94.4 %: 221 supported, 13 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>13 gaps: 13 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.wgsl-refused: WGSLRefusal: WGSL target requires storage image resource img to declare a representable image format such as layout(rgba8) or @rgba8` (7): `integer-storage-image`, `read-write-image`, `storage-image`, `storage-image-1d`, `storage-image-3d`, `storage-image-array`, `unorm-storage-image`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support <feature> inside helper function builtin_value; keep it directly in compute entry points` (4): `local-invocation-index-in-helper`, `num-subgroups-in-helper`, `subgroup-id-in-helper`, `subgroup-invocation-id-in-helper`
- `project.translate.wgsl-pointer-type-unsupported: WGSLPointerTypeUnsupportedError: WGSL target cannot represent CrossGL pointer type 'ptr<f32>': the spelling carries no address space, and WGSL pointers must name one (ptr<address-space, T>) (target wgsl) [project.translate.wgsl-pointer-type-unsupported]`: `pointer-local`
- `project.translate.wgsl-pointer-type-unsupported: WGSLPointerTypeUnsupportedError: WGSL target cannot represent CrossGL pointer type 'ptr<i32>': the spelling carries no address space, and WGSL pointers must name one (ptr<address-space, T>) (target wgsl) [project.translate.wgsl-pointer-type-unsupported]`: `buffer-in-helper`

</details>
