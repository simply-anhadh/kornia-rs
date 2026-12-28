## What does this pull request do?

Without the `fma` target feature, `f32::mul_add` calls the C library's `fmaf`. On x86 the mingw-w64 `fmaf` that `windows-gnu` links does not fuse, so the ORB blur, SIFT, the bilateral filter and CLAHE gave different bits there than their FMA kernels, their stored references and the CUDA path (#1969).

This adds the one helper @edgarriba described: a crate-private `fused::mul_add`, which is `libm::fmaf` on x86 and x86_64 Windows with `target_env = "gnu"` and no `fma` feature, and `f32::mul_add` everywhere else. `libm` is a dependency only on that target, and a dev-dependency for the test. Bicubic, Lanczos and `kornia-3d` are unchanged.

For the trap in the review: scalar code that the `avx2,fma` kernels also inline is generic over a `fused::MulAdd` type. That covers the ORB row and column passes, the SIFT orientation and descriptor bodies, `hal::magnitude` and `hal::atan2_deg`, and the scale-space row and column tails. The kernels pass `Native`, the hardware instruction, and the paths that run without them pass `Exact`, the helper. Code that is never inside such a kernel calls the helper directly. On `windows-gnu` x86 `Native` is `_mm_fmadd_ss`: `f32::mul_add` would be the instruction there once optimised, but in a debug build it is still a call to the mingw `fmaf`, even inside an `fma` kernel. On every other target `Native` and `Exact` are both `f32::mul_add`.

Changelog: `changelog.d/+windows-gnu-fma.fixed.md`, which I'll rename to this PR's number. The new `libm` dependency on `windows-gnu` is the one @edgarriba asked for in #1969 ("use `libm::fmaf` instead of writing one ... Declare it only for the windows-gnu target").

## Related issue

Part of #1969: the `mul_add` part. The test references are in a separate pull request, and the `warp/affine.rs` rounding moved to #1808.

## What did you check?

- `fused::tests::mul_add_matches_libm_fmaf`: the helper equals `libm::fmaf` bit for bit on every platform, on the #1969 example (`-210.10194`), edge cases and 100,000 pixel-sized inputs. `native_matches_libm_fmaf_inside_an_fma_function` checks `Native` the way the kernels use it, inside a `#[target_feature(enable = "fma")]` function, against `libm::fmaf` on 100,000 inputs (x86 only, skipped without FMA).
- `cargo test -p kornia-imgproc --lib --tests` on Linux x86_64: 712 passed, 1 ignored, and all integration tests pass. `cargo clippy -p kornia-imgproc --all-targets -- -D warnings` is clean on Linux, and `--lib --target x86_64-pc-windows-gnu` is clean too.
- Release build for `x86_64-pc-windows-gnu` (rustc 1.100.1, mingw-w64 11.0.1, LTO off so the object can be read). On `main`, the ORB blur, SIFT (`descriptor::nrm2`, `detect::refine`, `hal::exp`, `hal::mag_ang_batch`, `scalespace::blur_row`, the orientation pipeline), `bilateral::build_tables` and `clahe` call libmingwex's `fmaf`. With this change only `bicubic_sample` and `lanczos_sample` do, as asked. The `avx2,fma` kernels call no `fmaf` and keep their `vfmadd` instructions (for example 20 in `assign_orientations_avx2` and 49 in the ORB row pass closure).
- Debug build for `x86_64-pc-windows-gnu` (the #1969 command, no `--release`): the AVX2 kernels' scalar tails call `_mm_fmadd_ss`, not `fmaf`, and the `Exact` paths call `libm::fmaf`. A first version used plain `f32::mul_add` for `Native`, and a review run under Wine found four SIFT tests (`x8_matches_scalar_bitwise`, `avx2_matches_scalar_end_to_end` and both `scalespace` tests) still failing in debug, though not with `--release`.
- Nothing ran on real Windows here. Running the seven unit tests and `bilateral_device_equals_host_byte_exact` from the report on Windows would confirm it, @Nischal-S143.

**Linux code.** I compared the disassembly of the release `kornia-imgproc` object on `main` (b345e3b) and here, x86_64 Linux, LTO off. 1,984 of 1,985 functions are instruction for instruction the same. The other one, `assign_orientations_avx2`, has 1,650 instructions on both, with a few independent vector adds of the orientation smoothing scheduled in a different order. Its bits are unchanged: the SIFT tests that compare with OpenCV and the AVX2 path with the scalar one pass.

`descriptor::nrm2` and `hal::exp` stay out of line, as on `main`. Inside the AVX2 descriptor and the AVX2 `exp_batch` tail they call `fmaf` on Linux today, and `libm::fmaf` on `windows-gnu` with this change. Making them generic would turn those calls into `vfmadd` on Linux too, but it changes the Linux code, so I left it out of this pull request.

## Benchmarks

`cargo bench -p kornia-imgproc --bench bench_features -- "Sift/detect/fo=0"`, Linux x86_64, Intel Xeon 2.1 GHz, 4 cores, `main` (b345e3b) saved as the baseline:

| Bench | main | this PR | criterion |
| --- | --- | --- | --- |
| Sift/detect/fo=0 | 8.50 ms | 8.38 ms | within noise (−1.4%) |
| Sift/detect/fo=0,4oct | 8.28 ms | 8.45 ms | within noise (+2.1%) |

## Self-review (required)

Run with `.claude/skills/kornia-code-review` on `git diff main...HEAD` at {{HASH}}, in a session that did not write the diff:

```text
Verdict: comment
changelog.d/+windows-gnu-fma.fixed.md:1 — minor — the changelog check rejects the + name until it is renamed to the PR number (the PR body says so) — rename right after opening — [measured]
changelog.d/+windows-gnu-fma.fixed.md:1 — nit — "the same output as on other platforms": hal::magnitude is computed differently on aarch64 — say "other x86 platforms" — [inferred]
crates/kornia-imgproc/src/fused.rs:66 — nit — Native::mul_add is a safe fn that runs an FMA instruction without a check; all 9 current uses are inside avx2,fma functions, but nothing stops a new one outside — a debug_assert!(is_x86_feature_detected!("fma")) would catch it — [inferred]
PR body — minor — "Skills applied" is empty and Model and Effort are placeholders; risk:high needs every model that wrote code to be its provider's top tier — fill them in — [inferred]
§6 — minor — the commit trailer has no model — add it — [measured]
§0 — no finding — #1969 body read; 13 files, 309+/88-, under ~400 lines, one concern (fused mul_add) — [measured]
§0b — no finding — no existing crate-level f32 fused helper gives libm::fmaf on windows-gnu (searches below) — [measured]
§1 — no finding — no buffers or allocations added — [inferred]
§2 — no finding — no threading changes — [inferred]
§3 — no finding — Linux release disassembly: 1,985 functions on both sides; apart from the renamed blur_row_pass<Exact>, assign_orientations_avx2 reorders independent instructions and one rayon helper differs by a call offset — [measured]
§3 — no finding — Sift/detect/fo=0: one ordered run flagged +8.6% (4oct +2.9%), but six alternated runs overlap (medians 7.36 vs 7.44 ms and 7.38 vs 7.65 ms, spread up to 19% on this machine) — [measured]
§3 — no finding — Windows GNU release: only bicubic_sample and lanczos_sample still call fmaf, where main's kernels call it; libm::fmaf 1.85 ns/call vs mingw 2.4 (Wine, FMA host) — [measured]
§3b — no finding — a bit-exactness fix, no new algorithm — [inferred]
§4 — no finding — Windows GNU debug under Wine: the four SIFT tests now pass; the only 2 failures are part 1's nearest tests; with both parts applied, 737 pass and 0 fail in debug and in release — [measured]
§4 — no finding — native_matches_libm_fmaf_inside_an_fma_function fails in that debug build when Native is put back to a.mul_add — [measured]
§4 — no finding — bilateral 67x43 d=9 sigma 75, pixel 688: 162 on Linux and windows-gnu (main: 163 on windows-gnu); measured on the previous head, bilateral.rs and mul_add unchanged since — [measured]
§4 — no finding — PR body claims checked: debug AVX2 tails call _mm_fmadd_ss and Exact paths libm::fmaf; 20 and 49 vfmadd in the two release functions named; nrm2 and hal::exp call fmaf on Linux; 1,650 instructions on both sides — [measured]
§5 — no finding — the new unsafe block has a SAFETY comment that holds for every current use — [inferred]

Commands:
$ cargo test -p kornia-imgproc --locked --lib --tests --no-fail-fast --target x86_64-pc-windows-gnu   (Wine; add --release for release)
branch debug:          735 passed; 2 failed (the nearest tests)
with part 1, debug:    737 passed; 0 failed
with part 1, release:  737 passed; 0 failed
$ cargo test -p kornia-imgproc --locked --lib --tests   (Linux)
737 passed; 0 failed; 1 ignored (712 in --lib)
$ cargo +1.98.1 clippy -p kornia-imgproc --no-deps --all-targets [--features cuda] -- -D warnings ; same with -p kornia-3d --no-default-features
exit 0
$ cargo clippy -p kornia-imgproc --all-targets --target x86_64-pc-windows-gnu -- -D warnings
exit 0
$ cargo +1.95.0 check -p kornia-imgproc --all-targets   (Linux and windows-gnu)
exit 0
$ cargo check -p kornia-imgproc --all-targets --target i686-pc-windows-gnu / aarch64-unknown-linux-gnu
exit 0, warnings same as main
$ cargo +1.98.1 fmt --all -- --check
exit 0
$ cargo bench -p kornia-imgproc --bench bench_features -- "Sift/detect/fo=0"

Reuse searches:
- fused::mul_add, trait MulAdd (f32 a*b+c with one rounding)
  $ rg -n "fn (mul_add|fma)\b|trait (MulAdd|F32Ops)" crates/
  kornia-3d tsdf/mod.rs:642 StdOps::fma (plain a.mul_add); kornia-oxide-kernels tsdf_core.rs:28 F32Ops (device); kornia-algebra simd.rs:104,385,525,656 (vector types); kornia-3d fundamental_7pt.rs:168 (f64); none gives the windows-gnu fallback

Skill gaps:
- kornia-simd should say: f32::mul_add inside a #[target_feature(enable = "fma")] function is only the hardware instruction when optimised; kernels that need one rounding in debug builds must use the intrinsic.
```

## AI usage disclosure

- **Agent + version:** Claude Code
- **Model:** {{MODEL}}
- **Effort level:** {{EFFORT}}
- **Skills applied:** kornia-code-review
- **Human vs AI part:** human claimed #1969; agent diagnosed the cause, wrote the helper and the changes and ran the checks above.

Posted on behalf of @simply-anhadh by Claude Code ({{MODEL}}).
