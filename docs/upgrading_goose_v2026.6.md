# Goose v2026.6 migration record

The project now targets Goose v2026.6. The compiler release notes are at
<https://github.com/aardappel/goose/releases/tag/v2026.6>.

## Compiler and platform

- Platform: macOS arm64, macOS `26.6.2`.
- Compiler: `goose v2026.6` (runtime `7dae532b125a`) from the official
  `goose-v2026.6-macos-arm64` archive, SHA-256
  `5630064dfe42fab06e43f198e3a37586cf7bdb66e75b3a0ba72c23c0ee1b0452`,
  checked against the release's `SHA256SUMS`.
- Formatter: `goosefmt` built from the goosefmt checkout's `upgrade to 2026.6`
  commit, SHA-256
  `4a657c5780368260bb17abf18056b8eb33a1eace6750f94e8c5c10f4c3e2a04a`.
- Native toolchain: Apple clang 17.0.0, Ruby 2.6.10, Task 3.53.1.
- The v2026.5 comparison compiler is the official macOS arm64 release
  (`goose v2026.5`, runtime `e5a0f153665a`), SHA-256
  `2f0d3ae7d2cb71680fa40cba4ecd26b0851ad20597004155b6836fe9900c80f8`.

## Migration findings

- The unmodified v2026.5 tree built and passed `task build`, `task example` and
  `task test` under v2026.6. No deprecated-extern or other compiler warning was
  emitted.
- v2026.6 adds the function modifiers `trusted` and `coro`. Discovery had a
  fixed list of rejected modifiers, so a `trusted` or `coro` test or hook was
  skipped as an ordinary declaration. `goosetest list` then reported a smaller
  inventory with status 0, and a test whose body called an assertion failed much
  later as a compiler error about a missing `goosetest::run_case` ancestor. Both
  modifiers are now rejected with `unsupported test or hook declaration
  modifiers` and status 2, matching the other unsupported modifiers.
- The same two modifiers were missing from the coverage source index. A
  `trusted` or `coro` function was left out of the report's denominator without a
  warning, so the percentage was too high: a module with two of four functions
  modified reported 2/2 functions, 100%, instead of 3/4. Both modifiers are now
  indexed, and the same module reports 3/4 with the never-resumed coroutine
  listed as uncovered.
- The rebuilt formatter now keeps a space before `as` after a closing `)` or `]`.
  Eleven shipping files, 26 casts, were reformatted. The compiler accepts both
  spellings; only whitespace changed. The inert `.goose.data` snapshots that
  carry the old spelling are excluded from style checks and were left alone.
- Goose rejects a bare carriage return in source, in v2026.5 and in v2026.6
  alike. No shipping, fixture or generated Goose file contains one; line endings
  are LF or CRLF.
- The compiler's new features, linear handles, coroutines, `const assert`,
  `.index_of(r, msg)` and the 64-bit `mul_hi`, `mul_wide`, `add_carry` and
  `sub_borrow` helpers, are not used by this project. No standard-library
  function the project calls changed behavior.
- The 45 reserved words that govern importable directory and file names are
  unchanged. `trusted`, `coro`, `linear`, `yield` and `resume` are contextual
  and remain valid identifiers and module names.
- Nothing in the project parses the compiler's success text. Coverage probes the
  C compiler, not Goose. The self-host coverage report is identical under both
  compilers: 714 of 780 functions, with the same warnings.

## Verification

Using the exact v2026.6 compiler above, from the repository root:

- `task build` passed and built `build/goosetest`.
- `task example` passed; all four basic consumer cases passed.
- `task test` passed; all 25 independent verification steps passed, including
  the self-host suite, every failure-contract matrix, the configured targets and
  the external consumer matrices.
- `task check` passed 406 repository cases and four basic consumer cases, the
  configured-target checks, and style checks on 195 Goose files.
- A CLI installed into a temporary prefix ran an external copy of the basic
  example from an unrelated directory. It returned 0 with all four cases passing
  and exactly 1 after one assertion was made to fail.
- Each new regression test fails on the tree with only its fix reverted and
  passes on the final tree: the modifier rejection for discovery, and the function
  count and names for the coverage index.

The v2026.6 suite is verified on macOS arm64 only. Linux x86_64 was last
verified with v2026.5, and Windows has not been tested.
