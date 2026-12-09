# What it cost

Seven numbers per facet, each a median over the cases in that facet at the headline level, and each a ratio against the reference compiler building the same program on the same machine in the same run. A ratio below one is the compiler under test doing better.

| number | what it is | why it is separate |
|---|---|---|
| code | Allocated executable sections in the image | This is the code quality number. It is what the optimizer decided and nothing else. |
| on disk | The whole executable file | What a build costs somebody. Includes the runtime, the symbol table and whatever the linker padded with, none of which the optimizer chose. |
| data | Allocated initialized sections in the image | A compiler that unrolls by materializing a table and one that folds the loop away move the code column the same way and this column the opposite way. |
| compile | Wall clock for the build | Noisy and machine dependent. Worth watching between two commits of the compiler, not worth quoting on its own. |
| instructions | How many instructions this compiler's programs ran across the facet, less how many the reference's ran | The same question the run column asks, answered by a counter that repeats to within one part in a hundred thousand instead of by a clock that moves by a factor of twelve. A difference and not a ratio, because four fifths of every count is the process starting up and a constant on both sides subtracts away rather than sitting in a denominator. Missing on any machine that will not count. |
| run | Wall clock for the program, fastest of the repetitions | The fastest rather than the mean, because every slower measurement has somebody else's work in it and there is no way to subtract that. |
| memory | Largest high water mark in the compiler's process tree | Sampled from outside the process, so it is a floor rather than an exact peak, and it is missing entirely on any platform that is not Linux. |

None of these are averaged into a single figure for the corpus. A mean over fifty facets of wildly different shapes is a number with no referent.

The `lines` column is the odd one out, because it is not a ratio and not a cost. It is how much C the facet is, counted once per case however many compilers and levels the case was built with, and it is here because none of the six columns beside it can be read without it. Four hundred milliseconds is quick for ten thousand lines and slow for two hundred. It is a denominator and never a score, so there is deliberately no lines per second anywhere on this page.

## `rucc` against `gcc-16`

| facet | cases | lines | code | on disk | data | compile | instructions | run | memory |
|---|---|---|---|---|---|---|---|---|---|
| [`baseline`](../programs/floor/baseline/README.md) | 10 | 241 | 5% less | level | 4% less | 32% less | not measured | inside the noise | 21% less |
| [`control-flow`](../programs/floor/control-flow/README.md) | 11 | 291 | 6% less | level | 4% less | 33% less | not measured | inside the noise | 20% less |
| [`branch-probability`](../programs/floor/branch-probability/README.md) | 34 | 704 | 6% less | level | 4% less | 30% less | not measured | inside the noise | 105% more |
| [`computed-goto`](../programs/floor/computed-goto/README.md) | 25 | 1,614 | 27% less | level | 9% less | 39% less | not measured | inside the noise | 22% less |
| [`vla-and-alloca`](../programs/floor/vla-and-alloca/README.md) | 9 | 236 | 27% less | level | 9% less | 47% less | not measured | inside the noise | 28% less |
| [`constant-fold`](../programs/local/constant-fold/README.md) | 112 | 6,438 | 2% less | level | 4% less | 40% less | not measured | inside the noise | 13% less |
| [`strength`](../programs/local/strength/README.md) | 24 | 2,656 | 3% more | level | 5% less | 55% less | not measured | inside the noise | 27% less |
| [`narrowing`](../programs/local/narrowing/README.md) | 52 | 2,204 | 2% less | level | 4% less | 31% less | not measured | inside the noise | 21% less |
| [`simplify`](../programs/local/simplify/README.md) | 114 | 6,416 | 3% less | level | 4% less | 42% less | not measured | inside the noise | 21% less |
| [`short-circuit`](../programs/local/short-circuit/README.md) | 26 | 704 | 43% less | level | 11% less | 42% less | not measured | inside the noise | 20% less |
| [`conditional-store`](../programs/local/conditional-store/README.md) | 20 | 705 | 42% less | level | 11% less | 45% less | not measured | inside the noise | 35% less |
| [`value-settled`](../programs/local/value-settled/README.md) | 13 | 372 | 32% less | level | 11% less | 40% less | not measured | inside the noise | 24% less |
| [`reassociate`](../programs/local/reassociate/README.md) | 20 | 440 | 2% more | level | 2% less | 32% less | not measured | inside the noise | 23% less |
| [`dead-code`](../programs/local/dead-code/README.md) | 12 | 264 | 6% less | level | 4% less | 35% less | not measured | inside the noise | 105% more |
| [`dead-store`](../programs/local/dead-store/README.md) | 12 | 220 | 6% less | level | 4% less | 36% less | not measured | inside the noise | 104% more |
| [`unreachable-code`](../programs/local/unreachable-code/README.md) | 8 | 162 | 6% less | level | 4% less | 26% less | not measured | inside the noise | 104% more |
| [`libcall-fold`](../programs/local/libcall-fold/README.md) | 20 | 488 | 7% less | level | 4% less | 32% less | not measured | inside the noise | 12% less |
| [`common-subexpr`](../programs/global/common-subexpr/README.md) | 32 | 740 | 6% less | level | 4% less | 36% less | not measured | inside the noise | 104% more |
| [`load-forwarding`](../programs/global/load-forwarding/README.md) | 40 | 1,008 | 6% less | level | 4% less | 28% less | not measured | inside the noise | 106% more |
| [`code-motion`](../programs/global/code-motion/README.md) | 12 | 288 | 6% less | level | 3% less | 33% less | not measured | inside the noise | 110% more |
| [`copy-propagation`](../programs/global/copy-propagation/README.md) | 12 | 336 | 8% less | level | 4% less | 28% less | not measured | inside the noise | 105% more |
| [`constant-propagation`](../programs/global/constant-propagation/README.md) | 16 | 268 | 6% less | level | 4% less | 32% less | not measured | inside the noise | 104% more |
| [`value-range`](../programs/global/value-range/README.md) | 13 | 310 | 2% more | level | 4% less | 29% less | not measured | inside the noise | 106% more |
| [`prune`](../programs/global/prune/README.md) | 15 | 472 | 39% less | level | 11% less | 42% less | not measured | inside the noise | 19% less |
| [`jump-threading`](../programs/global/jump-threading/README.md) | 5 | 224 | 21% less | level | 11% less | 48% less | not measured | inside the noise | 25% less |
| [`value-replacement`](../programs/global/value-replacement/README.md) | 13 | 360 | 35% less | level | 11% less | 43% less | not measured | inside the noise | 24% less |
| [`alias-analysis`](../programs/global/alias-analysis/README.md) | 36 | 792 | 6% less | level | 4% less | 33% less | not measured | inside the noise | 104% more |
| [`memory-ssa`](../programs/global/memory-ssa/README.md) | 28 | 620 | 6% less | level | 4% less | 36% less | not measured | inside the noise | 106% more |
| [`scalar-replacement`](../programs/global/scalar-replacement/README.md) | 20 | 376 | 6% less | level | 4% less | 30% less | not measured | inside the noise | 104% more |
| [`loop-invariant`](../programs/loops/loop-invariant/README.md) | 32 | 640 | 6% less | level | 4% less | 33% less | not measured | inside the noise | 104% more |
| [`loop-hoist`](../programs/loops/loop-hoist/README.md) | 64 | 1,620 | 6% less | level | 4% less | 33% less | not measured | inside the noise | 22% less |
| [`induction-variable`](../programs/loops/induction-variable/README.md) | 42 | 863 | 6% less | level | 4% less | 31% less | not measured | inside the noise | 106% more |
| [`iv-selection`](../programs/loops/iv-selection/README.md) | 36 | 760 | 29% less | level | 11% less | 41% less | not measured | inside the noise | 22% less |
| [`loop-unswitch`](../programs/loops/loop-unswitch/README.md) | 64 | 1,408 | 4% less | level | 4% less | 36% less | not measured | inside the noise | 20% less |
| [`loop-unroll`](../programs/loops/loop-unroll/README.md) | 64 | 1,056 | 10% less | level | 4% less | 32% less | not measured | inside the noise | 20% less |
| [`loop-unroll-shape`](../programs/loops/loop-unroll-shape/README.md) | 80 | 1,348 | 10% less | level | 4% less | 32% less | not measured | inside the noise | 106% more |
| [`loop-idiom`](../programs/loops/loop-idiom/README.md) | 78 | 1,600 | 29% less | level | 10% less | 36% less | not measured | inside the noise | 22% less |
| [`loop-deletion`](../programs/loops/loop-deletion/README.md) | 64 | 1,408 | 6% less | level | 4% less | 31% less | not measured | inside the noise | 103% more |
| [`bit-loops`](../programs/loops/bit-loops/README.md) | 16 | 564 | 1% less | level | 3% less | 46% less | not measured | inside the noise | 28% less |
| [`loop-rotate`](../programs/loops/loop-rotate/README.md) | 64 | 1,072 | 10% less | level | 4% less | 30% less | not measured | inside the noise | 106% more |
| [`loop-shape`](../programs/loops/loop-shape/README.md) | 64 | 1,416 | 9% less | level | 4% less | 34% less | not measured | inside the noise | 22% less |
| [`loop-restructure`](../programs/loops/loop-restructure/README.md) | 48 | 960 | 10% less | level | 4% less | 32% less | not measured | inside the noise | 12% less |
| [`inline`](../programs/interprocedural/inline/README.md) | 36 | 1,200 | 6% less | level | 3% less | 27% less | not measured | inside the noise | 103% more |
| [`tail-call`](../programs/interprocedural/tail-call/README.md) | 36 | 876 | 5% more | level | 2% less | 33% less | not measured | inside the noise | 21% less |
| [`tail-dispatch`](../programs/interprocedural/tail-dispatch/README.md) | 5 | 893 | 1% more | level | 3% less | 58% less | not measured | inside the noise | 30% less |
| [`called-once`](../programs/interprocedural/called-once/README.md) | 5 | 413 | 5% less | level | 4% less | 54% less | not measured | inside the noise | 26% less |
| [`function-purity`](../programs/interprocedural/function-purity/README.md) | 28 | 636 | 6% less | level | 4% less | 31% less | not measured | inside the noise | 10% less |
| [`constant-args`](../programs/interprocedural/constant-args/README.md) | 36 | 792 | 6% less | level | 4% less | 31% less | not measured | inside the noise | 6% less |
| [`unused-params`](../programs/interprocedural/unused-params/README.md) | 44 | 948 | 6% less | level | 4% less | 30% less | not measured | inside the noise | 104% more |
| [`unused-returns`](../programs/interprocedural/unused-returns/README.md) | 36 | 912 | 6% less | level | 4% less | 35% less | not measured | inside the noise | 21% less |
| [`declared-purity`](../programs/interprocedural/declared-purity/README.md) | 32 | 856 in 64 files | 14% less | level | 6% less | 48% less | not measured | inside the noise | 17% less |
| [`reachability`](../programs/interprocedural/reachability/README.md) | 9 | 247 | 6% less | level | 4% less | 24% less | not measured | inside the noise | 104% more |
| [`devirtualize`](../programs/interprocedural/devirtualize/README.md) | 4 | 80 | 6% less | level | 4% less | 30% less | not measured | inside the noise | 104% more |
| [`memory-effects`](../programs/interprocedural/memory-effects/README.md) | 24 | 760 | 8% less | level | 4% less | 40% less | not measured | inside the noise | 26% less |
| [`call-motion`](../programs/interprocedural/call-motion/README.md) | 36 | 1,004 in 48 files | 7% less | level | 3% less | 40% less | not measured | inside the noise | 24% less |
| [`link-time-optimization`](../programs/interprocedural/link-time-optimization/README.md) | 20 | 556 in 44 files | 6% less | level | 3% less | 59% less | not measured | inside the noise | 4% less |
| [`selection`](../programs/backend/selection/README.md) | 40 | 680 | 6% less | level | 4% less | 30% less | not measured | inside the noise | 106% more |
| [`register-pressure`](../programs/backend/register-pressure/README.md) | 60 | 3,120 | 6% less | level | 4% less | 33% less | not measured | inside the noise | 19% less |
| [`register-alloc`](../programs/backend/register-alloc/README.md) | 40 | 2,664 | 4% less | level | 4% less | 34% less | not measured | inside the noise | 16% less |
| [`scheduling`](../programs/backend/scheduling/README.md) | 20 | 1,046 | 42% more | level | 4% less | 36% less | not measured | inside the noise | 15% less |
| [`block-layout`](../programs/backend/block-layout/README.md) | 16 | 421 | 10% less | 1% more | 2% less | 31% less | not measured | level | 24% less |
| [`if-conversion`](../programs/backend/if-conversion/README.md) | 38 | 945 | 13% less | level | 4% less | 39% less | not measured | inside the noise | 19% less |
| [`switch-lowering`](../programs/backend/switch-lowering/README.md) | 27 | 1,521 | 5% less | level | 4% less | 45% less | not measured | inside the noise | 20% less |
| [`switch-runs`](../programs/backend/switch-runs/README.md) | 15 | 1,356 | 9% less | level | 4% less | 34% less | not measured | inside the noise | 22% less |
| [`switch-dispatch`](../programs/backend/switch-dispatch/README.md) | 21 | 942 | 28% less | level | 10% less | 41% less | not measured | inside the noise | 24% less |
| [`division`](../programs/backend/division/README.md) | 72 | 2,020 | 23% less | level | 4% less | 50% less | not measured | inside the noise | 32% less |
| [`narrow-shift`](../programs/backend/narrow-shift/README.md) | 8 | 256 | 42% less | level | 5% less | 56% less | not measured | inside the noise | 33% less |
| [`calling-convention`](../programs/backend/calling-convention/README.md) | 10 | 216 | 6% less | level | 4% less | 35% less | not measured | inside the noise | 103% more |
| [`machine-peephole`](../programs/backend/machine-peephole/README.md) | 22 | 402 | 6% less | level | 4% less | 29% less | not measured | inside the noise | 104% more |
| [`bit-liveness`](../programs/backend/bit-liveness/README.md) | 28 | 628 | 2% less | level | 4% less | 30% less | not measured | inside the noise | 41% more |
| [`compare-elim`](../programs/backend/compare-elim/README.md) | 26 | 526 | 6% less | level | 4% less | 32% less | not measured | inside the noise | 103% more |
| [`address-fold`](../programs/backend/address-fold/README.md) | 28 | 584 | 6% less | level | 4% less | 31% less | not measured | inside the noise | 41% more |
| [`load-fold`](../programs/backend/load-fold/README.md) | 40 | 924 | 16% less | level | 12% less | 34% less | not measured | inside the noise | 30% less |
| [`store-fold`](../programs/backend/store-fold/README.md) | 56 | 1,416 | 16% less | level | 11% less | 33% less | not measured | inside the noise | 30% less |
| [`store-fold-constant`](../programs/backend/store-fold-constant/README.md) | 118 | 2,960 | 14% less | level | 11% less | 32% less | not measured | inside the noise | 30% less |
| [`compare-fold`](../programs/backend/compare-fold/README.md) | 118 | 2,742 | 14% less | level | 11% less | 34% less | not measured | inside the noise | 31% less |
| [`frame-address`](../programs/backend/frame-address/README.md) | 6 | 117 | 6% less | level | 4% less | 36% less | not measured | inside the noise | 104% more |
| [`stack-slots`](../programs/backend/stack-slots/README.md) | 6 | 201 | 35% less | level | 13% less | 44% less | not measured | inside the noise | 23% less |
| [`block-copy`](../programs/backend/block-copy/README.md) | 44 | 1,320 | 26% less | level | 5% less | 43% less | not measured | inside the noise | 26% less |
| [`frame-size`](../programs/backend/frame-size/README.md) | 59 | 8,808 | 29% less | level | 11% less | 63% less | not measured | inside the noise | 36% less |
| [`interpreter-dispatch`](../programs/backend/interpreter-dispatch/README.md) | 54 | 34,509 | 37% more | level | 4% less | 60% less | not measured | inside the noise | 31% less |
| [`choice-across-call`](../programs/backend/choice-across-call/README.md) | 48 | 3,024 | 12% less | 1% less | 8% less | 40% less | not measured | inside the noise | 21% less |
| [`bit-builtins`](../programs/backend/bit-builtins/README.md) | 22 | 1,316 | 14% more | level | 4% less | 42% less | not measured | inside the noise | 18% less |
| [`float-conversion`](../programs/backend/float-conversion/README.md) | 66 | 1,477 | 4% less | level | 4% less | 32% less | not measured | inside the noise | 102% more |
| [`long-double`](../programs/backend/long-double/README.md) | 10 | 226 | 38% more | level | 4% less | 33% less | not measured | inside the noise | 31% less |
| [`barrier`](../programs/correctness/barrier/README.md) | 13 | 241 | 6% less | level | 4% less | 20% less | not measured | inside the noise | 104% more |
| [`atomics`](../programs/correctness/atomics/README.md) | 31 | 1,334 | 4% less | level | 4% less | 39% less | not measured | inside the noise | 23% less |
| [`setjmp-longjmp`](../programs/correctness/setjmp-longjmp/README.md) | 8 | 219 | 12% less | level | 5% less | 34% less | not measured | inside the noise | 15% less |
| [`sigsetjmp`](../programs/correctness/sigsetjmp/README.md) | 112 | 12,712 | 8% less | level | 11% less | 51% less | not measured | inside the noise | 35% less |
| [`builtin-setjmp`](../programs/correctness/builtin-setjmp/README.md) | 48 | 5,660 | 4% more | level | 13% less | 54% less | not measured | inside the noise | 39% less |
| [`overflow-builtins`](../programs/correctness/overflow-builtins/README.md) | 144 | 13,992 | 23% more | level | 3% less | 47% less | not measured | inside the noise | 23% less |
| [`target-attribute`](../programs/correctness/target-attribute/README.md) | 52 | 4,940 | 4% more | level | 3% less | 58% less | not measured | inside the noise | 35% less |
| [`crc32c`](../programs/correctness/crc32c/README.md) | 64 | 15,632 | 1% more | level | 4% less | 55% less | not measured | inside the noise | 38% less |
| [`simd-lfind`](../programs/correctness/simd-lfind/README.md) | 30 | 2,232 | 67% more | level | 7% less | 52% less | not measured | inside the noise | 32% less |
| [`crc32c-armv8`](../programs/correctness/crc32c-armv8/README.md) | 72 | 25,314 | not measured | not measured | not measured | not measured | not measured | not measured | not measured |
| [`simd-lfind-neon`](../programs/correctness/simd-lfind-neon/README.md) | 54 | 4,590 | not measured | not measured | not measured | not measured | not measured | not measured | not measured |
| [`lkmm`](../programs/correctness/lkmm/README.md) | 24 | 1,164 | 17% less | level | 6% less | 41% less | not measured | inside the noise | 5% less |
| [`mitigations`](../programs/correctness/mitigations/README.md) | 25 | 1,510 | 4% less | level | 3% less | 41% less | not measured | inside the noise | 25% less |
| [`asm-goto`](../programs/correctness/asm-goto/README.md) | 6 | 172 | 7% less | level | 4% less | 36% less | not measured | inside the noise | 29% less |
| [`asm-local-labels`](../programs/correctness/asm-local-labels/README.md) | 5 | 135 | 5% less | level | 4% less | 32% less | not measured | inside the noise | 27% less |
| [`gas-macros`](../programs/correctness/gas-macros/README.md) | 6 | 151 | 6% less | level | 4% less | 34% less | not measured | inside the noise | 26% less |
| [`constant-p-after-inline`](../programs/correctness/constant-p-after-inline/README.md) | 5 | 168 | 6% less | level | 4% less | 41% less | not measured | inside the noise | 28% less |
| [`mcmodel-kernel`](../programs/correctness/mcmodel-kernel/README.md) | 6 | 165 | 4% less | level | 3% less | 35% less | not measured | inside the noise | 24% less |
| [`general-regs-only`](../programs/correctness/general-regs-only/README.md) | 5 | 463 | 7% less | level | 6% less | 45% less | not measured | inside the noise | 35% less |
| [`i386-kernel`](../programs/correctness/i386-kernel/README.md) | 9 | 624 | not measured | not measured | not measured | not measured | not measured | not measured | not measured |
| [`objtool-shapes`](../programs/correctness/objtool-shapes/README.md) | 5 | 170 | 5% less | level | 3% less | 40% less | not measured | inside the noise | 24% less |
| [`null-pointer-constant`](../programs/correctness/null-pointer-constant/README.md) | 6 | 302 | 5% less | level | 3% less | 41% less | not measured | inside the noise | 16% less |
| [`const-ice`](../programs/correctness/const-ice/README.md) | 8 | 408 | 5% less | level | 4% less | 41% less | not measured | inside the noise | 24% less |
| [`section-attr`](../programs/correctness/section-attr/README.md) | 6 | 320 | 9% less | level | 3% less | 44% less | not measured | inside the noise | 28% less |
| [`file-scope-asm`](../programs/correctness/file-scope-asm/README.md) | 24 | 1,316 in 38 files | 10% less | level | 4% less | 51% less | not measured | inside the noise | 22% less |
| [`linker-sets`](../programs/correctness/linker-sets/README.md) | 9 | 562 in 13 files | 8% less | level | 3% less | 41% less | not measured | inside the noise | 22% less |
| [`crt-and-brand`](../programs/correctness/crt-and-brand/README.md) | 7 | 410 in 8 files | 9% less | level | 3% less | 47% less | not measured | inside the noise | 25% less |
| [`symbol-versions`](../programs/correctness/symbol-versions/README.md) | 6 | 705 in 7 files | 21% less | level | 3% less | 53% less | not measured | inside the noise | 32% less |
| [`ifunc-static`](../programs/correctness/ifunc-static/README.md) | 10 | 1,880 in 12 files | 8% less | 1% more | level | 60% less | not measured | inside the noise | 26% less |
| [`boot-abi`](../programs/correctness/boot-abi/README.md) | 6 | 368 | not measured | not measured | not measured | 77% less | not measured | not measured | 100% less |
| [`tls-models`](../programs/correctness/tls-models/README.md) | 6 | 520 in 10 files | 9% less | level | 3% less | 49% less | not measured | inside the noise | 29% less |
| [`unwinder`](../programs/correctness/unwinder/README.md) | 7 | 459 | 18% less | level | 3% less | 51% less | not measured | inside the noise | 33% less |
| [`boot-sizes`](../programs/correctness/boot-sizes/README.md) | 4 | 489 | not measured | not measured | not measured | 88% less | not measured | not measured | 100% less |
| [`netbsd-kernel`](../programs/correctness/netbsd-kernel/README.md) | 5 | 531 in 8 files | 9% less | level | level | 53% less | not measured | inside the noise | 28% less |
| [`werror-shapes`](../programs/correctness/werror-shapes/README.md) | 6 | 353 in 7 files | 10% less | level | 4% less | 30% less | not measured | inside the noise | 19% less |
| [`kprintf-format`](../programs/correctness/kprintf-format/README.md) | 7 | 3,338 in 14 files | 32% less | 17% less | 7% less | 76% less | not measured | inside the noise | 42% less |
| [`bundle`](../programs/correctness/bundle/README.md) | 33 | 3,651 in 78 files | 10% less | level | 1% more | 41% less | not measured | level | 30% less |
| [`dllimport`](../programs/correctness/dllimport/README.md) | 18 | 2,268 in 39 files | 9% less | level | 1% more | 39% less | not measured | inside the noise | 26% less |
| [`frontend`](../programs/floor/frontend/README.md) | 30 | 403 | 6% less | level | 4% less | 29% less | not measured | inside the noise | 104% more |
| [`brace-elision`](../programs/floor/brace-elision/README.md) | 20 | 329 | 6% less | level | 4% less | 32% less | not measured | level | 102% more |
| [`kencc-members`](../programs/floor/kencc-members/README.md) | 17 | 325 | 6% less | level | 4% less | 28% less | not measured | inside the noise | 104% more |
| [`kencc-varargck`](../programs/floor/kencc-varargck/README.md) | 89 | 7,614 | not measured | not measured | not measured | not measured | not measured | not measured | not measured |
| [`kencc-conversions`](../programs/floor/kencc-conversions/README.md) | 64 | 2,560 | not measured | not measured | not measured | not measured | not measured | not measured | not measured |
| [`kencc-layout`](../programs/floor/kencc-layout/README.md) | 15 | 288 | not measured | not measured | not measured | not measured | not measured | not measured | not measured |
| [`kencc-regs`](../programs/floor/kencc-regs/README.md) | 6 | 140 | not measured | not measured | not measured | not measured | not measured | not measured | not measured |

3744 cases had a size to compare and 3754 had a memory figure.

