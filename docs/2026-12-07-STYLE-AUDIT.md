# Style and safety audit · 7 December 2026

Kind: catalogue only. No code was changed in the audit, and this pull request adds documentation only. It is the per-repo extract of a survey of the hyperswine fpr/Sol trees (ARI-53), measured against fprisc's own style docs.

Scanned from this repo's origin default branch at `ca20898f527a` (`ca20898f527adefa41e92be18aa7222d621a42c4`), 6–7 December 2026, Australia/Sydney (AEDT, UTC+11).

## Summary

Dungeon produced **7** findings. `project.sol` has a blanket `unsafe program.` header (high). `src/mods/dungeonrules.fpr` carries **19** explicit `: unsafe` signatures, and `src/dungeon.fpr:361` `slotRow` walks a list by hand — the same pattern as qos `programs/dungeon.fpr`. The tree is otherwise fairly measured (22 measures, 21 preconditions in a small file set).

| severity | findings |
|---|---|
| high | 1 |
| med | 3 |
| low | 3 |
| **total** | **7** |

| category | high | med | low | total |
|---|---|---|---|---|
| `unsafe-blanket` | 1 | 0 | 2 | 3 |
| `unsafe-sig` | 0 | 2 | 0 | 2 |
| `hand-recursion` | 0 | 1 | 0 | 1 |
| `hand-loop` | 0 | 0 | 1 | 1 |

Scanner totals for this repo (line or file counts, not finding rows):

| measure | count |
|---|---|
| `.fpr` files | 5 |
| `.sol` files | 3 |
| Explicit `: unsafe` signatures | 21 |
| `measure` lines | 22 |
| Precondition lines | 21 |
| `error` calls | 3 |
| Bare HAL name lines | 3 |
| Headerless `.fpr` files | 3 |

## Style basis

The ideal style is taken from fprisc's own docs and from its best-written modules (`core/prelude.fpr`'s blessed list schemes, `std/list.fpr`'s measured range schemes). These pages live in [hyperswine/fprisc](https://github.com/hyperswine/fprisc):

| Source | Rule |
|---|---|
| [`docs/archive/2026-09-02-DESIGN_PATTERNS.md`](https://github.com/hyperswine/fprisc/blob/main/docs/archive/2026-09-02-DESIGN_PATTERNS.md) §5 | Recursion schemes and `\|>` wherever possible. Explicit recursion is the exception and should be justifiable on the spot. Prefer builtin composition; do not spam helpers. |
| DESIGN_PATTERNS §2–§4, §6 | Data-last argument order so values pipe; one config record with `Module.defaults`; MVU, with effects as data returned from `update`; `Str.*` over bare HAL names (D1, proposed); one spelling per operation (D2). |
| [`docs/2026-11-29-STYLE-SWEEP.md`](https://github.com/hyperswine/fprisc/blob/main/docs/2026-11-29-STYLE-SWEEP.md) | Receive loops belong on `Sys.loop`; two-arm Bool `case` becomes `if`; drop blanket `unsafe module.` headers; replace prelude aliases with std. |
| [`docs/2026-09-19-PROFILES.md`](https://github.com/hyperswine/fprisc/blob/main/docs/2026-09-19-PROFILES.md) | `unsafe base.` is the blanket marker; `profile base, effects.` turns on effects and coeffects; a file with no header is Base. |
| [`docs/2026-11-29-PRECONDITIONS-SWEEP.md`](https://github.com/hyperswine/fprisc/blob/main/docs/2026-11-29-PRECONDITIONS-SWEEP.md) | Turn argument-validation `Err` into preconditions; replace `unsafe` structural walks with `measure`. |
| [`docs/2026-12-02-SURFACE-ERGONOMICS-IMPACT-ANALYSIS.md`](https://github.com/hyperswine/fprisc/blob/main/docs/2026-12-02-SURFACE-ERGONOMICS-IMPACT-ANALYSIS.md) | Prefer measured `List.foldRange` / `mapRange` / `buildRange` (and the planned `Int.foldRange` / `Int.times`) over hand loops. |
| [`docs/2026-11-25-STDLIB-DEPRECATIONS.md`](https://github.com/hyperswine/fprisc/blob/main/docs/2026-11-25-STDLIB-DEPRECATIONS.md), `compiler/Infer/Builtins.hs:86` | Deprecated std module aliases were removed in v0.17.0. `intMax` / `intMin` are refused in new commits (Int is arbitrary-precision in v1.0). |

## Findings

Findings are grouped by category, then by severity. A category with 40 or fewer rows is shown in full; larger ones give the count and the highest-severity examples. Every count below was taken from the audit tables; nothing was invented.

### `unsafe-blanket` (3: 1 high, 2 low)

A file-level `unsafe program/module/base/extbase` header marks every binding unsafe and hides real unsafety (STYLE-SWEEP, PROFILES).

Default suggested fix: Move to `profile base, effects.` and give only the genuinely unsafe functions explicit signatures

| file:line | severity | what's wrong | suggested fix | effort |
|---|---|---|---|---|
| `project.sol:2` | high | Blanket `unsafe program.` marks every binding unsafe and hides real unsafety | Move to `profile base, effects.` and give only the genuinely unsafe functions explicit signatures | M |
| `tests/game.fpr:4` | low | Blanket `unsafe program.` marks every binding unsafe and hides real unsafety | Move to `profile base, effects.` and give only the genuinely unsafe functions explicit signatures | M |
| `tests/rules.fpr:10` | low | Blanket `unsafe program.` marks every binding unsafe and hides real unsafety | Move to `profile base, effects.` and give only the genuinely unsafe functions explicit signatures | M |

### `unsafe-sig` (2: 2 med)

Functions that carry an explicit `: unsafe` signature. Prefer a `measure` or precondition so the checker can prove the function, or a measured std scheme.

Default suggested fix: Give each a `measure`/precondition so the checker proves it, or move it behind a measured std scheme

| file:line | severity | what's wrong | suggested fix | effort |
|---|---|---|---|---|
| `src/mods/dungeongame.fpr:22` | med | 2 function(s) carry explicit `: unsafe` signatures (first at this line) | Give each a `measure`/precondition so the checker proves it, or move it behind a measured std scheme | M |
| `src/mods/dungeonrules.fpr:224` | med | 19 function(s) carry explicit `: unsafe` signatures (first at this line) | Give each a `measure`/precondition so the checker proves it, or move it behind a measured std scheme | M |

### `hand-recursion` (1: 1 med)

A list walked by explicit recursion (`Nil` / `::`) where a fold, map, filter or measured scheme fits (DESIGN_PATTERNS §5).

Default suggested fix: Express as `List.fold`/`List.map`/`filter` (or a measured scheme); keep explicit recursion only when justified

| file:line | severity | what's wrong | suggested fix | effort |
|---|---|---|---|---|
| `src/dungeon.fpr:361` | med | `slotRow` walks a list by explicit recursion (Nil / ::) | Express as `List.fold`/`List.map`/`filter` (or a measured scheme); keep explicit recursion only when justified | S |

### `hand-loop` (1: 1 low)

A hand-rolled counting loop (`i + 1` against a bound). Prefer measured `List.foldRange`/`mapRange` or the planned `Int.foldRange`.

Default suggested fix: Use `List.foldRange`/`mapRange` (measured) or the planned `Int.foldRange`

| file:line | severity | what's wrong | suggested fix | effort |
|---|---|---|---|---|
| `src/mods/dungeonrules.fpr:103` | low | `cellsOf` is a hand-rolled counting loop (i + 1 against a bound) | Use `List.foldRange`/`mapRange` (measured) or the planned `Int.foldRange` | S |

## Cross-repo items that affect this repo

- **`slotRow` in `src/dungeon.fpr` matches qos `programs/dungeon.fpr:399`.** The game rules also sit in qos as `programs/mods/dungeonrules.fpr`.
- Extracted around the same origin commit as terra-ii (`7b5f9c12…`).
- The `project.sol` blanket `unsafe program.` header is the same pattern as elfqar and newstorygame.

## Suggested pre-v1 fix order

This is a suggested order only. Nothing in this pull request implements it.

1. **Replace the `project.sol` blanket header (M).** Same change as in elfqar and newstorygame.
2. **Rewrites in `dungeonrules` / `dungeon` (M–S).** 19 `: unsafe` signatures in `src/mods/dungeonrules.fpr`; `slotRow` should share a scheme with (or import) the qos copy; `cellsOf` is a counting loop.

## What was not checked

This catalogue is a mechanical scan plus a sampled fpr 0.18.0 (`84102710`) `--editor-json` pass, and a read of the sites that scan highlighted. It is not a proof, and it is not a runtime test.

**Out of scope for every repo in the survey**

- Mac-only code paths and macOS launchers.
- Native, QEMU and hardware runtime behaviour.
- The Playground archive (652 files, counted only, not catalogued).
- Haskell sources (the fprisc compiler, neomusic, NeoProlog, simple-risc) and other non-fpr/Sol languages.
- Docs snapshots and generated store blobs under `.fpr/`.

**Limits of the scan itself**

- `duplicate-helper` counts any name defined in three or more non-test files, so sibling modules that share an API name (`open`, `stop`, `build`) inflate the total. Treat it as an upper bound.
- List-walk and counting-loop checks match code patterns (a self-recursive definition with `Nil`/`::`, or `+ 1` against a bound). They do not understand when a function is the scheme layer itself (prelude primitives are marked as such where they appeared).
- Dead-code sampling looked only at qos `programs/mods` + `std/` and terra-ii `src/`. A name used from another repo would show up as unreferenced here.
- Compiler type errors from the audit harness were discarded as unreliable (`fpr --stdcheck` still passes those std modules). Only SafetyError results from a root check of fprisc `std/` are reported, and only 53 of 86 std modules returned results in that pass.

- Desktop/runtime behaviour was not exercised.

---

Effort key used in the tables: **S** = minutes to an hour, **M** = a focused session, **L** = a multi-PR change. Severity is scaled by file role (library and app code higher; tests, benches and examples lower).
