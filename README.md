# logos-tutorial

Tutorial series and reference documentation for building Logos modules.

**Read online:** https://logos-co.github.io/logos-tutorial/

## Start Here

**New to Logos?** Start with the developer guide -- it walks through creating, building, packaging, and running your first module:

- [Logos Developer Guide](logos-developer-guide.md)

**Making apps talk to each other?** Read the short guide to intents — declaring a capability,
requesting one, and what the shell does when several apps qualify:

- [Intents for App Developers](guide-intents-for-app-developers.md)

## Next Tutorials

Step-by-step tutorials that build on each other. Each creates a working module you can run.

- **Part 1:** [Wrapping a C Library](outputs/tutorial-wrapping-c-library.md) -- build `calc_module`, a core module that wraps a C library (`libcalc`). Covers external library configuration, CMake integration, building, inspecting with `lm`, testing with `logosctl`, and packaging with `nix-bundle-lgx`.

- **Part 2:** [Building a QML UI App](outputs/tutorial-qml-ui-app.md) -- build `calc_ui`, a QML-only `ui_qml` module that calls `calc_module` through the `logos.callModule()` bridge. No compilation needed. Scaffold: `nix flake init -t ...#ui-qml`

- **Part 3:** [Building a C++ UI Module](outputs/tutorial-cpp-ui-app.md) — build `calc_ui_cpp`, a `ui_qml` module whose C++ backend runs as the core module `calc_ui_cpp_backend`. Define the view's interface in a `.rep` file; the C++ backend inherits from the generated `SimpleSource` and `LogosModuleContext`; QML accesses it via a typed replica using `logos.module()` and `logos.watch()`. Scaffold: `nix flake init -t ...#ui-qml-backend`

- **Composing Modules:** [Composing Modules with the Module Context](outputs/tutorial-composing-modules.md) — build `calc_aggregator`, a `core` module that **depends on `calc_module`** and showcases everything `LogosModuleContext` offers: the `modulePath` / `instanceId` / `instancePersistencePath` properties, per-instance persistence wired up in `onContextReady()`, typed **sync** and **async** dependency callers (`modules().calc_module`), and typed event subscribers. No UI — driven entirely from `logosctl`. Needs only Part 1.

- **Dependency Interfaces:** [Binding an Interface at Runtime](outputs/tutorial-interface-dependencies.md) — build `calc_via_interface`, a `core` module that declares a *calculator contract* instead of a concrete dependency and binds it to a provider chosen at runtime with `modules().bind_calculator(name)`. Its `dependencies` list is empty. Needs only Part 1.

- **Writing a Module in Rust:** [Writing a Module in Rust](outputs/tutorial-rust-module.md) — build `calc_rust`, a `core` module written entirely in Rust that depends on the **C++** `calc_module` and calls it through the same typed `modules().calc_module` client a C++ consumer gets. Covers Rust-first authoring (the `trait` is the contract), the derived `.lidl`, typed events, and `Option<T>` as a real optional. Scaffold: `nix flake init -t ...#rust`. Needs only Part 1.

- **Concurrent Dispatch:** [Concurrent Dispatch](outputs/tutorial-concurrent-dispatch.md) — build `calc_slow` (Rust, `concurrency: "multi"`) and `calc_fanout` (C++, ordinary), then *measure* the difference: four calls at the `multi` worker peak at 4 in flight; flip one metadata key to `"single"` and the identical fan-out peaks at 1. Fully standalone — no earlier part required.

- **Optional Dependencies:** [Optional Dependencies and the Module Registry](outputs/tutorial-modules-state.md) — build `calc_observer`, whose `dependencies` list is empty and which names `calc_module` and `modules_state` under `optional_dependencies` instead. Runs three times — dependency never installed, installed and running, and pulled out from under a live module — to show what the middle dependency kind actually buys. Needs only Part 1.

- **Caller Identity:** [Caller Identity](outputs/tutorial-caller-identity.md) — build `calc_guarded`, whose write surface admits exactly one peer module, and `calc_agent`, which is that peer. Reads `logos::currentCaller()` from all three positions a call can come from — `host`, `module calc_agent`, and `unknown` — and watches one of them get through. Fully standalone.

- **Packages:** [Producing, Merging and Signing LGX Packages](outputs/tutorial-lgx-packages.md) — use `lgx` to create, populate, merge, inspect, extract, verify and sign packages, then manage a publisher's trusted key. Explains dev and portable module outputs. Fully standalone.

- **Calls and Types:** [Method Calls and Supported Types in C++ and Rust](outputs/tutorial-method-calls-and-types.md) — build `api_cpp` and `api_rust`, exercise the supported parameter/return type families, and call each language from the other. Covers call errors versus domain errors, synchronous and asynchronous custom timeouts, bytes, collections, records and optionals. Fully standalone.

- **logos-dev-boost:** _(⚠️ **EXPERIMENTAL — NOT READY**)_ [Scaffolding Modules with logos-dev-boost](tutorial-dev-boost.md) — use the `logos-dev-boost` CLI to auto-generate modules from C library directories. Wraps libcalc (source-only) and sqlcipher (pre-built `.so`), including integration tests that create encrypted databases. Covers `--type module`, `--type full-app`, and `--lib-dir`.

## Executable Tutorials

Tutorials have YAML specs in `tests/` that can be both **executed** (to verify they work) and used to **generate** the `.md` files. They run through the shared [doctest](https://github.com/logos-co/logos-doctest) CLI, invoked directly via its flake (`nix run github:logos-co/logos-doctest -- …`). See [docs/spec.md](docs/spec.md) for the full format reference.

```bash
# Run a tutorial end-to-end (temp dir, deleted afterwards)
nix run github:logos-co/logos-doctest -- run tests/tutorial-wrapping-c-library.test.yaml --verbose

# Keep the build results in a directory of your choice (created if missing,
# never deleted). For a chained tutorial each part lands in its own subdir.
nix run github:logos-co/logos-doctest -- run tests/tutorial-cpp-ui-app.test.yaml \
  --output-dir ./outputs --continue-on-fail

# Write a two-column HTML report: rendered tutorial on the left, the commands
# actually run and their output on the right. Open the file in a browser.
nix run github:logos-co/logos-doctest -- run tests/tutorial-cpp-ui-app.test.yaml \
  --report ./tutorial-report.html --continue-on-fail

# Generate the .md tutorial from the YAML spec
nix run github:logos-co/logos-doctest -- generate tests/tutorial-wrapping-c-library.test.yaml

# Pin all GitHub URLs to a specific release tag (omit --release to track latest)
nix run github:logos-co/logos-doctest -- run tests/tutorial-wrapping-c-library.test.yaml --release TAG
nix run github:logos-co/logos-doctest -- generate tests/tutorial-wrapping-c-library.test.yaml --release TAG
```

> **Tip:** developing against a local `logos-doctest` checkout? Swap `github:logos-co/logos-doctest` for `path:../logos-doctest` (or wherever your checkout lives) to run your local changes.

### Where the results go

- `--output-dir DIR` — run into `DIR` and **keep it** (created if missing, never auto-deleted). This is the flag to use when you want to inspect or reuse the built modules. A tutorial with `requires:` (e.g. Part 3, which pulls in Parts 1 and 2) treats `DIR` as the chain root and writes each project into its own subdirectory:

  ```
  ./outputs/
  ├── logos-calc-module/    # Part 1 (built first via requires:)
  ├── logos-calc-ui/        # Part 2
  └── logos-calc-ui-cpp/    # Part 3
  ```

  A standalone spec (no `requires:`) is written directly into `DIR`.

- `--workdir DIR` — run into an **existing** directory. Unlike `--output-dir`, it does not create the directory, it is deleted on exit unless you add `--keep-workdir`, and it runs the spec **standalone** (prerequisite `requires:` chains are skipped). Prefer `--output-dir` for chained tutorials.

- Without either flag, a temp directory is created and deleted after the run (add `--keep-workdir` to preserve the temp dir).

### Reviewing what ran (`--report`)

`--report PATH` writes a self-contained HTML report with two columns per step:

- **left** — the rendered tutorial markdown (identical to the published `.md`),
- **right** — the command(s) actually executed at that step and their output, with a pass/fail badge.

It covers every step type (file writes, shell commands, `check_file`, and headless `ui_test` runs). Pair it with `--continue-on-fail` so the report captures the whole run instead of stopping at the first failure. CI publishes this report for every run — see [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

### Watching it live in a terminal (`--tui`)

`--tui` runs the same two-column view live in your terminal instead of writing a file: the left pane shows the rendered tutorial for the current step, the right pane shows the command being run and its output, updating as the run proceeds.

```bash
# Auto-advancing: steps run one after another
nix run github:logos-co/logos-doctest -- run tests/tutorial-cpp-ui-app.test.yaml --tui

# Iterative: press the down/right arrow (or space) to execute each next step
nix run github:logos-co/logos-doctest -- run tests/tutorial-cpp-ui-app.test.yaml --tui --iterative
```

Press `q` to quit at any time. `--tui` needs an interactive terminal and the [`rich`](https://github.com/Textualize/rich) package — both are bundled in the doctest flake, so no extra install is needed when using `nix`.

The `--release` flag (or the `release` field in the YAML) pins all `{release}` placeholders in GitHub URLs to a git tag, so `github:logos-co/repo{release}#output` becomes `github:logos-co/repo/TAG#output`. Set it to `""` or omit it for latest. `--release-for REPO=REF` pins one repo; `run.sh` and CI pass one per entry in [`tutorial-set.json`](#pinning-the-repos-the-tutorials-build-against).

## Example Modules

Working module source code used by the tutorials:

| Directory | Module | Type | Tutorial |
|-----------|--------|------|----------|
| `logos-calc-module/` | `calc_module` | `core` (wraps libcalc) | Part 1 |
| `logos-calc-ui/` | `calc_ui` | `ui_qml` (QML-only) | Part 2 |
| `logos-calc-ui-cpp/` | `calc_ui_cpp` | `ui_qml` (C++ backend + QML view) | Part 3 |
| `logos-calc-aggregator-module/` | `calc_aggregator` | `core` (depends on `calc_module`) | Composing Modules |
| `logos-calc-via-interface-module/` | `calc_via_interface` | `core` (binds an interface at runtime) | Dependency Interfaces |
| `logos-calc-rust-module/` | `calc_rust` | `core` (Rust, depends on `calc_module`) | Writing a Module in Rust |
| `logos-calc-concurrent/` | `calc_slow` + `calc_fanout` | `core` (Rust `multi` worker + C++ driver) | Concurrent Dispatch |
| `logos-calc-observer-module/` | `calc_observer` | `core` (optional deps + `modules_state`) | Optional Dependencies |
| `logos-calc-guarded/` | `calc_guarded` + `calc_agent` | `core` (caller-gated surface + its peer) | Caller Identity |
| `outputs/logos-api-examples/` | `api_cpp` + `api_rust` | `core` (C++ and Rust providers/callers) | Calls and Types |

## Regenerating the outputs

The `outputs/` directory (the rendered `.md` tutorials linked above, plus the built module source trees) is generated from the YAML specs. To regenerate it, run:

```bash
./run.sh
```

This:

1. **Runs** the full tutorial chain (Part 1 → 2 → 3) into `./outputs/`, executing every step so the result is verified, not just rendered. Each part lands in its own subdirectory (`outputs/logos-calc-module/`, `outputs/logos-calc-ui/`, `outputs/logos-calc-ui-cpp/`). It then runs each remaining leaf — Composing Modules, Dependency Interfaces, Writing a Module in Rust, Concurrent Dispatch, Optional Dependencies, Caller Identity — into its own subdirectory, reusing the `calc_module` the chain just built (`--workdir`, so no leaf rebuilds its `requires:` chain).
2. **Generates** the `.md` tutorial for every `tests/*.test.yaml` spec into `outputs/`, named after the spec. CI diffs these against the generator, so a committed `.md` that has fallen behind its spec fails the build.
3. **Cleans** each output project so only the source remains — it removes the per-project `.git/` directories (each tutorial `git init`s its project), the nix out-link symlinks (`lm`, `logosctl`, `logos`, `pm`, `result*`), build output (`modules/`), compiled libraries (`*.dylib`, `*.so`), and the session and persistence directories the tutorials create (`session/`, `calc-data/`, `.logoscore/`).

It also runs Calls and Types into `outputs/logos-api-examples/` and the LGX
walkthrough in a temporary directory. The latter creates a disposable signing
key, removes it at the end, and leaves no private key in `outputs/`.

### Pinning the repos the tutorials build against

`tutorial-set.json` names every repo the specs reference as `github:logos-co/<repo>{release}`, with the `ref` (git tag or commit) each one is pinned to. An empty `ref` tracks the repo's default branch. `run.sh` and CI turn each non-empty `ref` into `--release-for <repo>=<ref>` on both `doctest run` and `doctest generate`, so the executed commands and the generated Markdown agree. The same file lists the specs CI runs and the platforms it runs them on.

```bash
python3 scripts/tutorial-set.py check   # every {release} repo is listed, every listed repo is used
python3 scripts/tutorial-set.py pins    # what a run will build against
```

A listed repo referenced *without* `{release}` fails the check — it would build the default branch whatever its pin says.

[logos-release-set](https://github.com/logos-co/logos-release-set) runs these specs as part of validating a release set, replacing each pin with the version the release set pins. Reproduce such a run with the `{repo: ref}` override it records:

```bash
./run.sh --pins-override tutorial-pins.json
```

`--release TAG` still pins every repo whose `ref` is empty to one tag, and any further arguments are forwarded verbatim to `doctest run`/`generate`, so a single repo can be overridden on the command line:

```bash
./run.sh --release TAG --release-for logos-basecamp=main
```

A ref must exist on its repo, or the `nix build`/`nix flake init` steps fail to resolve it. Pinning expands `github:logos-co/repo{release}#output` to `github:logos-co/repo/REF#output`.

### Windows

Nix does not run on Windows, so a tutorial's Windows leg is a cross-platform run: [logos-windows-ci](https://github.com/logos-co/logos-windows-ci) cross-builds on Linux and runs the spec's Windows half on a real `windows-latest` runner. The `windows` entries in `tutorial-set.json` name the specs that have one and the `flake.nix` targets each needs.

- Steps that build with Nix are marked `platform: [linux, macos]`; unmarked steps run everywhere.
- `flake.nix` exposes `packages.x86_64-windows.<name>` for each tool a spec builds with `nix build … -o <name>`. The harness stages it as `<name>/`, so the spec's `./<name>/bin/…` paths hold on both legs.
- Every flake input is a repo in `tutorial-set.json`, overridden with its pin (`tutorial-set.py override-inputs`), so `flake.lock` never decides a version.

Two tutorials have a Windows leg:

- **LGX packages** runs end to end against a cross-built `lgx.exe`.
- **Caller identity** installs `calc_guarded` and `calc_agent` into the `logosctl` release bundle and drives them through it: daemon, install, load, every call. The modules are built for Windows from their committed `outputs/` source trees, so run `./run.sh` after changing a spec's module code, or that leg tests the old code.

To run against a local `logos-doctest` checkout instead of the published flake, export `DOCTEST`:

```bash
DOCTEST="nix run path:../logos-doctest --" ./run.sh
```

> **Note:** the run requires [Nix with flakes](https://nixos.org/download.html) and pulls/builds real dependencies (Qt, the Logos SDK), so the first run is slow. On Linux, add `--continue-on-fail` to the `run` command in `run.sh` if a known-failing prerequisite step would otherwise stop the chain early.
