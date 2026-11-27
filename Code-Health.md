# Code Health

Measured at main@8bed4f27f (`8bed4f27f`), 2026-11-27. Rebuilt on every release from the code; nothing here is edited by hand.

**How to help:** pick a task under *Pick up a cleanup*; check the *Code health* section in your pull request's checks summary, which shows what your change improves; read [how this is measured](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md).

## Scorecard

### Structure

0 of 6 improved since v2026.47.

| Measure | Now | Since last release | Next milestone | Trend | Long-term |
| --- | ---: | --- | --- | --- | ---: |
| [Upward dependencies (files)](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/RULES.md) | 199 | worse (+3) | worse than the baseline (180) | ▁█ | 0 |
| [Upward module pairs](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/RULES.md) | 32 | no change | `▱▱▱▱▱▱▱▱▱▱` 0% to 16 | ▁▁ | 0 |
| [Modules that use each other](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#modules-that-use-each-other) | 26 | no change | `▱▱▱▱▱▱▱▱▱▱` 0% to 13 | ▁▁ | 0 |
| [Files over 3,000 lines](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#size) | 62 | worse (+2) | worse than the baseline (59) | ▁█ | 0 |
| [Functions over 150 lines](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#size) | 586 | worse (+33) | worse than the baseline (532) | ▁█ | 0 |
| [Top-level Message variants](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#size) | — | — |  |  | lower |

### Robustness

0 of 3 improved since v2026.47.

| Measure | Now | Since last release | Next milestone | Trend | Long-term |
| --- | ---: | --- | --- | --- | ---: |
| [unwrap/expect/panic! in production code](https://doc.rust-lang.org/book/ch09-03-to-panic-or-not-to-panic.html) | 671 | worse (+8) | `▱▱▱▱▱▱▱▱▱▱` 0% to 335 | ▁█ | lower |
| [unwrap/expect/panic! in file import and export (src/io)](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#robustness) | 25 | worse (+10) | worse than the baseline (8) | ▁█ | 0 |
| [unsafe without a SAFETY note](https://rust-lang.github.io/rust-clippy/master/index.html#undocumented_unsafe_blocks) | 109 | worse (+1) | worse than the baseline (105) | ▁█ | 0 |

### Hygiene

0 of 3 improved since v2026.47.

| Measure | Now | Since last release | Next milestone | Trend | Long-term |
| --- | ---: | --- | --- | --- | ---: |
| [Clippy warnings](https://doc.rust-lang.org/clippy/) | 1,152 | worse (+1,123) | worse than the baseline (29) | ▁█ | 0 |
| [Compiler warnings](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#hygiene) | 203 | worse (+200) | worse than the baseline (3) | ▁█ | 0 |
| [Files rustfmt would change](https://github.com/rust-lang/rustfmt) | 546 | worse (+152) | worse than the baseline (394) | ▁█ | 0 |

### Tests & dependencies

3 of 4 improved since v2026.47.

| Measure | Now | Since last release | Next milestone | Trend | Long-term |
| --- | ---: | --- | --- | --- | ---: |
| [Line coverage of the core layers (%)](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#coverage) | 62.8 | better (+0.7) | `▰▱▱▱▱▱▱▱▱▱` 14% to 67.1 | ▁█ | 100 |
| [Test functions (#[test])](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#tests-and-dependencies) | 8,617 | better (+787) | `▰▰▰▰▰▱▱▱▱▱` 46% to 9,065 | ▁█ | higher |
| [RustSec advisories in dependencies](https://rustsec.org/) | 19 | better (-17) | `▰▰▰▰▰▰▰▰▰▱` 94% to 18 | █▁ | 0 |
| [Crates in the dependency tree](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#tests-and-dependencies) | 851 | worse (+42) | above the baseline (809) | ▁█ | lower |

### Coverage by layer

Line coverage of production code in each core layer (test code, generated files and the [excluded paths](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/health-goals.json) are left out).

| Layer | Coverage | Lines not run by tests | Since last release | Trend |
| --- | ---: | ---: | --- | --- |
| 0 Foundations | 58.8% | 655 | worse (-2.5) | █▁ |
| 1 Drawing model and geometry | 54.2% | 23,162 | better (+0.4) | ▁█ |
| 2 File formats and rendering | 74.9% | 33,467 | better (+1.5) | ▁█ |
| 3 Tool contract and plugin runtime | 64.1% | 1,286 | better (+0.5) | ▁█ |
| 4 Features (modules) | 49.3% | 44,585 | worse (-0.5) | █▁ |

## Thanks

Contributors whose merged work improved a measure in this release, in alphabetical order:

- [antonio42ch](https://github.com/antonio42ch): test functions (#[test]) +11 ([#3609](https://github.com/HakanSeven12/OpenCADStudio/pull/3609), [#3664](https://github.com/HakanSeven12/OpenCADStudio/pull/3664))
- [assamaral](https://github.com/assamaral): test functions (#[test]) +1 ([#3463](https://github.com/HakanSeven12/OpenCADStudio/pull/3463))
- [BjornFidder](https://github.com/BjornFidder): test functions (#[test]) +49 ([#3379](https://github.com/HakanSeven12/OpenCADStudio/pull/3379), [#3338](https://github.com/HakanSeven12/OpenCADStudio/pull/3338), [#3511](https://github.com/HakanSeven12/OpenCADStudio/pull/3511), [#3651](https://github.com/HakanSeven12/OpenCADStudio/pull/3651), [#3662](https://github.com/HakanSeven12/OpenCADStudio/pull/3662))
- [CiberNin](https://github.com/CiberNin): test functions (#[test]) +2 ([#3556](https://github.com/HakanSeven12/OpenCADStudio/pull/3556))
- [claude](https://github.com/claude): test functions (#[test]) +23; functions over 150 lines −1 (11 direct commits)
- [D-Fed11](https://github.com/D-Fed11): test functions (#[test]) +8 ([#3478](https://github.com/HakanSeven12/OpenCADStudio/pull/3478))
- [DmitriG372](https://github.com/DmitriG372): test functions (#[test]) +6 ([#3509](https://github.com/HakanSeven12/OpenCADStudio/pull/3509), [#3550](https://github.com/HakanSeven12/OpenCADStudio/pull/3550), [#3644](https://github.com/HakanSeven12/OpenCADStudio/pull/3644))
- [HakanSeven12](https://github.com/HakanSeven12): test functions (#[test]) +7 (7 direct commits)
- [insanedps](https://github.com/insanedps): test functions (#[test]) +24 ([#3574](https://github.com/HakanSeven12/OpenCADStudio/pull/3574), [#3613](https://github.com/HakanSeven12/OpenCADStudio/pull/3613), [#3614](https://github.com/HakanSeven12/OpenCADStudio/pull/3614), [#3714](https://github.com/HakanSeven12/OpenCADStudio/pull/3714), [#3715](https://github.com/HakanSeven12/OpenCADStudio/pull/3715), [#3716](https://github.com/HakanSeven12/OpenCADStudio/pull/3716), [#3718](https://github.com/HakanSeven12/OpenCADStudio/pull/3718), [#3719](https://github.com/HakanSeven12/OpenCADStudio/pull/3719), and 3 more)
- [jespinolao](https://github.com/jespinolao): test functions (#[test]) +27 ([#3492](https://github.com/HakanSeven12/OpenCADStudio/pull/3492), [#3475](https://github.com/HakanSeven12/OpenCADStudio/pull/3475), [#3469](https://github.com/HakanSeven12/OpenCADStudio/pull/3469), [#3471](https://github.com/HakanSeven12/OpenCADStudio/pull/3471), [#3484](https://github.com/HakanSeven12/OpenCADStudio/pull/3484), [#3482](https://github.com/HakanSeven12/OpenCADStudio/pull/3482), [#3462](https://github.com/HakanSeven12/OpenCADStudio/pull/3462), [#3537](https://github.com/HakanSeven12/OpenCADStudio/pull/3537), and 1 more)
- [KarimJerbi](https://github.com/KarimJerbi): test functions (#[test]) +12 (3 direct commits)
- [MarcelP102](https://github.com/MarcelP102): test functions (#[test]) +18 ([#3639](https://github.com/HakanSeven12/OpenCADStudio/pull/3639), [#3670](https://github.com/HakanSeven12/OpenCADStudio/pull/3670))
- [ohagmann](https://github.com/ohagmann): test functions (#[test]) +115 ([#3571](https://github.com/HakanSeven12/OpenCADStudio/pull/3571), [#3582](https://github.com/HakanSeven12/OpenCADStudio/pull/3582), [#3580](https://github.com/HakanSeven12/OpenCADStudio/pull/3580), [#3583](https://github.com/HakanSeven12/OpenCADStudio/pull/3583), [#3572](https://github.com/HakanSeven12/OpenCADStudio/pull/3572), [#3573](https://github.com/HakanSeven12/OpenCADStudio/pull/3573), [#3590](https://github.com/HakanSeven12/OpenCADStudio/pull/3590), [#3606](https://github.com/HakanSeven12/OpenCADStudio/pull/3606), and 12 more)
- [ramox81](https://github.com/ramox81): test functions (#[test]) +10 ([#3607](https://github.com/HakanSeven12/OpenCADStudio/pull/3607), [#3653](https://github.com/HakanSeven12/OpenCADStudio/pull/3653), [#3668](https://github.com/HakanSeven12/OpenCADStudio/pull/3668), [#3672](https://github.com/HakanSeven12/OpenCADStudio/pull/3672), [#3678](https://github.com/HakanSeven12/OpenCADStudio/pull/3678), [#3690](https://github.com/HakanSeven12/OpenCADStudio/pull/3690), [#3691](https://github.com/HakanSeven12/OpenCADStudio/pull/3691))
- [schoeller](https://github.com/schoeller): test functions (#[test]) +38 ([#3510](https://github.com/HakanSeven12/OpenCADStudio/pull/3510), [#3530](https://github.com/HakanSeven12/OpenCADStudio/pull/3530), [#3540](https://github.com/HakanSeven12/OpenCADStudio/pull/3540), [#3545](https://github.com/HakanSeven12/OpenCADStudio/pull/3545), [#3576](https://github.com/HakanSeven12/OpenCADStudio/pull/3576), [#3586](https://github.com/HakanSeven12/OpenCADStudio/pull/3586), [#3642](https://github.com/HakanSeven12/OpenCADStudio/pull/3642))
- [travisjhughes](https://github.com/travisjhughes): test functions (#[test]) +434; unwrap/expect/panic! in production code −14; upward module pairs −1; upward dependencies (files) −5; modules that use each other −1 ([#3496](https://github.com/HakanSeven12/OpenCADStudio/pull/3496), [#3490](https://github.com/HakanSeven12/OpenCADStudio/pull/3490), [#3487](https://github.com/HakanSeven12/OpenCADStudio/pull/3487), [#3486](https://github.com/HakanSeven12/OpenCADStudio/pull/3486), [#3467](https://github.com/HakanSeven12/OpenCADStudio/pull/3467), [#3483](https://github.com/HakanSeven12/OpenCADStudio/pull/3483), [#3473](https://github.com/HakanSeven12/OpenCADStudio/pull/3473), [#3472](https://github.com/HakanSeven12/OpenCADStudio/pull/3472), and 37 more)
- [X1ehua](https://github.com/X1ehua): test functions (#[test]) +2 ([#3495](https://github.com/HakanSeven12/OpenCADStudio/pull/3495))
- [yztink](https://github.com/yztink): test functions (#[test]) +4 ([#3694](https://github.com/HakanSeven12/OpenCADStudio/pull/3694))

## Pick up a cleanup

### Remove a whole upward dependency

Each of these is the only use of a higher module by a lower one. Moving the item to a lower module (or passing it in) removes the dependency. Pure moves are easiest to review.

- Move `ui::overlay::TRACKING_DASH_PX` to a lower layer (or pass it in), used at [`src/command.rs:1095`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/command.rs#L1095). Removes the `command -> ui` dependency. *Size: one file.*
- Move `command::EntityTransform` to a lower layer (or pass it in), used at [`src/entities/dimension/baked.rs:193`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/entities/dimension/baked.rs#L193). Removes the `entities -> command` dependency. *Size: one file.*
- Move `ui::window::table_cell_dialog::FORMAT_KINDS` to a lower layer (or pass it in), used at [`src/entities/table.rs:6362`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/entities/table.rs#L6362). Removes the `entities -> ui` dependency. *Size: one file.*
- Move `command::WorkingPlane` to a lower layer (or pass it in), used at [`src/entity_creation.rs:1102`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/entity_creation.rs#L1102). Removes the `entity_creation -> command` dependency. *Size: one file.*
- Move `app::QSelectCondition`, `app::QSelectOp` to a lower layer (or pass it in), used at [`src/filter/qselect.rs:11`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/filter/qselect.rs#L11). Removes the `filter -> app` dependency. *Size: one file.*
- Move `io::xref_model::wildcard_match_with_digits` to a lower layer (or pass it in), used at [`src/filter/compare.rs:51`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/filter/compare.rs#L51). Removes the `filter -> io` dependency. *Size: one file.*
- Move `cli::low_memory_viewing` to a lower layer (or pass it in), used at [`src/io/mod.rs:545`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/io/mod.rs#L545). Removes the `io -> cli` dependency. *Size: one file.*
- Move `modules::draw::modify::explode::bake_dimension_blocks` to a lower layer (or pass it in), used at [`src/io/mod.rs:2926`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/io/mod.rs#L2926). Removes the `io -> modules` dependency. *Size: one file.*
- Move `modules::registry`, `modules::CadModule` to a lower layer (or pass it in), used at [`src/plugin/registry.rs:6`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/plugin/registry.rs#L6). Removes the `plugin -> modules` dependency. *Size: one file.*
- Move `plugin::entity_labels::native_edit_disabled` to a lower layer (or pass it in), used at [`src/scene/mod.rs:8610`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/scene/mod.rs#L8610). Removes the `scene -> plugin` dependency. *Size: one file.*
- Move `command::DimensionAssociationSource`, `command::TangentObject` to a lower layer (or pass it in), used at [`src/snap.rs:14`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/snap.rs#L14). Removes the `snap -> command` dependency. *Size: one file.*
- Move `scene::model::image_model::register_source`, `scene::model::image_model::has_source` to a lower layer (or pass it in), used at [`src/sys.rs:413`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/sys.rs#L413). Removes the `sys -> scene` dependency. *Size: one file.*

### Replace a panic in file import or export

25 places in `src/io` stop the app if their assumption fails. Where the value comes from a file, return an error instead and add a test with a file that triggers it. *Size: a few lines each.*

- [`src/io/crs.rs:154`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/io/crs.rs#L154)
- [`src/io/dsd.rs:139`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/io/dsd.rs#L139)
- [`src/io/mod.rs:3073`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/io/mod.rs#L3073)
- [`src/io/mod.rs:3075`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/io/mod.rs#L3075)
- [`src/io/paper_catalog.rs:524`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/io/paper_catalog.rs#L524)
- [`src/io/pdf_compact.rs:339`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/io/pdf_compact.rs#L339)
- [`src/io/pdf_compact.rs:339`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/io/pdf_compact.rs#L339)
- [`src/io/plot_style.rs:49`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/io/plot_style.rs#L49)
- [`src/io/plot_style.rs:81`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/io/plot_style.rs#L81)
- [`src/io/save_audit.rs:25`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/io/save_audit.rs#L25)
- …and 15 more (`python3 scripts/health.py measure` lists them all)

### Document an unsafe block

Add a `// SAFETY:` comment saying why the block is sound (for an `unsafe fn`, a `# Safety` doc section). *Size: comments only.*

- [`src/input/spacemouse/navlib.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/input/spacemouse/navlib.rs): 24 (first at line 102)
- [`src/io/print_to_printer.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/io/print_to_printer.rs): 22 (first at line 218)
- [`src/app/control/spellcheck.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/app/control/spellcheck.rs): 12 (first at line 129)
- [`src/input/spacemouse/raw_input.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/input/spacemouse/raw_input.rs): 11 (first at line 35)
- [`src/io/file_association.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/io/file_association.rs): 11 (first at line 192)
- [`src/bin/ocs_launcher.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/bin/ocs_launcher.rs): 5 (first at line 101)
- [`src/entities/field.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/entities/field.rs): 4 (first at line 442)
- [`src/input/spacemouse/worker.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/input/spacemouse/worker.rs): 4 (first at line 13)

### Apply an automatic clippy fix

These warnings have a fix clippy can apply. One lint per pull request keeps the diff easy to review: `cargo clippy --fix --workspace --all-targets -- -A clippy::all -W <lint>`, then check the diff. *Size: mechanical.*

| Lint | Fixable warnings |
| --- | ---: |
| `clippy::chunks_exact_to_as_chunks` | 117 |
| `clippy::useless_conversion` | 27 |
| `clippy::unnecessary_cast` | 19 |
| `clippy::items_after_test_module` | 17 |
| `clippy::unnecessary_lazy_evaluations` | 12 |
| `clippy::needless_borrow` | 12 |
| `clippy::cloned_ref_to_slice_refs` | 12 |
| `clippy::bool_assert_comparison` | 11 |
| `clippy::collapsible_match` | 10 |
| `clippy::needless_return` | 9 |

### Add tests here

Core-layer files with the most lines no test runs, weighted by how often the file changed in the last 28 days, so a test here protects code that is actively changing. *Size: one test or more.*

| File | Lines not run by tests | Coverage | Changes in 28 days |
| --- | ---: | ---: | ---: |
| [`src/scene/mod.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/scene/mod.rs) | 1,909 | 78.7% | 187 |
| [`src/entities/table.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/entities/table.rs) | 1,740 | 65.5% | 34 |
| [`src/entities/civil.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/entities/civil.rs) | 1,662 | 4.0% | 25 |
| [`src/command.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/command.rs) | 518 | 66.8% | 81 |
| [`src/entities/multileader.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/entities/multileader.rs) | 1,060 | 55.8% | 32 |
| [`src/scene/modify.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/scene/modify.rs) | 1,256 | 53.4% | 26 |
| [`src/io/mod.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/io/mod.rs) | 451 | 76.1% | 54 |
| [`src/entities/extended.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/entities/extended.rs) | 2,190 | 2.6% | 10 |
| [`src/io/pdf_export.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/io/pdf_export.rs) | 534 | 79.5% | 40 |
| [`src/scene/convert/tess.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/scene/convert/tess.rs) | 682 | 63.7% | 30 |

**No tests yet:** 41 core-layer files are not run by any test. The largest:

- [`src/modules/annotate/text_edit.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/modules/annotate/text_edit.rs): 842 lines
- [`src/entities/mesh_edit.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/entities/mesh_edit.rs): 686 lines
- [`src/modules/model/polysolid_cmd.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/modules/model/polysolid_cmd.rs): 463 lines
- [`src/modules/annotate/dim_cmd.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/modules/annotate/dim_cmd.rs): 434 lines
- [`src/modules/model/solidedit_cmd.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/modules/model/solidedit_cmd.rs): 388 lines
- [`src/modules/draw/draw/face3d.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/modules/draw/draw/face3d.rs): 377 lines
- [`src/modules/insert/pdf_clip.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/modules/insert/pdf_clip.rs): 322 lines
- [`src/modules/annotate/count_cmd.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/modules/annotate/count_cmd.rs): 319 lines

### Discuss splitting a long function

Larger work: propose a split in a discussion first.

- `update_inner` in [`src/app/update/dispatch.rs:4`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/app/update/dispatch.rs#L4): 15,156 lines
- `dispatch_styleprops` in [`src/app/commands/styleprops.rs:68`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/app/commands/styleprops.rs#L68): 4,598 lines
- `control_ui_action` in [`src/app/control/actions.rs:1904`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/app/control/actions.rs#L1904): 3,553 lines
- `dispatch_draw` in [`src/app/commands/draw.rs:4`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/app/commands/draw.rs#L4): 3,432 lines
- `view_main` in [`src/app/view/mod.rs:897`](https://github.com/HakanSeven12/OpenCADStudio/blob/8bed4f27f7b1c7d24434fcd2167428254d968f59/src/app/view/mod.rs#L897): 3,246 lines

## History

| Measure | main@8bed4f27f | v2026.47 |
| --- | ---: | ---: |
| Upward dependencies (files) | 199 | 196 |
| Upward module pairs | 32 | 32 |
| Modules that use each other | 26 | 26 |
| Files over 3,000 lines | 62 | 60 |
| Functions over 150 lines | 586 | 553 |
| Top-level Message variants | — | — |
| unwrap/expect/panic! in production code | 671 | 663 |
| unwrap/expect/panic! in file import and export (src/io) | 25 | 15 |
| unsafe without a SAFETY note | 109 | 108 |
| Clippy warnings | 1,152 | 29 |
| Compiler warnings | 203 | 3 |
| Files rustfmt would change | 546 | 394 |
| Line coverage of the core layers (%) | 62.8 | 62.1 |
| Test functions (#[test]) | 8,617 | 7,830 |
| RustSec advisories in dependencies | 19 | 36 |
| Crates in the dependency tree | 851 | 809 |

## Why these measures

- **Upward dependencies (files)**: Lower layers that do not reach up can be built, tested and reused without the app.
- **Upward module pairs**: Each pair is a place where a lower layer depends on a higher one.
- **Modules that use each other**: Two modules that depend on each other change together and cannot be understood apart.
- **Files over 3,000 lines**: Large files are hard to review and collect merge conflicts.
- **Functions over 150 lines**: Long functions are hard to test and to change safely.
- **Top-level Message variants**: One enum for every event couples all features to the app module.
- **unwrap/expect/panic! in production code**: A panic closes the app and can lose unsaved work; returning an error lets the user recover.
- **unwrap/expect/panic! in file import and export (src/io)**: A damaged or unusual drawing, or a failed export, should give an error message, never a crash.
- **unsafe without a SAFETY note**: A SAFETY note records why the code is sound, so later changes keep it sound.
- **Clippy warnings**: Clippy's default lints catch common mistakes and unclear code.
- **Compiler warnings**: With zero warnings, a new one is noticed.
- **Files rustfmt would change**: One format means diffs show only real changes.
- **Line coverage of the core layers (%)**: Every line a test runs is a line a change cannot silently break.
- **Test functions (#[test])**: Tests let contributors change code without fear of breaking it.
- **RustSec advisories in dependencies**: Known vulnerable or unmaintained crates.
- **Crates in the dependency tree**: Each crate adds build time and supply-chain risk.
