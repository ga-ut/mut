# 뭇 · mut

Build several [Gaut 0.6](https://github.com/ga-ut/lang/releases/tag/v0.6.0) programs with one command. **뭇** means “many” in Korean.

Put ordinary `gaut.project` programs together. Run `mut` to see what needs doing. The active source bindings in each manifest tell mut which programs share a file. There is no project registry, build graph to maintain, daemon or Git requirement. The CLI is written in Gaut.

## Install mut 0.2.0

The [release](https://github.com/ga-ut/mut/releases/tag/v0.2.0) includes native binaries for Apple Silicon and Linux ARM64. Each archive contains `mut` and the two MIT license notices. To install in the current project's `work/` directory, run this from its root. The command replaces `work/mut` after verifying the archive.

```sh
(
set -eu
case "$(uname -s)-$(uname -m)" in
  Darwin-arm64) platform=macos-arm64; sha=4473531280c35534e86cf0bb50e0c5c91cfd52e9ff79cd6b1fc9d4c754a1ed4e ;;
  Linux-aarch64) platform=linux-arm64; sha=97e659d454a877c0f40866540285b6717af7f417f23b0de89864a66a0256e196 ;;
  *) echo "Requires macOS or Linux on ARM64" >&2; exit 1 ;;
esac
mkdir -p work
tmp=$(mktemp -d work/install.XXXXXX)
trap 'rm -rf "$tmp"' EXIT
name="mut-0.2.0-$platform"
curl -fsSL "https://github.com/ga-ut/mut/releases/download/v0.2.0/$name.tar.gz" -o "$tmp/mut.tar.gz"
printf '%s  %s\n' "$sha" "$tmp/mut.tar.gz" > "$tmp/SHA256SUMS"
if command -v sha256sum >/dev/null; then
  sha256sum -c "$tmp/SHA256SUMS"
else
  shasum -a 256 -c "$tmp/SHA256SUMS"
fi
tar -xzf "$tmp/mut.tar.gz" -C "$tmp"
"$tmp/$name/mut" --version
mv -f "$tmp/$name/mut" work/mut
)
```

Building programs requires [Gaut v0.6.0](https://github.com/ga-ut/lang/releases/tag/v0.6.0) under `.toolchain/gaut-0.6.0`. Run `./work/mut version` from the project root to check the compiler. The macOS binary has an ad hoc signature. It is not notarized.

## Build from source and try the example on Apple Silicon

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
mut
mut graph examples/shared/value.gaut
mut test examples
mut run independent 'one argument'
mut package first
tar tf .gaut-work/packages/first.tar
```

The [first](examples/first/gaut.project) and [second](examples/second/gaut.project) examples both use [value.gaut](examples/shared/value.gaut). Add a comment to that file, then run `mut test examples/shared/`. Only those two programs rebuild and test. Run it again with no changes and nothing runs. Editing only `examples/first/main.gaut` affects just first.

## Use it on your own programs

Put the verified distribution under `.toolchain/gaut-0.6.0` in the project tree. Ignore `/.toolchain/` and `/.gaut-work/` in Git. Run mut from a trusted common parent. No special directory layout is required.

```ini
[modules]
shared = ../shared/value.gaut
app = main.gaut

# mut test check
```

The last line is optional. Gaut ignores these comments, so direct builds still work. Write each directive on its own line, starting with `# mut ` and using a single space inside that prefix. Options apply to the entire program.

| Option | Meaning |
|---|---|
| `# mut test check` | Test by launching the executable with one literal argument. Use `# mut test -` for no arguments. Omit to skip execution. |
| `# mut input fixtures/sample.txt` | Include a project-relative file in the test fingerprint. Repeat up to 20 times. The test is responsible for reading its data. |
| `# mut bundle MyApp` | Package a macOS app using the adjacent Info.plist and its CFBundleExecutable name. |

### Select by path

- No paths selects the whole visible tree. Hidden entries, `work`, `node_modules` and symlink directories are skipped during discovery.
- A file selects its consumers. A directory selects programs under it and consumers of inputs under it. Matching uses normalized path components, with the spelling from the manifest. Multiple paths form a union. A miss fails before building.
- A unique program folder name works as shorthand when no such path exists in the current directory. Use the exact relative path to disambiguate. `mut run` always targets one program directory. Use `mut run .` for the root program.
- To select independent repositories from their parent, use e.g. `mut build editor/ viewer/`. When every argument names a directory containing its own pinned compiler, only those trees are walked. Use disjoint roots. Otherwise mut searches from the working directory so it can find other consumers. Each program uses the nearest pinned distribution up to that directory.
- The current directory is the boundary for relative paths, outputs and child processes. Changing the working directory creates a separate build cache. The CLI never consults Git history.

### Commands

| Command | Behavior |
|---|---|
| `mut` or `mut status [PATH ...]` | Show each path with its next step, `build`, `test` or `ready`. Ready includes programs without tests. |
| `mut build [PATH ...]` | Compile stale or missing executables. |
| `mut test [PATH ...]` | Build as needed and run pending tests. Stop at the first failure. |
| `mut build --all`, `mut test --all` | Force a rebuild and, for test, rerun checks. Paths can follow the flag. Use for tests depending on external state. |
| `mut run PROGRAM [ARG ...]` | Build if needed and run, passing through arguments, stdout and exit status. |
| `mut package [PATH ...]` | Build if needed and always write a deterministic ustar archive. Test separately before distributing. |
| `mut graph [PATH ...]` | Show normalized manifests, active inputs, test files and bundle metadata. |
| `mut affected [PATH ...]` | List only paths that need compilation, one per line. |
| `mut version` | Check the current directory's compiler SHA-256. `mut --version` only prints the CLI version. |

Executables are under `.gaut-work/bin/`, archives under `.gaut-work/packages/`. The output key is the folder name or `root` for the current directory. Duplicate names and names starting with @ use @ followed by a path digest. A tar contains one executable or a minimal `NAME.app`. Packaging does not sign, notarize, publish or upload anything.

### Migrating from 0.1

Move `test`, `input` and `bundle` lines to the matching manifest with the `# mut ` prefix. Remove `gaut.workspace` and drop `--affected`. Use paths in scripts that previously parsed project IDs. Builds now run in path order. Shared files need only their ordinary Gaut bindings. If a build actually consumes generated output, produce it explicitly before invoking mut. The old `needs` ordering directive is unsupported. Discovery stops at an old workspace file to avoid silently dropping its checks.

### Invalidation and limits

Mut fingerprints the selected module names, order, paths, contents and pinned compiler identity. Build and test receipts also verify the actual executable. Test arguments and extra files affect only tests. Info.plist is read when packaging. A failed test stays pending without forcing a successful build to run again. Use one writer per output tree. Tests and programs run with your permissions.

Limits include 64 programs and 64 selectors, a 1 MiB directory queue, 16 KiB manifests and Info.plist, 960-byte combined paths, 320 KiB per hashed file, 99-byte tar member names and 254 forwarded arguments. Paths must stay inside the working directory without symlink components. Gaut compiler limits also apply. The integration suite runs on macOS arm64. The Linux arm64 build was smoke-tested under QEMU with the three example programs.

## Development

With `work/mut` built, run the native integration suite on Apple Silicon.

```sh
.toolchain/gaut-0.6.0/dist/gaut run tests
```

The suite creates a disposable tree under `work/`. Expected failures include bad source, an invalid compiler, an old workspace, invalid directives and a failing test. Look for the final PASS and exit status 0.

[MIT license](LICENSE). The separately downloaded Gaut distribution includes its own license.
