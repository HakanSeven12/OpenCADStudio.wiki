# Code Health

Measured at v2026.49 (`b261dd3ce`), 2026-12-06. Rebuilt on every release from the code; nothing here is edited by hand.

**How to help:** pick a task under *Pick up a cleanup*; check the *Code health* section in your pull request's checks summary, which shows what your change improves; read [how this is measured](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md).

## Scorecard

### Structure

4 of 8 improved since v2026.48.

| Measure | Now | Since last release | Next milestone | Trend | Long-term |
| --- | ---: | --- | --- | --- | ---: |
| [Upward dependencies (files)](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/RULES.md) | 0 | better (-21) | reached the target | ██▂▁ | 0 |
| [Upward module pairs](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/RULES.md) | 0 | better (-1) | reached the target | ██▁▁ | 0 |
| [Modules that use each other](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#modules-that-use-each-other) | 6 | better (-4) | `▰▱▱▱▱▱▱▱▱▱` 14% to 3 | ██▂▁ | 0 |
| [Files over 3,000 lines](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#size) | 68 | worse (+7) | worse than the baseline (59) | ▁▃▂█ | 0 |
| [Functions over 150 lines](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#size) | 652 | worse (+60) | worse than the baseline (532) | ▁▃▄█ | 0 |
| [Top-level Message variants](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#size) | 191 | — | `▰▰▰▰▰▰▰▰▱▱` 80% to 159 |  | lower |
| [Process-wide mutable statics](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#process-wide-state) | 304 | better (-16) | `▰▱▱▱▱▱▱▱▱▱` 10% to 160 | █▁ | lower |
| [thread_local! blocks](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#process-wide-state) | 112 | worse (+36) | worse than the baseline (76) | ▁█ | lower |

### Robustness

1 of 3 improved since v2026.48.

| Measure | Now | Since last release | Next milestone | Trend | Long-term |
| --- | ---: | --- | --- | --- | ---: |
| [unwrap/expect/panic! in production code](https://doc.rust-lang.org/book/ch09-03-to-panic-or-not-to-panic.html) | 655 | better (-15) | `▱▱▱▱▱▱▱▱▱▱` 5% to 335 | ▅██▁ | lower |
| [unwrap/expect/panic! in file import and export (io module)](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#robustness) | 10 | worse (+10) | worse than the baseline (8) | ▅█▁▄ | 0 |
| [unsafe without a SAFETY note](https://rust-lang.github.io/rust-clippy/master/index.html#undocumented_unsafe_blocks) | 106 | worse (+5) | worse than the baseline (105) | ▇█▁▅ | 0 |

### Hygiene

2 of 3 improved since v2026.48.

| Measure | Now | Since last release | Next milestone | Trend | Long-term |
| --- | ---: | --- | --- | --- | ---: |
| [Clippy warnings](https://doc.rust-lang.org/clippy/) | 620 | better (-562) | worse than the baseline (29) | ▁██▅ | 0 |
| [Compiler warnings](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#hygiene) | 4 | better (-210) | worse than the baseline (3) | ▁██▁ | 0 |
| [Files rustfmt would change](https://github.com/rust-lang/rustfmt) | 1,418 | worse (+702) | worse than the baseline (394) | ▁▂▃█ | 0 |

### Tests & dependencies

2 of 4 improved since v2026.48.

| Measure | Now | Since last release | Next milestone | Trend | Long-term |
| --- | ---: | --- | --- | --- | ---: |
| [Line coverage of the core layers (%)](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#coverage) | 65.4 | better (+2.1) | `▰▰▰▰▰▰▰▱▱▱` 66% to 67.1 | ▁▂▄█ | 100 |
| [Test functions (#[test])](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#tests-and-dependencies) | 9,424 | better (+614) | `▰▰▰▰▱▱▱▱▱▱` 40% to 9,971 | ▁▄▅█ | higher |
| [RustSec advisories in dependencies](https://rustsec.org/) | 20 | worse (+1) | `▰▰▰▰▰▰▰▰▰▱` 89% to 18 | █▁▁▁ | 0 |
| [Crates in the dependency tree](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/HEALTH.md#tests-and-dependencies) | 859 | worse (+8) | above the baseline (809) | ▁▇▇█ | lower |

### Coverage by layer

Line coverage of production code in each core layer (test code, generated files and the [excluded paths](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/health-goals.json) are left out).

| Layer | Coverage | Lines not run by tests | Since last release | Trend |
| --- | ---: | ---: | --- | --- |
| 0 Foundations | 65.7% | 13,425 | better (+4.7) | ▄▁▃█ |
| 1 Drawing model and geometry | 58.0% | 27,960 | better (+0.9) | ▁▂▇█ |
| 2 File formats and rendering | 76.8% | 29,176 | better (+0.9) | ▁▄▆█ |
| 3 Tool contract and plugin runtime | 76.4% | 2,420 | worse (-0.7) | ▁▁██ |
| 4 Features (modules) | 54.1% | 43,022 | better (+5.0) | ▂▁▁█ |

## Crate readiness

The crates planned in [TARGET.md](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/TARGET.md), lowest first. A crate can move out of the root package when its modules use nothing that is neither in the crate nor in a crate below it. Test code is counted apart: the tests move with their crate. Unlike the upward dependencies, this also counts `ui` using `app::Message`, items in the crate root and the exported macros.

| Crate | Modules | Production code | Test code |
| --- | --- | --- | --- |
| `ocs_base` | `par`, `perf`, `i18n`, `config`, `network`, `wildcard`, `xml_depth`, `schema_validation`, `sys`, `sysinfo`, `paths`, `icon_assets`, `text_match` | ready | ready |
| `ocs_model` | `entities`, `parametric`, `filter`, `calc`, `display`, `text`, `catalog`, `media` | ready | ready |
| `ocs_io` | `io`, `ifc_plan` | ready | ready |
| `ocs_session` | — | no modules yet | no modules yet |
| `ocs_render` | `scene`, `gpu_backend`, `snap` | ready | ready |
| `ocs_commands` | `command`, `plugin_catalog`, `modules`, `entity_creation`, `loader`, `output` | ready | ready |
| `ocs_ui` | `ui`, `input` | ready | ready |

## Process-wide state

State held for the whole process, by module: statics whose value can change after start (atomics, mutexes, `OnceLock`, cells) and `thread_local!` blocks. Step 3 of [TARGET.md](https://github.com/HakanSeven12/OpenCADStudio/blob/main/docs/architecture/TARGET.md) moves it into the session or the app state.

| Module | Mutable statics | `thread_local!` blocks | For example |
| --- | ---: | ---: | --- |
| `modules` | 52 | 28 | [`crates/ocs_commands/src/modules/annotate/extraction_catalog.rs:20`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_commands/src/modules/annotate/extraction_catalog.rs#L20) |
| `ui` | 33 | 29 | [`crates/ocs_ui/src/ui/command_line.rs:1934`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_ui/src/ui/command_line.rs#L1934) |
| `scene` | 37 | 11 | [`crates/ocs_render/src/scene/analysis.rs:27`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_render/src/scene/analysis.rs#L27) |
| `text` | 38 | 6 | [`crates/ocs_model/src/text/font_repo.rs:22`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_model/src/text/font_repo.rs#L22) |
| `app` | 31 | 10 | [`src/app/alt_code.rs:144`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/src/app/alt_code.rs#L144) |
| `io` | 24 | 3 | [`crates/ocs_io/src/io/backup.rs:9`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_io/src/io/backup.rs#L9) |
| `entities` | 13 | 12 | [`crates/ocs_model/src/entities/civil.rs:47`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_model/src/entities/civil.rs#L47) |
| `sys` | 14 | 3 | [`crates/ocs_base/src/sys/clipboard_svg.rs:375`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_base/src/sys/clipboard_svg.rs#L375) |
| `media` | 15 | 0 | [`crates/ocs_model/src/media/image_source.rs:45`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_model/src/media/image_source.rs#L45) |
| `perf` | 12 | 0 | [`crates/ocs_base/src/perf.rs:15`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_base/src/perf.rs#L15) |
| `plugin` | 5 | 5 | [`src/plugin/external.rs:1164`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/src/plugin/external.rs#L1164) |
| `i18n` | 3 | 3 | [`crates/ocs_base/src/i18n.rs:257`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_base/src/i18n.rs#L257) |
| `catalog` | 5 | 0 | [`crates/ocs_model/src/catalog/linetypes.rs:132`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_model/src/catalog/linetypes.rs#L132) |
| `display` | 4 | 0 | [`crates/ocs_model/src/display/hatch_patterns.rs:27`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_model/src/display/hatch_patterns.rs#L27) |
| `output` | 4 | 0 | [`crates/ocs_commands/src/output/plot_device.rs:214`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_commands/src/output/plot_device.rs#L214) |
| `config` | 2 | 0 | [`crates/ocs_base/src/config.rs:34`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_base/src/config.rs#L34) |
| `input` | 2 | 0 | [`crates/ocs_ui/src/input/trackpad.rs:92`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_ui/src/input/trackpad.rs#L92) |
| `rest` | 2 | 0 | [`src/rest.rs:55`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/src/rest.rs#L55) |
| `schema_validation` | 2 | 0 | [`crates/ocs_base/src/schema_validation.rs:44`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_base/src/schema_validation.rs#L44) |
| `src/bin/ocs_launcher.rs` | 2 | 0 | [`src/bin/ocs_launcher.rs:46`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/src/bin/ocs_launcher.rs#L46) |
| `entity_creation` | 1 | 0 | [`crates/ocs_commands/src/entity_creation.rs:357`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_commands/src/entity_creation.rs#L357) |
| `gpu_backend` | 1 | 0 | [`crates/ocs_render/src/gpu_backend.rs:228`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_render/src/gpu_backend.rs#L228) |
| `paths` | 1 | 0 | [`crates/ocs_base/src/paths.rs:40`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_base/src/paths.rs#L40) |
| `per_thread` | 0 | 1 | [`crates/ocs_base/src/per_thread.rs:11`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_base/src/per_thread.rs#L11) |
| `snap` | 0 | 1 | [`crates/ocs_render/src/snap.rs:4484`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_render/src/snap.rs#L4484) |
| `sysinfo` | 1 | 0 | [`crates/ocs_base/src/sysinfo.rs:23`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_base/src/sysinfo.rs#L23) |

## Thanks

Contributors whose merged work improved a measure in this release, in alphabetical order:

- [BjornFidder](https://github.com/BjornFidder): test functions (#[test]) +29; modules that use each other −1 ([#3953](https://github.com/HakanSeven12/OpenCADStudio/pull/3953), [#4247](https://github.com/HakanSeven12/OpenCADStudio/pull/4247), [#4146](https://github.com/HakanSeven12/OpenCADStudio/pull/4146), 1 direct commit)
- [CiberNin](https://github.com/CiberNin): test functions (#[test]) +5 ([#3916](https://github.com/HakanSeven12/OpenCADStudio/pull/3916))
- [emrahoksak](https://github.com/emrahoksak): functions over 150 lines −1 (1 direct commit)
- [GCBragato](https://github.com/GCBragato): test functions (#[test]) +5 ([#4252](https://github.com/HakanSeven12/OpenCADStudio/pull/4252), [#4253](https://github.com/HakanSeven12/OpenCADStudio/pull/4253), [#4254](https://github.com/HakanSeven12/OpenCADStudio/pull/4254), [#4251](https://github.com/HakanSeven12/OpenCADStudio/pull/4251))
- [HakanSeven12](https://github.com/HakanSeven12): upward dependencies (files) −178; test functions (#[test]) +29; top-level Message variants −1,195; functions over 150 lines −17; files over 3,000 lines −3; upward module pairs −2; modules that use each other −2; process-wide mutable statics −50; thread_local! blocks −4 (73 direct commits)
- [insanedps](https://github.com/insanedps): test functions (#[test]) +145 ([#3864](https://github.com/HakanSeven12/OpenCADStudio/pull/3864), [#3865](https://github.com/HakanSeven12/OpenCADStudio/pull/3865), [#3871](https://github.com/HakanSeven12/OpenCADStudio/pull/3871), [#3874](https://github.com/HakanSeven12/OpenCADStudio/pull/3874), [#3873](https://github.com/HakanSeven12/OpenCADStudio/pull/3873), [#3887](https://github.com/HakanSeven12/OpenCADStudio/pull/3887), [#3888](https://github.com/HakanSeven12/OpenCADStudio/pull/3888), [#3889](https://github.com/HakanSeven12/OpenCADStudio/pull/3889), and 40 more, 3 direct commits)
- [jespinolao](https://github.com/jespinolao): test functions (#[test]) +38 ([#3849](https://github.com/HakanSeven12/OpenCADStudio/pull/3849), [#3852](https://github.com/HakanSeven12/OpenCADStudio/pull/3852), [#3863](https://github.com/HakanSeven12/OpenCADStudio/pull/3863), [#3860](https://github.com/HakanSeven12/OpenCADStudio/pull/3860), [#3848](https://github.com/HakanSeven12/OpenCADStudio/pull/3848), [#4076](https://github.com/HakanSeven12/OpenCADStudio/pull/4076), [#4098](https://github.com/HakanSeven12/OpenCADStudio/pull/4098), [#4104](https://github.com/HakanSeven12/OpenCADStudio/pull/4104), and 6 more)
- [KarimJerbi](https://github.com/KarimJerbi): functions over 150 lines −7; unwrap/expect/panic! in production code −29; test functions (#[test]) +60; modules that use each other −2; files over 3,000 lines −1; process-wide mutable statics −1; thread_local! blocks −1 (36 direct commits)
- [Kondus00](https://github.com/Kondus00): test functions (#[test]) +10 ([#4120](https://github.com/HakanSeven12/OpenCADStudio/pull/4120), [#4246](https://github.com/HakanSeven12/OpenCADStudio/pull/4246))
- [MarcelP102](https://github.com/MarcelP102): test functions (#[test]) +20 ([#3832](https://github.com/HakanSeven12/OpenCADStudio/pull/3832))
- [Nozzit](https://github.com/Nozzit): test functions (#[test]) +23 ([#4287](https://github.com/HakanSeven12/OpenCADStudio/pull/4287))
- [ohagmann](https://github.com/ohagmann): test functions (#[test]) +6 ([#3881](https://github.com/HakanSeven12/OpenCADStudio/pull/3881), [#3914](https://github.com/HakanSeven12/OpenCADStudio/pull/3914), [#4064](https://github.com/HakanSeven12/OpenCADStudio/pull/4064), [#4281](https://github.com/HakanSeven12/OpenCADStudio/pull/4281))
- [ramox81](https://github.com/ramox81): test functions (#[test]) +8; process-wide mutable statics −1 ([#3884](https://github.com/HakanSeven12/OpenCADStudio/pull/3884), [#3964](https://github.com/HakanSeven12/OpenCADStudio/pull/3964), [#4020](https://github.com/HakanSeven12/OpenCADStudio/pull/4020), [#4100](https://github.com/HakanSeven12/OpenCADStudio/pull/4100), [#4201](https://github.com/HakanSeven12/OpenCADStudio/pull/4201), [#4220](https://github.com/HakanSeven12/OpenCADStudio/pull/4220))
- [schoeller](https://github.com/schoeller): test functions (#[test]) +10 ([#4301](https://github.com/HakanSeven12/OpenCADStudio/pull/4301), [#4304](https://github.com/HakanSeven12/OpenCADStudio/pull/4304))
- [surfcu](https://github.com/surfcu): test functions (#[test]) +31; unwrap/expect/panic! in production code −10; functions over 150 lines −1 ([#3797](https://github.com/HakanSeven12/OpenCADStudio/pull/3797), [#3802](https://github.com/HakanSeven12/OpenCADStudio/pull/3802), [#3801](https://github.com/HakanSeven12/OpenCADStudio/pull/3801), [#3803](https://github.com/HakanSeven12/OpenCADStudio/pull/3803))
- [travisjhughes](https://github.com/travisjhughes): test functions (#[test]) +258; upward module pairs −1; upward dependencies (files) −1 ([#3859](https://github.com/HakanSeven12/OpenCADStudio/pull/3859), [#3891](https://github.com/HakanSeven12/OpenCADStudio/pull/3891), [#3906](https://github.com/HakanSeven12/OpenCADStudio/pull/3906), [#3915](https://github.com/HakanSeven12/OpenCADStudio/pull/3915), [#3917](https://github.com/HakanSeven12/OpenCADStudio/pull/3917), [#3921](https://github.com/HakanSeven12/OpenCADStudio/pull/3921), [#3925](https://github.com/HakanSeven12/OpenCADStudio/pull/3925), [#3926](https://github.com/HakanSeven12/OpenCADStudio/pull/3926), and 12 more)
- [X1ehua](https://github.com/X1ehua): test functions (#[test]) +1 ([#4241](https://github.com/HakanSeven12/OpenCADStudio/pull/4241))
- [yunusdede9-cyber](https://github.com/yunusdede9-cyber): test functions (#[test]) +31; unsafe without a SAFETY comment −1 ([#3877](https://github.com/HakanSeven12/OpenCADStudio/pull/3877), [#3878](https://github.com/HakanSeven12/OpenCADStudio/pull/3878), [#3879](https://github.com/HakanSeven12/OpenCADStudio/pull/3879), [#3933](https://github.com/HakanSeven12/OpenCADStudio/pull/3933), [#4259](https://github.com/HakanSeven12/OpenCADStudio/pull/4259), [#4262](https://github.com/HakanSeven12/OpenCADStudio/pull/4262), [#4283](https://github.com/HakanSeven12/OpenCADStudio/pull/4283), [#4297](https://github.com/HakanSeven12/OpenCADStudio/pull/4297), and 1 more)
- [yztink](https://github.com/yztink): test functions (#[test]) +34 ([#3876](https://github.com/HakanSeven12/OpenCADStudio/pull/3876), [#3920](https://github.com/HakanSeven12/OpenCADStudio/pull/3920), [#4021](https://github.com/HakanSeven12/OpenCADStudio/pull/4021), [#4209](https://github.com/HakanSeven12/OpenCADStudio/pull/4209), [#4228](https://github.com/HakanSeven12/OpenCADStudio/pull/4228), [#4314](https://github.com/HakanSeven12/OpenCADStudio/pull/4314))
- [zh239ns](https://github.com/zh239ns): test functions (#[test]) +2 ([#4300](https://github.com/HakanSeven12/OpenCADStudio/pull/4300))

## Pick up a cleanup

### Replace a panic in file import or export

10 places in the `io` module stop the app if their assumption fails. Where the value comes from a file, return an error instead and add a test with a file that triggers it. *Size: a few lines each.*

- [`crates/ocs_io/src/io/dsd.rs:139`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_io/src/io/dsd.rs#L139)
- [`crates/ocs_io/src/io/mod.rs:2551`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_io/src/io/mod.rs#L2551)
- [`crates/ocs_io/src/io/mod.rs:2553`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_io/src/io/mod.rs#L2553)
- [`crates/ocs_io/src/io/pdf_compact.rs:339`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_io/src/io/pdf_compact.rs#L339)
- [`crates/ocs_io/src/io/pdf_compact.rs:339`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_io/src/io/pdf_compact.rs#L339)
- [`crates/ocs_io/src/io/xref/graph.rs:344`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_io/src/io/xref/graph.rs#L344)
- [`crates/ocs_io/src/io/xref/graph.rs:347`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_io/src/io/xref/graph.rs#L347)
- [`crates/ocs_io/src/io/xref/ifc_slice.rs:230`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_io/src/io/xref/ifc_slice.rs#L230)
- [`crates/ocs_io/src/io/xref/ifc_slice.rs:299`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_io/src/io/xref/ifc_slice.rs#L299)
- [`crates/ocs_io/src/io/xref/ifc_slice.rs:426`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_io/src/io/xref/ifc_slice.rs#L426)

### Document an unsafe block

Add a `// SAFETY:` comment saying why the block is sound (for an `unsafe fn`, a `# Safety` doc section). *Size: comments only.*

- [`crates/ocs_ui/src/input/spacemouse/navlib.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_ui/src/input/spacemouse/navlib.rs): 24 (first at line 102)
- [`crates/ocs_commands/src/output/print_to_printer.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_commands/src/output/print_to_printer.rs): 20 (first at line 225)
- [`crates/ocs_io/src/io/file_association.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_io/src/io/file_association.rs): 11 (first at line 193)
- [`crates/ocs_ui/src/input/spacemouse/raw_input.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_ui/src/input/spacemouse/raw_input.rs): 11 (first at line 35)
- [`crates/ocs_ui/src/ui/title_bar/windows.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_ui/src/ui/title_bar/windows.rs): 6 (first at line 182)
- [`src/app/control/spellcheck.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/src/app/control/spellcheck.rs): 5 (first at line 133)
- [`src/bin/ocs_launcher.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/src/bin/ocs_launcher.rs): 5 (first at line 101)
- [`crates/ocs_model/src/entities/field.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_model/src/entities/field.rs): 5 (first at line 443)

### Apply an automatic clippy fix

These warnings have a fix clippy can apply. One lint per pull request keeps the diff easy to review: `cargo clippy --fix --workspace --all-targets -- -A clippy::all -W <lint>`, then check the diff. *Size: mechanical.*

| Lint | Fixable warnings |
| --- | ---: |
| `clippy::chunks_exact_to_as_chunks` | 89 |
| `clippy::unnecessary_cast` | 10 |
| `clippy::items_after_test_module` | 8 |
| `clippy::collapsible_match` | 6 |
| `clippy::unnecessary_lazy_evaluations` | 5 |
| `clippy::needless_return` | 4 |
| `clippy::manual_is_multiple_of` | 4 |
| `clippy::new_without_default` | 4 |
| `clippy::clone_on_copy` | 4 |
| `clippy::needless_borrows_for_generic_args` | 4 |

### Add tests here

Core-layer files with the most lines no test runs, weighted by how often the file changed in the last 28 days, so a test here protects code that is actively changing. *Size: one test or more.*

| File | Lines not run by tests | Coverage | Changes in 28 days |
| --- | ---: | ---: | ---: |
| [`crates/ocs_render/src/scene/mod.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_render/src/scene/mod.rs) | 2,040 | 80.1% | 44 |
| [`crates/ocs_model/src/entities/civil.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_model/src/entities/civil.rs) | 1,917 | 8.9% | 22 |
| [`crates/ocs_model/src/entities/table.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_model/src/entities/table.rs) | 1,731 | 70.2% | 18 |
| [`crates/ocs_commands/src/command/mod.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_commands/src/command/mod.rs) | 750 | 61.2% | 29 |
| [`crates/ocs_plugin_api/src/host.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_plugin_api/src/host.rs) | 613 | 32.2% | 33 |
| [`crates/ocs_commands/src/modules/insert/solid3d_cmds.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_commands/src/modules/insert/solid3d_cmds.rs) | 1,181 | 50.7% | 13 |
| [`crates/ocs_plugin_api/src/process.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_plugin_api/src/process.rs) | 755 | 45.0% | 20 |
| [`crates/ocs_render/src/scene/modify.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_render/src/scene/modify.rs) | 1,003 | 46.8% | 13 |
| [`crates/ocs_plugin_api/src/ipc/v4/client.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_plugin_api/src/ipc/v4/client.rs) | 951 | 20.0% | 13 |
| [`crates/ocs_commands/src/modules/model/primitive_cmd.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_commands/src/modules/model/primitive_cmd.rs) | 1,515 | 42.7% | 7 |

**No tests yet:** 24 core-layer files are not run by any test. The largest:

- [`crates/ocs_commands/src/modules/annotate/dim_cmd.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_commands/src/modules/annotate/dim_cmd.rs): 464 lines
- [`crates/ocs_geom/src/geom2d/band.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_geom/src/geom2d/band.rs): 393 lines
- [`crates/ocs_solid/src/surfacing.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_solid/src/surfacing.rs): 365 lines
- [`crates/ocs_commands/src/modules/annotate/count_cmd.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_commands/src/modules/annotate/count_cmd.rs): 337 lines
- [`crates/ocs_model/src/entities/view_symbol.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_model/src/entities/view_symbol.rs): 217 lines
- [`crates/ocs_commands/src/modules/annotate/dimreassociate.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_commands/src/modules/annotate/dimreassociate.rs): 194 lines
- [`crates/ocs_render/src/scene/model/gdi/text.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_render/src/scene/model/gdi/text.rs): 190 lines
- [`crates/ocs_commands/src/modules/annotate/dim_distribute.rs`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_commands/src/modules/annotate/dim_distribute.rs): 173 lines

### Discuss splitting a long function

Larger work: propose a split in a discussion first.

- `control_ui_action` in [`src/app/control/actions.rs:1966`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/src/app/control/actions.rs#L1966): 4,200 lines
- `view_main` in [`src/app/view/mod.rs:1060`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/src/app/view/mod.rs#L1060): 3,398 lines
- `move_viewport_pointer` in [`src/app/update/viewport/pointer_move.rs:9`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/src/app/update/viewport/pointer_move.rs#L9): 3,069 lines
- `new` in [`crates/ocs_render/src/scene/pipeline/builder.rs:4`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/crates/ocs_render/src/scene/pipeline/builder.rs#L4): 2,384 lines
- `entity_property_sections` in [`src/app/properties.rs:88`](https://github.com/HakanSeven12/OpenCADStudio/blob/b261dd3cec12fae011c9560deeac9fa09ecbc1a7/src/app/properties.rs#L88): 2,244 lines

## History

| Measure | v2026.49 | v2026.48 | main@8bed4f27f | v2026.47 |
| --- | ---: | ---: | ---: | ---: |
| Upward dependencies (files) | 0 | 21 | 199 | 196 |
| Upward module pairs | 0 | 1 | 32 | 32 |
| Modules that use each other | 6 | 10 | 26 | 26 |
| Files over 3,000 lines | 68 | 61 | 62 | 60 |
| Functions over 150 lines | 652 | 592 | 586 | 553 |
| Top-level Message variants | 191 | — | — | — |
| Process-wide mutable statics | 304 | 320 | — | — |
| thread_local! blocks | 112 | 76 | — | — |
| unwrap/expect/panic! in production code | 655 | 670 | 671 | 663 |
| unwrap/expect/panic! in file import and export (io module) | 10 | 0 | 25 | 15 |
| unsafe without a SAFETY note | 106 | 101 | 109 | 108 |
| Clippy warnings | 620 | 1,182 | 1,152 | 29 |
| Compiler warnings | 4 | 214 | 203 | 3 |
| Files rustfmt would change | 1,418 | 716 | 546 | 394 |
| Line coverage of the core layers (%) | 65.4 | 63.3 | 62.8 | 62.1 |
| Test functions (#[test]) | 9,424 | 8,810 | 8,617 | 7,830 |
| RustSec advisories in dependencies | 20 | 19 | 19 | 36 |
| Crates in the dependency tree | 859 | 851 | 851 | 809 |

## Why these measures

- **Upward dependencies (files)**: Lower layers that do not reach up can be built, tested and reused without the app.
- **Upward module pairs**: Each pair is a place where a lower layer depends on a higher one.
- **Modules that use each other**: Two modules that depend on each other change together and cannot be understood apart.
- **Files over 3,000 lines**: Large files are hard to review and collect merge conflicts.
- **Functions over 150 lines**: Long functions are hard to test and to change safely.
- **Top-level Message variants**: One enum for every event couples all features to the app module.
- **Process-wide mutable statics**: State held for the whole process is shared by every drawing and every test, so tests that touch it run one at a time; it belongs in the session or the app state (TARGET.md, step 3).
- **thread_local! blocks**: Per-thread state is hidden from the code that calls it and differs between the UI thread and the workers; it belongs in the session or the app state (TARGET.md, step 3).
- **unwrap/expect/panic! in production code**: A panic closes the app and can lose unsaved work; returning an error lets the user recover.
- **unwrap/expect/panic! in file import and export (io module)**: A damaged or unusual drawing, or a failed export, should give an error message, never a crash.
- **unsafe without a SAFETY note**: A SAFETY note records why the code is sound, so later changes keep it sound.
- **Clippy warnings**: Clippy's default lints catch common mistakes and unclear code.
- **Compiler warnings**: With zero warnings, a new one is noticed.
- **Files rustfmt would change**: One format means diffs show only real changes.
- **Line coverage of the core layers (%)**: Every line a test runs is a line a change cannot silently break.
- **Test functions (#[test])**: Tests let contributors change code without fear of breaking it.
- **RustSec advisories in dependencies**: Known vulnerable or unmaintained crates.
- **Crates in the dependency tree**: Each crate adds build time and supply-chain risk.
