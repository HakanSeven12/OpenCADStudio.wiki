# Code Health

Measured at v2026.51 (`ea0f51e65`), 2026-12-14. Rebuilt on every release from the code; nothing here is edited by hand.

**How to help:** pick a task under *Pick up a cleanup*; check the *Code health* section in your pull request's checks summary, which shows what your change improves; read [how this is measured](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md).

## Scorecard

### Structure

1 of 9 improved since v2026.49.

| Measure | Now | Since last release | Next milestone | Trend | Long-term |
| --- | ---: | --- | --- | --- | ---: |
| [Upward dependencies (files)](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/RULES.md) | 0 | no change | reached the target | ██▂▁▁ | 0 |
| [Upward module pairs](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/RULES.md) | 0 | no change | reached the target | ██▁▁▁ | 0 |
| [Modules that use each other](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#modules-that-use-each-other) | 1 | better (-5) | `▰▰▰▰▱▱▱▱▱▱` 38% to 0 | ██▄▂▁ | 0 |
| [Files over 3,000 lines](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#size) | 76 | worse (+8) | worse than the baseline (59) | ▁▂▁▅█ | 0 |
| [Functions over 150 lines](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#size) | 687 | worse (+35) | worse than the baseline (532) | ▁▃▃▆█ | 0 |
| [Top-level Message variants](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#size) | 198 | worse (+7) | `▰▰▰▰▰▰▰▰▱▱` 76% to 159 | ▁█ | lower |
| [Process-wide mutable statics](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#process-wide-state) | 332 | worse (+28) | worse than the baseline (320) | ▅▁█ | lower |
| [thread_local! blocks](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#process-wide-state) | 122 | worse (+10) | worse than the baseline (76) | ▁▆█ | lower |
| [String match arms in src/app/commands](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#string-arms) | 840 | — | `▱▱▱▱▱▱▱▱▱▱` 3% to 425 |  | lower |

### Robustness

0 of 4 improved since v2026.49.

| Measure | Now | Since last release | Next milestone | Trend | Long-term |
| --- | ---: | --- | --- | --- | ---: |
| [unwrap/expect/panic! in production code](https://doc.rust-lang.org/book/ch09-03-to-panic-or-not-to-panic.html) | 679 | worse (+24) | worse than the baseline (671) | ▃▆▅▁█ | lower |
| [unwrap/expect/panic! in file import and export (io module)](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#robustness) | 13 | worse (+3) | worse than the baseline (8) | ▅█▁▄▅ | 0 |
| [Direct file reads (fs::read, File::open, ...)](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#direct-file-reads) | 123 | — | `▱▱▱▱▱▱▱▱▱▱` 0% to 61 |  | lower |
| [unsafe without a SAFETY note](https://rust-lang.github.io/rust-clippy/master/index.html#undocumented_unsafe_blocks) | 111 | worse (+5) | worse than the baseline (105) | ▆▇▁▅█ | 0 |

### Hygiene

0 of 3 improved since v2026.49.

| Measure | Now | Since last release | Next milestone | Trend | Long-term |
| --- | ---: | --- | --- | --- | ---: |
| [Clippy warnings](https://doc.rust-lang.org/clippy/) | 251 | worse (+221) | worse than the baseline (29) | ▁██▁▂ | 0 |
| [Compiler warnings](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#hygiene) | 5 | worse (+5) | worse than the baseline (3) | ▁██▁▁ | 0 |
| [Files rustfmt would change](https://github.com/rust-lang/rustfmt) | 1,596 | worse (+178) | worse than the baseline (394) | ▁▂▃▇█ | 0 |

### Tests & dependencies

3 of 4 improved since v2026.49.

| Measure | Now | Since last release | Next milestone | Trend | Long-term |
| --- | ---: | --- | --- | --- | ---: |
| [Line coverage of the core layers (%)](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#coverage) | 67.5 | better (+2.1) | `▰▱▱▱▱▱▱▱▱▱` 8% to 72.1 | ▁▂▃▅█ | 100 |
| [Test functions (#[test])](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#tests-and-dependencies) | 11,099 | better (+1,675) | `▰▱▱▱▱▱▱▱▱▱` 12% to 12,065 | ▁▃▃▄█ | higher |
| [RustSec advisories in dependencies](https://rustsec.org/) | 26 | worse (+6) | `▰▰▰▰▰▰▱▱▱▱` 56% to 18 | █▁▁▁▄ | 0 |
| [Crates in the dependency tree](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#tests-and-dependencies) | 857 | better (-2) | above the baseline (809) | ▁▇▇██ | lower |

### Coverage by layer

Line coverage of production code in each core layer (test code, generated files and the [excluded paths](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/health-goals.json) are left out).

| Layer | Coverage | Lines not run by tests | Since last release | Trend |
| --- | ---: | ---: | --- | --- |
| 0 Foundations | 70.2% | 14,393 | better (+4.5) | ▃▁▂▅█ |
| 1 Drawing model and geometry | 61.2% | 26,850 | better (+3.2) | ▁▁▄▅█ |
| 2 File formats and rendering | 77.6% | 29,419 | better (+0.8) | ▁▄▅▇█ |
| 3 Tool contract and plugin runtime | 77.7% | 2,424 | better (+1.3) | ▁▁█▇█ |
| 4 Features (modules) | 55.9% | 43,081 | better (+1.8) | ▂▁▁▆█ |

## Crate readiness

The crates planned in [TARGET.md](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/TARGET.md), lowest first. A crate can move out of the root package when its modules use nothing that is neither in the crate nor in a crate below it. Test code is counted apart: the tests move with their crate. Unlike the upward dependencies, this also counts `ui` using `app::Message`, items in the crate root and the exported macros.

| Crate | Modules | Production code | Test code |
| --- | --- | --- | --- |
| `ocs_base` | `par`, `perf`, `i18n`, `config`, `network`, `wildcard`, `xml_depth`, `schema_validation`, `sys`, `sysinfo`, `paths`, `icon_assets`, `text_match` | ready | ready |
| `ocs_model` | `entities`, `parametric`, `filter`, `calc`, `display`, `text`, `catalog`, `media` | ready | ready |
| `ocs_ifc` | `ifc_plan` | ready | ready |
| `ocs_io` | `io` | ready | ready |
| `ocs_session` | — | no modules yet | no modules yet |
| `ocs_render` | `scene`, `gpu_backend`, `snap` | ready | ready |
| `ocs_commands` | `command`, `plugin_catalog`, `modules`, `entity_creation`, `loader`, `output` | ready | ready |
| `ocs_ui` | `ui`, `input` | ready | ready |

## Process-wide state

State held for the whole process, by module: statics whose value can change after start (atomics, mutexes, `OnceLock`, cells) and `thread_local!` blocks. Step 3 of [TARGET.md](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/TARGET.md) moves it into the session or the app state.

| Module | Mutable statics | `thread_local!` blocks | For example |
| --- | ---: | ---: | --- |
| `modules` | 52 | 28 | [`crates/ocs_commands/src/modules/annotate/extraction_catalog.rs:20`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_commands/src/modules/annotate/extraction_catalog.rs#L20) |
| `app` | 47 | 17 | [`src/app/alt_code.rs:144`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/src/app/alt_code.rs#L144) |
| `ui` | 35 | 29 | [`crates/ocs_ui/src/ui/command_line.rs:2446`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_ui/src/ui/command_line.rs#L2446) |
| `scene` | 41 | 13 | [`crates/ocs_render/src/scene/analysis.rs:27`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_render/src/scene/analysis.rs#L27) |
| `text` | 38 | 7 | [`crates/ocs_model/src/text/font_repo.rs:22`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_model/src/text/font_repo.rs#L22) |
| `entities` | 15 | 15 | [`crates/ocs_model/src/entities/civil.rs:50`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_model/src/entities/civil.rs#L50) |
| `io` | 24 | 3 | [`crates/ocs_io/src/io/backup.rs:9`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_io/src/io/backup.rs#L9) |
| `media` | 18 | 0 | [`crates/ocs_model/src/media/image_source.rs:45`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_model/src/media/image_source.rs#L45) |
| `sys` | 14 | 3 | [`crates/ocs_base/src/sys/clipboard_svg.rs:445`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_base/src/sys/clipboard_svg.rs#L445) |
| `perf` | 12 | 0 | [`crates/ocs_base/src/perf.rs:15`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_base/src/perf.rs#L15) |
| `i18n` | 5 | 3 | [`crates/ocs_base/src/i18n.rs:262`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_base/src/i18n.rs#L262) |
| `catalog` | 7 | 0 | [`crates/ocs_model/src/catalog/linetypes.rs:132`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_model/src/catalog/linetypes.rs#L132) |
| `display` | 5 | 1 | [`crates/ocs_model/src/display/hatch_patterns.rs:27`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_model/src/display/hatch_patterns.rs#L27) |
| `output` | 4 | 0 | [`crates/ocs_commands/src/output/plot_device.rs:214`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_commands/src/output/plot_device.rs#L214) |
| `config` | 2 | 0 | [`crates/ocs_base/src/config.rs:34`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_base/src/config.rs#L34) |
| `input` | 2 | 0 | [`crates/ocs_ui/src/input/trackpad.rs:92`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_ui/src/input/trackpad.rs#L92) |
| `rest` | 2 | 0 | [`src/rest.rs:38`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/src/rest.rs#L38) |
| `schema_validation` | 2 | 0 | [`crates/ocs_base/src/schema_validation.rs:44`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_base/src/schema_validation.rs#L44) |
| `src/bin/ocs_launcher.rs` | 2 | 0 | [`src/bin/ocs_launcher.rs:46`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/src/bin/ocs_launcher.rs#L46) |
| `annotative` | 0 | 1 | [`crates/ocs_session/src/annotative.rs:195`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_session/src/annotative.rs#L195) |
| `entity_creation` | 1 | 0 | [`crates/ocs_commands/src/entity_creation.rs:357`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_commands/src/entity_creation.rs#L357) |
| `gpu_backend` | 1 | 0 | [`crates/ocs_render/src/gpu_backend.rs:228`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_render/src/gpu_backend.rs#L228) |
| `par` | 1 | 0 | [`crates/ocs_base/src/par.rs:106`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_base/src/par.rs#L106) |
| `paths` | 1 | 0 | [`crates/ocs_base/src/paths.rs:40`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_base/src/paths.rs#L40) |
| `per_thread` | 0 | 1 | [`crates/ocs_base/src/per_thread.rs:11`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_base/src/per_thread.rs#L11) |
| `snap` | 0 | 1 | [`crates/ocs_render/src/snap.rs:4633`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_render/src/snap.rs#L4633) |
| `sysinfo` | 1 | 0 | [`crates/ocs_base/src/sysinfo.rs:23`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_base/src/sysinfo.rs#L23) |

## Thanks

Contributors whose merged work improved a measure in this release, in alphabetical order:

The thanks list was not computed for this release.

## Pick up a cleanup

### Replace a panic in file import or export

13 places in the `io` module stop the app if their assumption fails. Where the value comes from a file, return an error instead and add a test with a file that triggers it. *Size: a few lines each.*

- [`crates/ocs_io/src/io/dsd.rs:139`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_io/src/io/dsd.rs#L139)
- [`crates/ocs_io/src/io/mod.rs:2596`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_io/src/io/mod.rs#L2596)
- [`crates/ocs_io/src/io/mod.rs:2598`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_io/src/io/mod.rs#L2598)
- [`crates/ocs_io/src/io/pdf_compact.rs:339`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_io/src/io/pdf_compact.rs#L339)
- [`crates/ocs_io/src/io/pdf_compact.rs:339`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_io/src/io/pdf_compact.rs#L339)
- [`crates/ocs_io/src/io/xref/graph.rs:344`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_io/src/io/xref/graph.rs#L344)
- [`crates/ocs_io/src/io/xref/graph.rs:347`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_io/src/io/xref/graph.rs#L347)
- [`crates/ocs_io/src/io/xref/ifc_slice/continuity/storage.rs:174`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_io/src/io/xref/ifc_slice/continuity/storage.rs#L174)
- [`crates/ocs_io/src/io/xref/ifc_slice/continuity/transaction.rs:153`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_io/src/io/xref/ifc_slice/continuity/transaction.rs#L153)
- [`crates/ocs_io/src/io/xref/ifc_slice/continuity/transaction.rs:167`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_io/src/io/xref/ifc_slice/continuity/transaction.rs#L167)
- …and 3 more (`python3 scripts/health.py measure` lists them all)

### Move a file read to a worker

123 direct file reads in production code. A read on the UI thread stops the window while it reads, and a panic in it closes the app. Find where the read runs: if it reads a user's file on the UI thread, move it to `background_task` (`src/app/update/file/mod.rs`) and add a test. A read that already runs on a worker, or reads a small file once at start, can stay. *Size: one read and its result message.*

- [`crates/ocs_io/src/io/file_association.rs:594`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_io/src/io/file_association.rs#L594): 8 reads
- [`src/app/commands/dem_files.rs:15`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/src/app/commands/dem_files.rs#L15): 5 reads
- [`src/app/plugin/external.rs:238`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/src/app/plugin/external.rs#L238): 4 reads
- [`crates/ocs_base/src/sysinfo.rs:73`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_base/src/sysinfo.rs#L73): 4 reads
- [`crates/ocs_model/src/catalog/plot_style.rs:129`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_model/src/catalog/plot_style.rs#L129): 4 reads
- [`crates/ocs_render/src/gpu_backend.rs:174`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_render/src/gpu_backend.rs#L174): 4 reads
- [`src/app/automation.rs:127`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/src/app/automation.rs#L127): 3 reads
- [`src/app/commands/sheet_set.rs:122`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/src/app/commands/sheet_set.rs#L122): 3 reads
- [`src/videos.rs:46`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/src/videos.rs#L46): 3 reads
- [`crates/ocs_io/src/io/edit_lock.rs:49`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_io/src/io/edit_lock.rs#L49): 3 reads
- …and 67 more files (`python3 scripts/health.py measure` lists them all)

### Document an unsafe block

Add a `// SAFETY:` comment saying why the block is sound (for an `unsafe fn`, a `# Safety` doc section). *Size: comments only.*

- [`crates/ocs_ui/src/input/spacemouse/navlib.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_ui/src/input/spacemouse/navlib.rs): 23 (first at line 102)
- [`crates/ocs_commands/src/output/print_to_printer.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_commands/src/output/print_to_printer.rs): 20 (first at line 230)
- [`crates/ocs_io/src/io/file_association.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_io/src/io/file_association.rs): 11 (first at line 193)
- [`crates/ocs_ui/src/input/spacemouse/raw_input.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_ui/src/input/spacemouse/raw_input.rs): 11 (first at line 35)
- [`crates/ocs_ui/src/ui/title_bar/windows.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_ui/src/ui/title_bar/windows.rs): 7 (first at line 89)
- [`src/app/control/spellcheck.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/src/app/control/spellcheck.rs): 6 (first at line 133)
- [`src/bin/ocs_launcher.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/src/bin/ocs_launcher.rs): 5 (first at line 101)
- [`crates/ocs_base/src/sys.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_base/src/sys.rs): 4 (first at line 219)

### Apply an automatic clippy fix

These warnings have a fix clippy can apply. One lint per pull request keeps the diff easy to review: `cargo clippy --fix --workspace --all-targets -- -A clippy::all -W <lint>`, then check the diff. *Size: mechanical.*

| Lint | Fixable warnings |
| --- | ---: |
| `clippy::chunks_exact_to_as_chunks` | 34 |
| `clippy::items_after_test_module` | 6 |
| `clippy::unnecessary_cast` | 5 |
| `clippy::collapsible_match` | 4 |
| `clippy::bool_assert_comparison` | 4 |
| `clippy::unnecessary_map_or` | 3 |
| `clippy::needless_lifetimes` | 3 |
| `clippy::needless_borrow` | 3 |
| `clippy::redundant_closure` | 3 |
| `clippy::option_as_ref_deref` | 3 |

### Add tests here

Core-layer files with the most lines no test runs, weighted by how often the file changed in the last 28 days, so a test here protects code that is actively changing. *Size: one test or more.*

| File | Lines not run by tests | Coverage | Changes in 28 days |
| --- | ---: | ---: | ---: |
| [`crates/ocs_render/src/scene/mod.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_render/src/scene/mod.rs) | 2,230 | 79.1% | 71 |
| [`crates/ocs_model/src/entities/civil.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_model/src/entities/civil.rs) | 1,747 | 23.2% | 33 |
| [`crates/ocs_model/src/entities/table.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_model/src/entities/table.rs) | 1,730 | 70.5% | 25 |
| [`crates/ocs_plugin_api/src/host.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_plugin_api/src/host.rs) | 738 | 33.9% | 47 |
| [`crates/ocs_commands/src/command/mod.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_commands/src/command/mod.rs) | 750 | 61.9% | 35 |
| [`crates/ocs_commands/src/modules/insert/solid3d_cmds.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_commands/src/modules/insert/solid3d_cmds.rs) | 1,162 | 51.5% | 16 |
| [`crates/ocs_plugin_api/src/process.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_plugin_api/src/process.rs) | 783 | 45.2% | 23 |
| [`crates/ocs_model/src/entities/extended.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_model/src/entities/extended.rs) | 2,074 | 9.8% | 8 |
| [`crates/ocs_plugin_api/src/ipc/v4/client.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_plugin_api/src/ipc/v4/client.rs) | 1,031 | 21.2% | 17 |
| [`crates/ocs_render/src/scene/modify.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_render/src/scene/modify.rs) | 984 | 48.4% | 17 |

**No tests yet:** 21 core-layer files are not run by any test. The largest:

- [`crates/ocs_commands/src/modules/annotate/dim_cmd.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_commands/src/modules/annotate/dim_cmd.rs): 462 lines
- [`crates/ocs_geom/src/geom2d/band.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_geom/src/geom2d/band.rs): 393 lines
- [`crates/ocs_solid/src/surfacing.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_solid/src/surfacing.rs): 365 lines
- [`crates/ocs_commands/src/modules/annotate/count_cmd.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_commands/src/modules/annotate/count_cmd.rs): 337 lines
- [`crates/ocs_model/src/entities/view_symbol.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_model/src/entities/view_symbol.rs): 221 lines
- [`crates/ocs_render/src/scene/model/gdi/text.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_render/src/scene/model/gdi/text.rs): 190 lines
- [`crates/ocs_io/src/io/gltf.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_io/src/io/gltf.rs): 163 lines
- [`crates/ocs_geom/src/geom2d/constrained.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_geom/src/geom2d/constrained.rs): 158 lines

### Discuss splitting a long function

Larger work: propose a split in a discussion first.

- `control_ui_action` in [`src/app/control/actions.rs:1993`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/src/app/control/actions.rs#L1993): 4,468 lines
- `view_main` in [`src/app/view/mod.rs:1094`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/src/app/view/mod.rs#L1094): 3,594 lines
- `move_viewport_pointer` in [`src/app/update/viewport/pointer_move.rs:9`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/src/app/update/viewport/pointer_move.rs#L9): 3,115 lines
- `new` in [`crates/ocs_render/src/scene/pipeline/builder.rs:4`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_render/src/scene/pipeline/builder.rs#L4): 2,420 lines
- `view_window` in [`crates/ocs_ui/src/ui/window/options.rs:339`](https://github.com/HakanSeven12/OpenCADStudio/blob/ea0f51e65c546198bba333c95afff016d5f1866f/crates/ocs_ui/src/ui/window/options.rs#L339): 2,263 lines

## History

| Measure | v2026.51 | v2026.49 | v2026.48 | main@8bed4f27f | v2026.47 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Upward dependencies (files) | 0 | 0 | 21 | 199 | 196 |
| Upward module pairs | 0 | 0 | 1 | 32 | 32 |
| Modules that use each other | 1 | 6 | 10 | 26 | 26 |
| Files over 3,000 lines | 76 | 68 | 61 | 62 | 60 |
| Functions over 150 lines | 687 | 652 | 592 | 586 | 553 |
| Top-level Message variants | 198 | 191 | — | — | — |
| Process-wide mutable statics | 332 | 304 | 320 | — | — |
| thread_local! blocks | 122 | 112 | 76 | — | — |
| String match arms in src/app/commands | 840 | — | — | — | — |
| unwrap/expect/panic! in production code | 679 | 655 | 670 | 671 | 663 |
| unwrap/expect/panic! in file import and export (io module) | 13 | 10 | 0 | 25 | 15 |
| Direct file reads (fs::read, File::open, ...) | 123 | — | — | — | — |
| unsafe without a SAFETY note | 111 | 106 | 101 | 109 | 108 |
| Clippy warnings | 251 | 30 | 1,182 | 1,152 | 29 |
| Compiler warnings | 5 | 0 | 214 | 203 | 3 |
| Files rustfmt would change | 1,596 | 1,418 | 716 | 546 | 394 |
| Line coverage of the core layers (%) | 67.5 | 65.4 | 63.3 | 62.8 | 62.1 |
| Test functions (#[test]) | 11,099 | 9,424 | 8,810 | 8,617 | 7,830 |
| RustSec advisories in dependencies | 26 | 20 | 19 | 19 | 36 |
| Crates in the dependency tree | 857 | 859 | 851 | 851 | 809 |

## Why these measures

- **Upward dependencies (files)**: Lower layers that do not reach up can be built, tested and reused without the app.
- **Upward module pairs**: Each pair is a place where a lower layer depends on a higher one.
- **Modules that use each other**: Two modules that depend on each other change together and cannot be understood apart.
- **Files over 3,000 lines**: Large files are hard to review and collect merge conflicts.
- **Functions over 150 lines**: Long functions are hard to test and to change safely.
- **Top-level Message variants**: One enum for every event couples all features to the app module.
- **Process-wide mutable statics**: State held for the whole process is shared by every drawing and every test, so tests that touch it run one at a time; it belongs in the session or the app state (TARGET.md, step 3).
- **thread_local! blocks**: Per-thread state is hidden from the code that calls it and differs between the UI thread and the workers; it belongs in the session or the app state (TARGET.md, step 3).
- **String match arms in src/app/commands**: A command that a family matches as a string is not in the registry: the test that runs every registered command does not run it, and the command-name list needs a second entry for it. A verb in a registration of its own has neither problem.
- **unwrap/expect/panic! in production code**: A panic closes the app and can lose unsaved work; returning an error lets the user recover.
- **unwrap/expect/panic! in file import and export (io module)**: A damaged or unusual drawing, or a failed export, should give an error message, never a crash.
- **Direct file reads (fs::read, File::open, ...)**: A file read on the UI thread stops the window while it reads, and a panic in it closes the app; a read on a worker (background_task) does neither. The count cannot see the thread, so it shows each new read to the author and the reviewer.
- **unsafe without a SAFETY note**: A SAFETY note records why the code is sound, so later changes keep it sound.
- **Clippy warnings**: Clippy's default lints catch common mistakes and unclear code.
- **Compiler warnings**: With zero warnings, a new one is noticed.
- **Files rustfmt would change**: One format means diffs show only real changes.
- **Line coverage of the core layers (%)**: Every line a test runs is a line a change cannot silently break.
- **Test functions (#[test])**: Tests let contributors change code without fear of breaking it.
- **RustSec advisories in dependencies**: Known vulnerable or unmaintained crates.
- **Crates in the dependency tree**: Each crate adds build time and supply-chain risk.
