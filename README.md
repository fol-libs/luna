# luna

A complete Lua 5.4 stackless interpreter, compiler, cycle-collecting garbage collector, and pure functional configuration evaluator written in [FOL](https://github.com/fol-lang/fol) — ported from [onix-os/luna](https://github.com/onix-os/luna).

## Features

- **Lua 5.4 runtime:** register-based bytecode VM (`ent Opcode` jump table), full lexer/parser/compiler, binary chunk `string.dump`/`load`, coroutines, `<const>`/`<close>` TBC unwinding, metamethods, weak tables, ephemerons, and `__gc` finalizers.
- **Full standard library:** `base`, `coroutine`, `string` (patterns, `format`, `pack`/`unpack`), `table`, `math`, `utf8`, `os`, `io`, `package`, and `debug` (hooks, locals, upvalues, traceback).
- **Pure functional mode (`luna eval` / `luna build`):** deterministic sandbox with frozen globals, `import`/`read_file`/`read_dir` confined to `--root`, fuel & memory limits, SHA-256 content-addressed caching (`--cache`), recorded host APIs (`--api`/`--record`/`--returning`), and schema validation (`--schema`).
- **Standard functional library (`lib.*`):** 56 helpers, `lib.types` schema system, NixOS-style `lib.modules.evaluate` fixpoint module system (`mk_if`, `mk_default`, `mk_force`, `mk_merge`), and canonical JSON, TOML, YAML, and INI codecs.
- **Standalone Lua CLI (`luna run`):** run Lua scripts, `-e` snippets, or an interactive REPL.

## Usage

```sh
# Evaluate a pure functional config to canonical JSON, TOML, YAML, INI, or raw text
luna eval config.lua --pretty
luna eval config.lua --format toml --input-string home="$HOME" --cache .cache
luna eval config.lua --hash --files --declarations

# Materialize generated files into a directory with manifest tracking
luna build home.lua --input-string home="$HOME" --out "$HOME" --attr home.files

# Print lua-language-server definitions for lib, inputs, import, read_file, read_dir
luna definitions > .luna.d.lua

# Run full Lua 5.4 scripts, snippets, or the interactive REPL
luna run script.lua
luna run -e 'print(1 + 2)'
luna run -i
```

Key options for `eval` and `build`: `--json`, `--pretty`, `--format <json|toml|yaml|ini>`, `--raw`, `--input NAME=JSON`, `--input-string NAME=TEXT`, `--inputs FILE`, `--api NAME`, `--record PATH`, `--returning PATH=JSON`, `--value PATH=JSON`, `--schema FILE`, `--cache DIR`, `--root DIR`, `--fuel N`, `--memory BYTES`, `--declarations`, `--hash`, `--files`, `--out DIR`, `--attr PATH`, `--force`.

## Project Layout

| Module | Role |
| :--- | :--- |
| `src/value/` | `Value`, `Constant`, `Opcode`, `LuaErr`, numeric/float/byte helpers |
| `src/heap/` | Arena-allocated VM heap, hybrid array+hash tables, weak/ephemeron mark-and-sweep GC |
| `src/compiler/` | Lua 5.4 lexer, parser, AST, bytecode emitter, and binary chunk serializer |
| `src/vm/` | Stackless VM burst loop, metamethod continuations, coroutines, TBC/error unwinding |
| `src/stdlib/` | Full Lua 5.4 standard library modules and pattern engine |
| `src/functional/` | Pure sandbox, `DataStore`, JSON/TOML/YAML/INI codecs, cache, manifest writer, `lib.lua` |
| `src/app/` | CLI parser, `eval`/`build`/`definitions`/`run` commands, and REPL |
| `test/main.fol` | 94 test suites (upstream scripts, PUC-Rio `strings.lua`, parity, and adversarial hardening) |

## Performance vs Rust `onix/luna`

Benchmarked with `fol 0.3.13` release build (`1.80 MiB` stripped, including `run`/REPL) against Rust `onix/luna` release interpreter (`1.40 MiB`, `opt-level = "s"`, LTO) on an i7-13700KF with byte-for-byte identical stdout and full source compilation on every run:

| Workload | Rust `onix/luna` | FOL `luna` | Ratio |
| :--- | ---: | ---: | ---: |
| `alloc_gc_50k` | 10.84 ms | 10.50 ms | **0.97×** |
| `table_sort_10k` | 6.98 ms | 7.15 ms | **1.03×** |
| `string_patterns_5k` | 22.00 ms | 24.91 ms | **1.13×** |
| `home_warm_cache` | 1.14 ms | 1.30 ms | **1.14×** |
| `modules_eval_20` | 9.98 ms | 11.86 ms | **1.19×** |
| `home_cold` | 9.50 ms | 12.52 ms | **1.32×** |
| `fib_24` | 16.82 ms | 22.25 ms | **1.32×** |
| `startup` (`return 1 + 1`) | 3.98 ms | 5.28 ms | **1.33×** |
| `int_loop_200k` | 6.83 ms | 11.61 ms | **1.70×** |

## Building & Testing

Requires the [FOL](https://github.com/fol-lang/fol) toolchain (`>= 0.3.13`, provided by `flake.nix`). Build recipes live in `.make.lua` for [oslo](https://github.com/termworks/oslo):

```sh
oslo make build            # release binary -> .fol/install/bin/luna
oslo make test             # run all 94 test suites
oslo make check            # typecheck and verify proofs
oslo make verify           # fmt-check + check + test
oslo make install          # install into $PREFIX/bin (default ~/.local/bin)
```

Or invoke `fol` directly:

```sh
fol code --profile release build
fol code test
```

## License

MIT. See [LICENSE](LICENSE).
