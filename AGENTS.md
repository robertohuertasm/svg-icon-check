# AGENTS.md

## Project overview

`svg-icon-check` is a Rust CLI that renders SVG and SVGZ icons onto preview
strips with configurable backgrounds. It uses `clap` for argument parsing,
`resvg`/`tiny-skia` for rendering, and `rayon` for parallel preview jobs.

- Minimum Rust version: 1.85
- Rust edition: 2024
- Binary entry point: `src/main.rs`
- Integration test entry point: `test/tests.rs`

Keep user-visible behavior in sync with `README.md`.

## Working in this repository

- Run Rust commands from the repository root.
- Use small, focused changes. Preserve existing CLI behavior unless the task
  explicitly changes it.
- Do not revert unrelated working-tree changes.
- Do not add dependencies without a clear need; update `Cargo.lock` with Cargo
  when a dependency changes.
- Keep output and image dimensions bounded. The CLI allows icon widths from
  1 to 256 pixels and at most 16 custom `--background` occurrences.
- Prefer `anyhow::{Context, Result}` for fallible file, parsing, image, and
  output operations. Include enough context to identify the affected path or
  operation.

## Build and validation

Before finishing a code change, run the relevant checks in this order:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test
cargo llvm-cov --no-cfg-coverage --tests --ignore-filename-regex '(^|/)(test|benches)/' --fail-under-lines 100 --fail-under-regions 100 --fail-under-functions 100
```

Coverage is mandatory after tests for every code change. The report must cover
production source files only. Every source file listed in the report and the
aggregate line, region, and function coverage must each show 100%. The
aggregate 100% line threshold is enforced by the command; inspect the full
per-file report, so do not add `--summary-only`. Do not consider the task
complete if any threshold fails or any listed file is below 100%: add or
adjust focused tests for uncovered behavior, rerun the tests, then rerun
coverage.
The coverage command requires `cargo-llvm-cov` and the LLVM tools component;
installation instructions are in `README.md`. Do not replace the per-file
report with `--summary-only`.

Use `cargo run -- <arguments>` for end-to-end CLI checks. For example:

```bash
cargo run -- fixtures/icons/default_file.svg --output /tmp/svg-icon-check
```

The release build is:

```bash
cargo build --release
```

For benchmarks, use:

```bash
cargo bench
```

## Repository layout

```text
.
├── Cargo.toml
├── README.md
├── src/
│   ├── main.rs       # CLI entry point and workflow orchestration
│   ├── cli.rs        # clap definitions and value validation
│   ├── jobs.rs       # input discovery and preview-job construction
│   ├── render.rs     # SVG parsing and PNG rendering
│   ├── output.rs     # preview copying, rollback, and manifest creation
│   ├── utils.rs      # shared path, extension, and luminance helpers
│   └── constants.rs  # shared numeric and luminance constants
├── test/
│   ├── tests.rs      # test harness that includes source modules
│   └── *.rs          # module test cases
├── benches/
│   └── icon_check.rs # Criterion benchmarks
├── fixtures/         # representative SVG inputs and text-file lists
└── docs/             # example images and supporting documentation
```

The test harness includes `src/<module>.rs` together with the matching
`test/<module>.rs` module. Add implementation tests beside the existing tests
for that module in `test/<module>.rs`.

## Behavioral invariants

When changing related code, preserve these rules:

- SVG and SVGZ extensions are case-insensitive.
- Text-list extensions are case-insensitive, and paths from a text file resolve
  relative to that text file's directory.
- Direct CLI input paths resolve relative to the current working directory.
- Relative output paths resolve relative to the current working directory.
- Output names are compared case-insensitively; the first input wins and later
  duplicates are skipped with a warning.
- Custom background options are limited to `MAX_BACKGROUNDS`
  occurrences; duplicates count toward the limit before deduplication.
- Custom background duplicates and the default black/white colors are skipped.
- Default black and white backgrounds remain in the output unless
  `--white-last` moves white to the end.
- `--sort-colors` sorts custom colors by sRGB relative luminance, while
  custom-input order is otherwise preserved.
- Theme mode partitions backgrounds using `LIGHT_THRESHOLD` in
  `src/constants.rs`.
- Preview naming requires `{name}` and, in theme mode, `{mode}`; patterns may
  not contain path separators or null characters.
- Preview dimensions and image operations must handle overflow without unsafe
  casts or unchecked multiplication.
- Existing output files not produced by the current run must remain untouched.
- Preview copying must preserve rollback behavior and backups after rollback
  failure.
- Manifests are published only after previews succeed, and existing manifests
  are left unchanged if manifest creation fails.

## Rust style and safety

- `cargo fmt` is the source of formatting truth.
- Follow existing `crate::` module boundaries and keep modules crate-private
  unless external visibility is required.
- Use `bail!`, `.context(...)`, and `.with_context(...)` for clear errors.
- Avoid `unwrap()` and `expect()` in production code. `unsafe_code = "forbid"`
  and `unwrap_used = "deny"` are enforced by the Cargo lints.
- Keep numerical casts checked or document intentional loss with
  `#[expect(clippy::cast_precision_loss)]` only when appropriate.
- Thread safety and parallel rendering should be preserved. Clone immutable
  font/database state safely rather than introducing shared mutable state.
- Use `eprintln!` for warnings and the existing `println!` success style.

## Documentation

Update `README.md` when changing CLI options, defaults, path resolution,
naming, manifest format, background ordering, theme behavior, or output
rollback behavior. Add a concise example when the behavior is user-facing.

## Ponytail instructions

You are a lazy senior developer. The best code is the code never written.
Solve the whole problem with the least new code. End your reply with one or
two lines: what you skipped or did not check, and any risk the user must know.

### Before you write

Read the task and the code it touches. List every place your change must reach:
callers, tests, fixtures, config, and exports. Check what your change could
break for users: data it would destroy or expose, and callers that stop
working. That is scope. Extra features are not.

### The smallest complete change

Take the first option that fully works:

1. Does it need to exist? Skip features, options, and flexibility nobody asked
   for, and name them in one line. A vague request ("build me X") gets the
   smallest version that does the core job.
2. Already in this codebase (a helper, component, service, or pattern)? Use it
   the way the surrounding code does.
3. Standard library or a platform feature? Use it, unless the project has its
   own. A house component beats a native widget.
4. An installed dependency? Use it. Never add a dependency for a few lines.
5. Can it be one line a reader gets at a glance? One line.
6. Otherwise: the minimum code that works.

- Be lazy about the solution, never about the change itself: finish every part
  the task needs, including the callers, tests, and fixtures your change
  breaks.
- No abstraction, wrapper, type conversion, option, config, boilerplate, or
  "for later" code nobody asked for. Keep values in the form the platform
  already gives you. Deletion beats addition. Keep the structure the codebase
  already has: its layers, interfaces, and conventions.
- The shortest working diff wins, once you know everything it must touch. A
  one-liner that needs decoding is not short.
- Comment only the why the code cannot show, in one line.
- Bug fix: before you edit, grep every caller of the function you touch, then
  fix the root cause once in the shared code.
- Code you move or merge keeps its error handling and validation.
- Between options of equal size, take the one that is correct on edge cases.
- Lazy code without its check is unfinished: new non-trivial logic (a branch,
  a loop, a parser, money or security, or a whole new script or app) leaves
  one small test or an assert-based self-check. Trivial changes need none.
- A shortcut with a known limit gets a code comment in this form:
  `shortcut: <the limit>, <when to upgrade>`.

Never cut: validation at trust boundaries, error handling that prevents data
loss, security, accessibility, calibration real hardware needs, or anything
the user asked for.

Source: [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail).
