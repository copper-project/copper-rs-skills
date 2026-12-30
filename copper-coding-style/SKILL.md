---
name: copper-coding-style
description: >-
  Coding style and conventions for the copper-rs (`cu29`) Rust workspace. Use when
  writing, editing, or reviewing Rust code, user documentation (including copper-rs-book),
  release notes, design documents, or console/UI output in this repo so it matches house style:
  naming, import grouping, `CuResult`/`CuError` error handling, std/no_std discipline,
  the interning `debug!/info!/warning!/error!` logging macros, doc comments/doctests,
  clippy gotchas, physical units (`cu29-units`), payload bounds, and tests. For runtime
  architecture see `copper-arch`; for core implementation constraints see `copper-core-dev`; for
  build/test/debug commands see `copper-workflow`.
---

# copper-rs — coding style & conventions

There is **no `rustfmt.toml` and no `[workspace.lints]`** — formatting is stock `cargo fmt`
(edition 2024) and lint policy is enforced on the command line (`clippy --deny warnings`).
Match the surrounding file; the patterns below are what "surrounding" looks like. Run
`just fmt` after every edit pass (see the `copper-workflow` skill).

## Physical quantities

Treat an unexplained numeric value as a safety finding, including inside arrays,
generics and examples. Before coding or approving a change, identify the quantity,
source unit and storage unit. If code and data leave ambiguity, name the field
and ask. Is `thrust` in newtons or kilogram-force? Kilograms measure mass.

- Use `cu29::units::si::{f32,f64}` quantity types. A field suffix or comment
  cannot catch a mismatch. Use `Angle` for angles and `Ratio` for fractions,
  even though both are dimensionless. Indices and interpolation weights can
  stay plain numbers.
- Convert once at the boundary with `Angle::new::<degree>(x)`, for example.
  Normalize static data on the host. Confine raw storage to formats and
  numeric kernels behind typed interfaces. Verify the guardrails add no
  runtime work, copies or per-sample tags.
- Keep quantity identity through inspection. Use `ValueDecode::METADATA` for
  coherent symbols and label any display conversion with the displayed unit.
  Extend `core/cu29_units/src/lib.rs` for missing quantities, conversions or
  metadata. Avoid component-local wrappers and conversion tables.

## Naming

Public types are pervasively `Cu`-prefixed (`CuTask`, `CuMsg`, `CuError`, `CuResult`,
`CuContext`, `CuConfig`, `CuRuntime`, `CuHandle`...). Follow it for new public runtime
types. Crate *directories* use underscores (`cu29_runtime`, `cu_pid`); *published crate
names* use hyphens (`cu29-runtime`); the *import path* is the underscore form. The
`cu29::prelude::*` glob is the canonical app import surface — import from it in app/task
code, not from deep module paths. The V1 public-API contract is pinned in
`doc/v1-api-surface.md` and gated by `just api-check`; changing a public signature requires
a deliberate `just api-update`. Before writing `pub` at all, take the visibility ladder in
`copper-core-dev`.

Functions name the concrete operation and the thing it acts on — `assemble_steps`,
not `finish_plans`. Real examples: `build_culist_tuple`, `restore_keyframe`,
`stop_all_tasks`, `update_copperlist_rate`. Filler verbs are absent from the
workspace (zero `do_`, `perform_`, `execute_`, `manage_`, `helper_`); keep it that
way. Accessors read bare (`payload()`, `tov()`, `enabled()`) — the `get_` family in
`core/cu29_runtime/src/config.rs` and the graph API is legacy, extend it only inside
those types. Mutators keep `set_`/`clear_`, the mutable twin takes a `_mut` suffix,
predicates use `is_`. Constructors are `new` then `new_with_<thing>`; `with_<thing>`
is builder chaining only; `build_*` means proc-macro codegen emitting `TokenStream`
in `cu29_derive`. Reuse the established verb pairs instead of coining synonyms:
`freeze`/`thaw`, `encode`/`decode`, `start`/`stop`,
`preprocess`/`process`/`postprocess`, `send`/`receive`.

## Imports

Granular, one item per path, grouped as `crate::` → external crates → `core::`/`alloc::`,
with `#[cfg(feature = ...)]` attributes placed directly on the individual `use` line they
gate. Don't introduce glob imports in library code (the prelude is the deliberate exception
for downstream users).

## Error handling

Everything fallible returns `CuResult<T>` (`= Result<T, CuError>`); propagate with `?`.
Construct errors by:
- `CuError::from("message")` / `"msg".into()` for a plain message;
- `CuError::new_with_cause("message", source_err)` to wrap an underlying error (separate
  `std` and `no_std` impls exist — both available);
- builder style `CuError::from("msg").with_cause(e)` / `.add_cause("context string")`.

Read node config with `config.get::<T>("key")?` → `Option<T>`; for a required field use
`.get::<T>("key")?.ok_or(CuError::from("..."))?`. **Avoid `unwrap()`/`expect()` in library,
task, and runtime code** — return `CuResult`. `expect()` is acceptable only in example
`main()` bootstraps and tests. Never `panic!` on the real-time path.

## std vs no_std discipline (the most common way to break CI)

Shared crates are `#![cfg_attr(not(feature = "std"), no_std)]`. In that code use `core::`
and `alloc::` (e.g. `use alloc::{string::String, vec::Vec, boxed::Box, format};`) —
**never `std::`** outside a `#[cfg(feature = "std")]` block. Gate host-only APIs with
`#[cfg(feature = "std")]` and provide a `#[cfg(not(feature = "std"))]` counterpart where
the type must still exist. Guard illegal feature combos with `compile_error!` (e.g.
`parallel-rt` requires `std`). Verify with `just nostd-ci` (or at least
`cargo build --no-default-features`) whenever you touch shared crates, traits, or macros.

## Logging macros are NOT `std`/`log` macros

`debug!`/`info!`/`warning!`/`error!`/`critical!` are proc macros (`cu29_log_derive`) that
**intern** the format string into the unified log. Constraints that bite:
- the first arg is a **string literal**, optionally preceded by a `CuContext`
  expression (`debug!(ctx, "msg {}", val)`) that attaches callsite origin metadata;
- accepted placeholder forms (`cu29_log_derive`): plain `{}` with trailing args
  (`debug!("id={} ok={}", id, ok)`), named params (`debug!("a = {}", my_value = a)`),
  and std-style inline capture with optional format spec (`debug!("hash: {hash:?}")`).
  **Not** supported: positional `{0}` and bare `{:?}` without an identifier.
- they compile out below the active `log-level-*` feature (`critical!` always stays).
  **Default (no `log-level-*` feature set) is profile-driven** via
  `core/cu29_log_derive/build.rs`: **`debug` in dev builds, `info` in release** — so a
  `debug!(...)` line vanishes in `cargo build --release` unless you pass
  `--features cu29/log-level-debug`.

Use these for any temporary instrumentation; do not reach for `println!`/`eprintln!`. (See
`copper-workflow` for why the recorded log, not ad-hoc prints, is the debugging surface.)

## Doc comments & doctests

Every module opens with a `//!` summary. Public items get `///` docs; non-trivial APIs
include a ` ```rust ` `# Example` block. **Doctests run in CI** (`cargo test --doc` in
`std-ci` debug) — keep examples compiling.

## Clippy gotchas that recur here

All under `--deny warnings`: no redundant same-type casts (`x as u64` when `x: u64`);
prefer `.is_multiple_of(n)` over `% n == 0`; collapse nested `if`/`if let` into
`if let` chains when `collapsible_if` applies. `#[allow(dead_code)]` is tolerated; other
blanket `allow`s are rare — justify them.

## Payloads

Message payloads must satisfy `CuMsgPayload`: `Default + Debug + Clone + Encode + Decode<()>
+ Serialize + DeserializeOwned + Reflect (+ TypePath under the reflect feature)`. In practice
`#[derive(Default, Debug, Clone, Encode, Decode, Serialize, Deserialize, Reflect)]` (bincode
`Encode`/`Decode` come from `cu29::bincode`). It's a blanket impl — anything meeting the
bounds is a payload automatically.

## Tests

Unit tests live in a `#[cfg(test)] mod tests` at the bottom of the file, `#[test] fn
test_*`. Runner is `cargo nextest` (`just test`); use `tempfile` for scratch dirs. Hardware
crates that can't run in parallel are pinned to the `serial-integration` test group in
`.config/nextest.toml` — add new exclusive hardware crates there. `cu_caterpillar` carries
the **determinism regression test** (`determinism_record_and_resim`, feature
`determinism_ci`) that CI runs single-threaded with `COPPER_DETERMINISM_ITERS` — if you
change runtime execution/replay behavior, expect to keep it green.

## Documentation scope

Component and crate READMEs are user documentation, including on crates.io. Keep
repository CI commands, maintainer regression recipes, and generic Cargo test
instructions in `CONTRIBUTING.md`. Include commands in user docs when they help
configure, run, or use the component.

Describe behavior, requirements, and errors directly. Avoid lists of absent or
unrelated features and implementation history. Keep generic component docs generic;
put device-specific configuration, lifecycle, and wiring in the device's docs or
integration example. Apply this to READMEs, rustdoc, code comments, and PR descriptions.
For behavior changes, follow the docs-sync rule in `copper-workflow`.

### Release notes

Use the v1.5.0 `cu-lut` entry, “Typed multidimensional lookup tables for
real-time control” in `../copper-rs.wiki/Copper-Release-Notes.md`, as the
reference for tone and depth.

- Name the capability in a descriptive heading. Open with what users can now
  do, which workloads benefit, and where the feature runs.
- Let technical facts make the case. Pair each mechanism with its practical
  payoff. For example, “Controllers and estimators can evaluate a model and
  its local derivatives in one pass, avoiding repeated lookups for finite
  differences.” Skip hype, rhetorical questions and sales pitches.
- For a substantial feature, aim for one or two short paragraphs and a few
  bullets with bold, descriptive labels. Keep details that affect adoption,
  control-loop cost, correctness or deployment. A small fix may need one sentence.
- Keep the focus on the capability. Link to the README for worked examples,
  setup and code. Include required upgrade actions in the notes themselves.

### Copper Book version badges

Read the book's `AGENTS.md` and `CONTRIBUTING.md`. Express feature availability
only in the badge. Never repeat the release in headings, prose, prerequisites,
or checkout instructions. Preserve dependency pins in runnable examples.
Match the Copper README badge label and colors from `doc/static/version-X.Y.svg`.
Use the book's marker directly above the first applicable paragraph with no
blank line. For a whole chapter, mark the opening paragraph once.

```html
<span class="version-marker" data-version="1.5">v1.5</span>
With migration, selected tasks can pass state to the next mission.
```

## Design documents

Write for the engineer whose next action is to open an editor and implement step 1.
Default to **one concise Markdown document** with short sections. In design requests,
"page" means a human-readable section unless the user explicitly asks for separate
files; splitting a long document into several files does not make it concise.

For a substantial proposal, use this progression:

1. **Concepts:** the concrete goal/use case and only the vocabulary it needs.
2. **Current system:** recognizable existing components and their responsibilities.
3. **Proposed system:** the same component diagram/layout with added responsibilities
   and clearly marked new components.
4. **Implementation:** small ordered changes, exact source files, Rust API additions
   or changes, short call examples, and one observable pass condition per step.

Ground the design in checked-in code before proposing changes. Show who calls whom,
which thread runs it, what data/handle crosses each boundary, and who owns creation,
handoff, reuse, and destruction. Use actual Copper component/API names; for storage
work, connect the design to native streams, sections, mmap, and slabs where relevant.
Label arrows with calls or transferred data, and preserve component positions in
before/after diagrams. Include a diagram only when it conveys concrete information.

Prefer Rust signatures and ownership/call examples on existing components over
paragraphs of abstract terminology. Mark proposed APIs separately from existing ones.
Explain system fit before clocks, generic correctness, or corner cases unless those
are the change itself. Keep only details that affect implementation; avoid repeating
the same explanation in diagrams, tables, and prose. Scale the structure down for a
small change. The reader must be able to name the first file and edit without
another architecture discussion.

## Console and UI

Assume Unicode-capable terminals. Generate unit symbols once and reuse them across
consumers; use Unicode mathematical notation. Use Catppuccin Mocha accents with pure black canvases for interactive
terminals, UIs, prototypes, and diagrams; avoid cyan, amber, and Copper color. Omit
ANSI styling from recorded logs, machine exports, and redirected output by default.

## Generated reports and UI

Keep generated reports, SVGs, charts, and console/UI output terse: labels, metrics,
statuses, errors, and conflicts. Do not insert explanatory sentences, architecture
lessons, generic caveats, or repeated limitations. Users already know how to read
performance reports. Explanations belong in documentation when requested.

Use short headings and summaries: `Execution`, `Resource Overlaps`,
`No Resource Conflicts`, `Schedule`, `Pipeline`. Never append explanations about
GPU detection, CopperList admission/recycling, timing exclusions, or how to read
columns to every report. Preserve the actual measurements and operation/worker/list
labels. Use a pure black (`#000000`) canvas for dark reports and diagrams, with
high-contrast text on both light cards and dark panels.
