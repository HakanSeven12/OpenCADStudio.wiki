# Code Health

Measured at v2026.47 (`8e5f39f6e`), 2026-11-22. Rebuilt on every release from the code; nothing here is edited by hand.

**How to help:** pick a task under *Pick up a cleanup*; check the *Code health* section in your pull request's checks summary, which shows what your change improves; read [how this is measured](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md).

## Scorecard

### Structure

| Measure | Now | Since last release | Next milestone | Trend | Long-term |
| --- | ---: | --- | --- | --- | ---: |
| [Upward dependencies (files)](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/RULES.md) | 196 | — | worse than the baseline (180) |  | 0 |
| [Upward module pairs](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/RULES.md) | 32 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 16 |  | 0 |
| [Modules that use each other](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#modules-that-use-each-other) | 26 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 13 |  | 0 |
| [Files over 3,000 lines](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#size) | 60 | — | worse than the baseline (59) |  | 0 |
| [Functions over 150 lines](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#size) | 553 | — | worse than the baseline (532) |  | 0 |
| [Top-level Message variants](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#size) | — | — |  |  | lower |

### Robustness

| Measure | Now | Since last release | Next milestone | Trend | Long-term |
| --- | ---: | --- | --- | --- | ---: |
| [unwrap/expect/panic! in production code](https://doc.rust-lang.org/book/ch09-03-to-panic-or-not-to-panic.html) | 663 | — | `▱▱▱▱▱▱▱▱▱▱` 2% to 335 |  | lower |
| [unwrap/expect/panic! in file import and export (src/io)](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#robustness) | 15 | — | worse than the baseline (8) |  | 0 |
| [unsafe without a SAFETY note](https://rust-lang.github.io/rust-clippy/master/index.html#undocumented_unsafe_blocks) | 108 | — | worse than the baseline (105) |  | 0 |

### Hygiene

| Measure | Now | Since last release | Next milestone | Trend | Long-term |
| --- | ---: | --- | --- | --- | ---: |
| [Clippy warnings](https://doc.rust-lang.org/clippy/) | 29 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 14 |  | 0 |
| [Compiler warnings](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#hygiene) | 3 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 1 |  | 0 |
| [Files rustfmt would change](https://github.com/rust-lang/rustfmt) | 394 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 197 |  | 0 |

### Tests & dependencies

| Measure | Now | Since last release | Next milestone | Trend | Long-term |
| --- | ---: | --- | --- | --- | ---: |
| [Line coverage of the core layers (%)](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#coverage) | 62.1 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 67.1 |  | 100 |
| [Test functions (#[test])](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#tests-and-dependencies) | 7,830 | — | `▰▰▰▰▰▱▱▱▱▱` 45% to 8,241 |  | higher |
| [RustSec advisories in dependencies](https://rustsec.org/) | 36 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 18 |  | 0 |
| [Crates in the dependency tree](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#tests-and-dependencies) | 809 | — | keep at or below 809 |  | lower |

### Coverage by layer

Line coverage of production code in each core layer (test code, generated files and the [excluded paths](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/health-goals.json) are left out).

| Layer | Coverage | Lines not run by tests | Since last release | Trend |
| --- | ---: | ---: | --- | --- |
| 0 Foundations | 61.3% | 541 | — |  |
| 1 Drawing model and geometry | 53.8% | 22,865 | — |  |
| 2 File formats and rendering | 73.4% | 33,550 | — |  |
| 3 Tool contract and plugin runtime | 63.6% | 1,217 | — |  |
| 4 Features (modules) | 49.8% | 41,538 | — |  |

## Thanks

Contributors whose merged work improved a measure in this release, in alphabetical order:

- [antonio42ch](https://github.com/antonio42ch): test functions (#[test]) +9 ([#3297](https://github.com/HakanSeven12/OpenCADStudio/pull/3297))
- [assamaral](https://github.com/assamaral): test functions (#[test]) +4 ([#3083](https://github.com/HakanSeven12/OpenCADStudio/pull/3083), [#3451](https://github.com/HakanSeven12/OpenCADStudio/pull/3451))
- [BjornFidder](https://github.com/BjornFidder): test functions (#[test]) +2 ([#3177](https://github.com/HakanSeven12/OpenCADStudio/pull/3177), [#3245](https://github.com/HakanSeven12/OpenCADStudio/pull/3245))
- [CiberNin](https://github.com/CiberNin): test functions (#[test]) +2 ([#3359](https://github.com/HakanSeven12/OpenCADStudio/pull/3359))
- [DmitriG372](https://github.com/DmitriG372): test functions (#[test]) +2 ([#3449](https://github.com/HakanSeven12/OpenCADStudio/pull/3449), [#3448](https://github.com/HakanSeven12/OpenCADStudio/pull/3448))
- [emrahoksak](https://github.com/emrahoksak): test functions (#[test]) +11 ([#3278](https://github.com/HakanSeven12/OpenCADStudio/pull/3278), [#3362](https://github.com/HakanSeven12/OpenCADStudio/pull/3362), [#3366](https://github.com/HakanSeven12/OpenCADStudio/pull/3366), [#3387](https://github.com/HakanSeven12/OpenCADStudio/pull/3387))
- [ftaski](https://github.com/ftaski): test functions (#[test]) +14 ([#3319](https://github.com/HakanSeven12/OpenCADStudio/pull/3319), [#3345](https://github.com/HakanSeven12/OpenCADStudio/pull/3345), [#3349](https://github.com/HakanSeven12/OpenCADStudio/pull/3349), 1 direct commit)
- [HakanSeven12](https://github.com/HakanSeven12): test functions (#[test]) +1,013; upward module pairs −1; upward dependencies (files) −1; functions over 150 lines −5; top-level Message variants −2 (15 direct commits)
- [insanedps](https://github.com/insanedps): test functions (#[test]) +90 ([#3121](https://github.com/HakanSeven12/OpenCADStudio/pull/3121), [#3168](https://github.com/HakanSeven12/OpenCADStudio/pull/3168), [#3169](https://github.com/HakanSeven12/OpenCADStudio/pull/3169), [#3172](https://github.com/HakanSeven12/OpenCADStudio/pull/3172), [#3173](https://github.com/HakanSeven12/OpenCADStudio/pull/3173), [#3174](https://github.com/HakanSeven12/OpenCADStudio/pull/3174), [#3175](https://github.com/HakanSeven12/OpenCADStudio/pull/3175), [#3224](https://github.com/HakanSeven12/OpenCADStudio/pull/3224), and 19 more)
- [jespinolao](https://github.com/jespinolao): test functions (#[test]) +189; functions over 150 lines −1 ([#3133](https://github.com/HakanSeven12/OpenCADStudio/pull/3133), [#3145](https://github.com/HakanSeven12/OpenCADStudio/pull/3145), [#3146](https://github.com/HakanSeven12/OpenCADStudio/pull/3146), [#3156](https://github.com/HakanSeven12/OpenCADStudio/pull/3156), [#3153](https://github.com/HakanSeven12/OpenCADStudio/pull/3153), [#3160](https://github.com/HakanSeven12/OpenCADStudio/pull/3160), [#3186](https://github.com/HakanSeven12/OpenCADStudio/pull/3186), [#3262](https://github.com/HakanSeven12/OpenCADStudio/pull/3262), and 13 more)
- [KarimJerbi](https://github.com/KarimJerbi): test functions (#[test]) +140; files over 3,000 lines −4 (73 direct commits)
- [MarcelP102](https://github.com/MarcelP102): test functions (#[test]) +40 ([#3358](https://github.com/HakanSeven12/OpenCADStudio/pull/3358))
- [megabrain-agent](https://github.com/megabrain-agent): test functions (#[test]) +2 ([#3250](https://github.com/HakanSeven12/OpenCADStudio/pull/3250))
- [ramox81](https://github.com/ramox81): unwrap/expect/panic! in production code −1; test functions (#[test]) +5; top-level Message variants −9; functions over 150 lines −1 ([#3104](https://github.com/HakanSeven12/OpenCADStudio/pull/3104), [#3157](https://github.com/HakanSeven12/OpenCADStudio/pull/3157), [#3178](https://github.com/HakanSeven12/OpenCADStudio/pull/3178), [#3229](https://github.com/HakanSeven12/OpenCADStudio/pull/3229), [#3242](https://github.com/HakanSeven12/OpenCADStudio/pull/3242))
- [schoeller](https://github.com/schoeller): test functions (#[test]) +52 ([#3389](https://github.com/HakanSeven12/OpenCADStudio/pull/3389), [#3440](https://github.com/HakanSeven12/OpenCADStudio/pull/3440), [#3442](https://github.com/HakanSeven12/OpenCADStudio/pull/3442), [#3413](https://github.com/HakanSeven12/OpenCADStudio/pull/3413))
- [surfcu](https://github.com/surfcu): test functions (#[test]) +1 ([#3423](https://github.com/HakanSeven12/OpenCADStudio/pull/3423))
- [travisjhughes](https://github.com/travisjhughes): test functions (#[test]) +346; unwrap/expect/panic! in production code −55; functions over 150 lines −3 ([#3071](https://github.com/HakanSeven12/OpenCADStudio/pull/3071), [#3075](https://github.com/HakanSeven12/OpenCADStudio/pull/3075), [#3079](https://github.com/HakanSeven12/OpenCADStudio/pull/3079), [#3080](https://github.com/HakanSeven12/OpenCADStudio/pull/3080), [#3081](https://github.com/HakanSeven12/OpenCADStudio/pull/3081), [#3085](https://github.com/HakanSeven12/OpenCADStudio/pull/3085), [#3087](https://github.com/HakanSeven12/OpenCADStudio/pull/3087), [#3114](https://github.com/HakanSeven12/OpenCADStudio/pull/3114), and 51 more)
- [yztink](https://github.com/yztink): test functions (#[test]) +4 ([#3092](https://github.com/HakanSeven12/OpenCADStudio/pull/3092), [#3438](https://github.com/HakanSeven12/OpenCADStudio/pull/3438))

## Pick up a cleanup

### Remove a whole upward dependency

Each of these is the only use of a higher module by a lower one. Moving the item to a lower module (or passing it in) removes the dependency. Pure moves are easiest to review.

- Move `ui::overlay::TRACKING_DASH_PX` to a lower layer (or pass it in), used at [`src/command.rs:1085`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/command.rs#L1085). Removes the `command -> ui` dependency. *Size: one file.*
- Move `ui::window::table_cell_dialog::FORMAT_KINDS` to a lower layer (or pass it in), used at [`src/entities/table.rs:6362`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/entities/table.rs#L6362). Removes the `entities -> ui` dependency. *Size: one file.*
- Move `command::WorkingPlane` to a lower layer (or pass it in), used at [`src/entity_creation.rs:1025`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/entity_creation.rs#L1025). Removes the `entity_creation -> command` dependency. *Size: one file.*
- Move `app::QSelectCondition`, `app::QSelectOp` to a lower layer (or pass it in), used at [`src/filter/qselect.rs:11`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/filter/qselect.rs#L11). Removes the `filter -> app` dependency. *Size: one file.*
- Move `io::xref_model::wildcard_match_with_digits` to a lower layer (or pass it in), used at [`src/filter/compare.rs:51`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/filter/compare.rs#L51). Removes the `filter -> io` dependency. *Size: one file.*
- Move `cli::low_memory_viewing` to a lower layer (or pass it in), used at [`src/io/mod.rs:532`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/io/mod.rs#L532). Removes the `io -> cli` dependency. *Size: one file.*
- Move `modules::draw::modify::explode::bake_dimension_blocks` to a lower layer (or pass it in), used at [`src/io/mod.rs:2716`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/io/mod.rs#L2716). Removes the `io -> modules` dependency. *Size: one file.*
- Move `modules::registry`, `modules::CadModule` to a lower layer (or pass it in), used at [`src/plugin/registry.rs:6`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/plugin/registry.rs#L6). Removes the `plugin -> modules` dependency. *Size: one file.*
- Move `plugin::entity_labels::native_edit_disabled` to a lower layer (or pass it in), used at [`src/scene/mod.rs:8488`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/scene/mod.rs#L8488). Removes the `scene -> plugin` dependency. *Size: one file.*
- Move `command::DimensionAssociationSource`, `command::TangentObject` to a lower layer (or pass it in), used at [`src/snap.rs:14`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/snap.rs#L14). Removes the `snap -> command` dependency. *Size: one file.*
- Move `io::host_bridge::is_embed_mode`, `io::host_bridge::emit_dirty` to a lower layer (or pass it in), used at [`src/sys.rs:139`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/sys.rs#L139). Removes the `sys -> io` dependency. *Size: one file.*
- Move `scene::model::image_model::register_source`, `scene::model::image_model::has_source` to a lower layer (or pass it in), used at [`src/sys.rs:412`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/sys.rs#L412). Removes the `sys -> scene` dependency. *Size: one file.*

### Replace a panic in file import or export

15 places in `src/io` stop the app if their assumption fails. Where the value comes from a file, return an error instead and add a test with a file that triggers it. *Size: a few lines each.*

- [`src/io/crs.rs:154`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/io/crs.rs#L154)
- [`src/io/paper_catalog.rs:524`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/io/paper_catalog.rs#L524)
- [`src/io/plot_style.rs:49`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/io/plot_style.rs#L49)
- [`src/io/plot_style.rs:81`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/io/plot_style.rs#L81)
- [`src/io/save_audit.rs:25`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/io/save_audit.rs#L25)
- [`src/io/save_audit.rs:50`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/io/save_audit.rs#L50)
- [`src/io/save_audit.rs:54`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/io/save_audit.rs#L54)
- [`src/io/save_audit.rs:75`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/io/save_audit.rs#L75)
- [`src/io/save_audit.rs:130`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/io/save_audit.rs#L130)
- [`src/io/save_audit.rs:135`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/io/save_audit.rs#L135)
- …and 5 more (`python3 scripts/health.py measure` lists them all)

### Document an unsafe block

Add a `// SAFETY:` comment saying why the block is sound (for an `unsafe fn`, a `# Safety` doc section). *Size: comments only.*

- [`src/input/spacemouse/navlib.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/input/spacemouse/navlib.rs): 24 (first at line 102)
- [`src/io/print_to_printer.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/io/print_to_printer.rs): 22 (first at line 218)
- [`src/app/control/spellcheck.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/app/control/spellcheck.rs): 12 (first at line 129)
- [`src/input/spacemouse/raw_input.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/input/spacemouse/raw_input.rs): 11 (first at line 35)
- [`src/io/file_association.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/io/file_association.rs): 11 (first at line 192)
- [`src/bin/ocs_launcher.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/bin/ocs_launcher.rs): 5 (first at line 101)
- [`src/entities/field.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/entities/field.rs): 4 (first at line 442)
- [`src/input/spacemouse/worker.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/input/spacemouse/worker.rs): 4 (first at line 13)

### Apply an automatic clippy fix

These warnings have a fix clippy can apply. One lint per pull request keeps the diff easy to review: `cargo clippy --fix --workspace --all-targets -- -A clippy::all -W <lint>`, then check the diff. *Size: mechanical.*

| Lint | Fixable warnings |
| --- | ---: |
| `clippy::manual_is_multiple_of` | 2 |
| `clippy::unnecessary_map_or` | 2 |
| `clippy::excessive_precision` | 1 |
| `clippy::needless_return` | 1 |
| `clippy::chunks_exact_to_as_chunks` | 1 |
| `clippy::bind_instead_of_map` | 1 |
| `clippy::manual_contains` | 1 |
| `clippy::items_after_test_module` | 1 |
| `clippy::manual_range_contains` | 1 |

### Add tests here

Core-layer files with the most lines no test runs, weighted by how often the file changed in the last 28 days, so a test here protects code that is actively changing. *Size: one test or more.*

| File | Lines not run by tests | Coverage | Changes in 28 days |
| --- | ---: | ---: | ---: |
| [`src/scene/mod.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/scene/mod.rs) | 1,869 | 78.9% | 190 |
| [`src/entities/table.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/entities/table.rs) | 1,740 | 65.5% | 35 |
| [`src/command.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/command.rs) | 486 | 65.8% | 81 |
| [`src/scene/modify.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/scene/modify.rs) | 1,259 | 52.8% | 30 |
| [`src/entities/multileader.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/entities/multileader.rs) | 1,060 | 55.8% | 35 |
| [`src/entities/civil.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/entities/civil.rs) | 1,606 | 4.0% | 19 |
| [`src/io/mod.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/io/mod.rs) | 536 | 70.4% | 50 |
| [`src/entities/extended.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/entities/extended.rs) | 2,170 | 2.6% | 10 |
| [`src/scene/entity.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/scene/entity.rs) | 363 | 88.9% | 59 |
| [`src/scene/convert/tess.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/scene/convert/tess.rs) | 668 | 64.1% | 30 |

**No tests yet:** 38 core-layer files are not run by any test. The largest:

- [`src/modules/annotate/text_edit.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/modules/annotate/text_edit.rs): 842 lines
- [`src/modules/model/polysolid_cmd.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/modules/model/polysolid_cmd.rs): 463 lines
- [`src/modules/annotate/dim_cmd.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/modules/annotate/dim_cmd.rs): 434 lines
- [`src/modules/model/solidedit_cmd.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/modules/model/solidedit_cmd.rs): 388 lines
- [`src/modules/draw/draw/face3d.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/modules/draw/draw/face3d.rs): 377 lines
- [`src/modules/insert/pdf_clip.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/modules/insert/pdf_clip.rs): 322 lines
- [`src/modules/annotate/count_cmd.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/modules/annotate/count_cmd.rs): 319 lines
- [`src/modules/insert/pc_crop.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/modules/insert/pc_crop.rs): 289 lines

### Discuss splitting a long function

Larger work: propose a split in a discussion first.

- `update_inner` in [`src/app/update/dispatch.rs:4`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/app/update/dispatch.rs#L4): 14,897 lines
- `dispatch_styleprops` in [`src/app/commands/styleprops.rs:68`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/app/commands/styleprops.rs#L68): 4,579 lines
- `dispatch_draw` in [`src/app/commands/draw.rs:4`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/app/commands/draw.rs#L4): 3,444 lines
- `control_ui_action` in [`src/app/control/actions.rs:1880`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/app/control/actions.rs#L1880): 3,382 lines
- `view_main` in [`src/app/view/mod.rs:810`](https://github.com/HakanSeven12/OpenCADStudio/blob/8e5f39f6ee0468a7e29260d57b5390d7d01207e8/src/app/view/mod.rs#L810): 3,170 lines

## History

| Measure | v2026.47 |
| --- | ---: |
| Upward dependencies (files) | 196 |
| Upward module pairs | 32 |
| Modules that use each other | 26 |
| Files over 3,000 lines | 60 |
| Functions over 150 lines | 553 |
| Top-level Message variants | — |
| unwrap/expect/panic! in production code | 663 |
| unwrap/expect/panic! in file import and export (src/io) | 15 |
| unsafe without a SAFETY note | 108 |
| Clippy warnings | 29 |
| Compiler warnings | 3 |
| Files rustfmt would change | 394 |
| Line coverage of the core layers (%) | 62.1 |
| Test functions (#[test]) | 7,830 |
| RustSec advisories in dependencies | 36 |
| Crates in the dependency tree | 809 |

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
