# CrossTL translation matrix: OpenCL C to Mojo

Measured on commit [`99dedf7`](https://github.com/CrossGL/crosstl/commit/99dedf7132ebd1a0377189127f0e13bcf3a18b80) at 2026-12-23T19:59:30Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native OpenCL C probe whose feature Mojo has too straight to Mojo, and mojo checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 89.2 %: 206 supported, 20 refused, 5 wrong, 0 untested.

## Gaps

<details>
<summary>25 gaps: 20 refused, 5 wrong</summary>

Wrong, by cause:

- `cannot implicitly convert 'StaticTuple[Float32, Int(N)]' value to 'Pair'` (2): `constant-struct`, `struct-constructor`
- `use of unknown declaration 'ptr'` (2): `buffer-in-helper`, `shared-memory-in-helper`
- `cannot implicitly convert 'StaticTuple[Int32, Int(N)]' value to 'Pair'`: `zero-initializer`

Refused, by diagnostic:

- `project.translate.mojo-refused: MojoRefusal: Mojo dereference: operand of type ptr<f32> is not a pointer, and Mojo dereferences only a pointer, with p[]` (7): `buffer-element-argument`, `inout-argument-lvalues`, `inout-parameter`, `out-parameter-forwarding`, `pointer-arithmetic`, `pointer-local`, `void-return`
- `project.translate.mojo-lowering-unsupported: MojoLoweringRefused: Mojo cannot lower N construct: function: call to '<feature>', a built-in function of another shading language that Mojo does not define and the program does not declare (target mojo) [project.translate.mojo-lowering-unsupported]` (3): `atomic_load`, `atomic_store`, `nan`
- `project.translate.mojo-refused: MojoRefusal: Mojo dereference: operand of type ptr<i32> is not a pointer, and Mojo dereferences only a pointer, with p[]` (3): `conditional-side-effect`, `indexed-compound-assignment`, `loop-condition-call`
- `project.translate.mojo-refused: MojoRefusal: Mojo workgroup-shared scalar 'cell': only shared arrays have a Mojo spelling, a stack_allocation in AddressSpace.SHARED` (3): `atomic-add`, `atomic-compare-exchange`, `atomic-min-max`
- `project.translate.mojo-refused: MojoRefusal: Invalid aggregate target for Mojo codegen; declaration lt expects ivec2, got bvec2` (2): `integer-vector-comparison`, `vector-comparison`
- `project.translate.mojo-refused: MojoRefusal: Invalid aggregate target for Mojo codegen; declaration z expects ivec2, got bvec2`: `vector-conversion`
- `project.translate.mojo-refused: MojoRefusal: Mojo dereference: operand of type ptr<Pair> is not a pointer, and Mojo dereferences only a pointer, with p[]`: `aggregate-inout-parameter`

</details>
