# 뭇 · mut

A monorepo tool for [Gaut 0.6](https://github.com/ga-ut/lang/releases/tag/v0.6.0), written in Gaut. Build, test, run and package native programs together. See which projects need rebuilding after a shared source changes.

**뭇** means “many” in Korean. 뭇 프로젝트를 한곳에서 관리합니다.

## Try the example on Apple Silicon

From the repository root, fetch the pinned compiler and its source modules. This is the only step that needs a network connection. The CLI uses no shell scripts, Git history or package registry at runtime.

```sh
(
set -eu
mkdir -p .toolchain work
(
  cd .toolchain
  curl -fsSL https://github.com/ga-ut/lang/releases/download/v0.6.0/gaut-0.6.0.tar.gz -o gaut-0.6.0.tar.gz
  echo '1d4309ff6a7357285e855cb7d81937d09492f6741ed6df167df6eea1146e528c  gaut-0.6.0.tar.gz' | shasum -a 256 -c -
  tar -xzf gaut-0.6.0.tar.gz
  cd gaut-0.6.0/dist
  shasum -a 256 -c SHA256SUMS
)
.toolchain/gaut-0.6.0/dist/gaut build . work/mut
)
```

```sh
export PATH="$PWD/work:$PATH"
mut version
mut graph second
mut affected
mut build --affected
mut test --affected
mut run independent 'one argument'
mut package first
tar tf .gaut-work/packages/first.tar
```

The example contains three programs. After the first build, `mut affected` prints nothing. Edit [value.gaut](examples/shared/value.gaut) and run it again. It lists `first` and `second`, leaving `independent` alone. Restore the original contents and both are clean again. No commit is required.

## Use in another repository

Keep the executable on PATH. Place the same verified Gaut distribution under `.toolchain/gaut-0.6.0` **in the new workspace**. Add `/.toolchain/` and `/.gaut-work/` to its Git ignore file. Each project keeps its normal `gaut.project`. Put one [gaut.workspace](gaut.workspace) at the repository root and run mut there.

```text
gaut 0.6.0

project second examples/second
needs first
test check

project first examples/first
test check

project independent examples/independent
test check
```

| Directive | Meaning |
|---|---|
| `gaut 0.6.0` | Required first non-comment line. Only this version is supported. |
| `project ID DIRECTORY` | Declare a native project using a directory relative to the root. IDs contain lowercase ASCII letters, digits, internal hyphens or underscores, up to 32 characters. |
| `needs ID ...` | Optional build prerequisites, separated by spaces. Forward references work. Cycles and unknown names fail before compilation. |
| `test ARG` | Run the program with one literal argument. Use `test -` for no arguments. Omitting this directive skips execution and prints a notice during testing. |
| `input PATH` | Include an extra project-relative file, such as a test fixture, in change detection. Repeat up to 20 times. |
| `bundle EXECUTABLE` | macOS only. Package the executable with the project's Info.plist. Use its CFBundleExecutable name. Uppercase letters are allowed here. |

Options belong to the preceding project. Use one directive per line. Blank lines and lines starting with `#` are ignored. Paths may contain spaces. Source bindings, including active platform adapters and macOS imports, come from the existing Gaut manifests. A shared source needs no extra declaration. A `needs` edge sets ordering and propagates changes, without adding modules to the compiler.

## Commands

| Command | Behavior |
|---|---|
| `mut build [ID]` | Build all projects or the named project and its prerequisites in dependency order. |
| `mut test [ID]` | Build and run configured tests in the same order. Stop at the first failure. |
| `mut run ID [ARG ...]` | Build the selected closure and run just ID. Arguments go directly to the program. stdout and exit status are passed through. |
| `mut graph [ID]` | Print project names, normalized input paths and explicit build edges. |
| `mut affected [ID]` | Compare source and executable contents against the last successful local build. Print one affected ID per line. |
| `mut build --affected` | Rebuild only affected projects. |
| `mut test --affected` | Include projects that have been built but have not passed their configured tests for the current inputs. |
| `mut package [ID]` | Rebuild and write one deterministic ustar archive per selected product. Run tests separately before distributing. |
| `mut version` | Verify the native compiler binary against the pinned release SHA-256. `mut --version` prints the CLI version alone. |

Executables are in `.gaut-work/bin/`. Archives in `.gaut-work/packages/` contain either one executable or a minimal `ID.app` with Info.plist and Contents/MacOS/EXECUTABLE. Packaging does not sign, notarize, upload or publish anything.

## Change detection and limits

The CLI hashes the active files, project manifest, configuration, compiler identity and prerequisite fingerprints using Gaut's SHA-256 module. Separate local receipts in `.gaut-work/built/` and `.gaut-work/tested/` include the output hash. Missing files that are required as inputs are errors. Missing or modified outputs, failed retries and absent receipts require another build. A newly cloned workspace starts cold. Tests depending on external state should use a full `mut test`.

Use trusted workspaces. Building runs the pinned compiler. Running or testing executes project code with your own permissions. The CLI does not sandbox programs. Keep one writer per output directory. Use separate checkouts or exports for concurrent builds.

Up to 64 projects, 16 KiB per manifest, 960-byte combined paths, 320 KiB per hashed file, 16 KiB per Info.plist and 254 forwarded arguments. Inputs must stay inside the workspace with no symlink components. Project sources also follow the compiler's own limits. macOS arm64 is runtime-tested. Linux arm64 is cross-built only. To build on Linux use the release's `dist/gaut-linux` compiler.

## Development

With the CLI built at `work/mut`, run the integration suite on Apple Silicon.

```sh
.toolchain/gaut-0.6.0/dist/gaut run tests
```

The suite creates a fresh disposable workspace under `work/`. It intentionally exercises errors, including bad source, failed tests, cycles and an invalid compiler copy. Look for the final PASS and exit status 0.

[MIT license](LICENSE). The separately downloaded Gaut distribution includes its own license.
