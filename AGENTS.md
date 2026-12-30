# unwolf: context for AI sessions

unwolf decrypts, extracts and repacks Wolf RPG Editor archives (`.wolf`). It is
a Rust port of [UberWolf](https://github.com/Sinflower/UberWolf), studied at
commit `f419137`: one crate, `crates/unwolf`, holding a library and the
`unwolf` command.

## Start of a session

1. Read `AGENTS.local.md` if it exists: the maintainer's own rules, the current
   state and the open items. It is private and kept out of git; where it differs
   from this file, it wins.
2. Run `git fetch && git status -sb` and say so if the clone is behind.
3. Read the top of `CHANGELOG.md` for the latest version.

## Where to look

- `docs/details.md`: read it before changing any behaviour. It has the state of
  each feature, every deliberate difference from UberWolf, and the module layout.
- `docs/plans/`: decisions behind a version, with their reasons.
- `crates/unwolf/src/lib.rs`: library example and stability promise.
- Header of `crates/unwolf/tests/real_games.rs`: how to test on real games.

## Rules of the port

- **UberWolf is the specification.** Behaviour follows the C++ source. A
  deliberate difference is added to "Differences from UberWolfCli" in
  `docs/details.md`, in the same commit.
- **The crypto is modified on purpose.** AES (key schedule) and SHA-512 are Wolf
  RPG variants. Standard crates give wrong results, and what looks like a bug
  there usually matches the original: compare with the C++ source first.
  `scripts/check-constants.py <UberWolf checkout>` checks the constant tables.
- **The order of `modes::default_modes()` is an interface**: the index is the
  value given to `-p N`.
- **Archives are untrusted input.** Reads are bounds-checked, entry names with
  `..`, separators or absolute paths are rejected, and extraction goes through a
  temporary folder renamed on success.

## Library API

Applications use the crate from crates.io with `default-features = false`, so
the library must build without the `cli` feature.

- Stable: `game`, `dxa`, `modes`, `config`, `protkey`, `unprotect`, `Error`.
  `#[doc(hidden)]` modules are outside the stable API.
- New public enums and result structs are `#[non_exhaustive]`; `Session` stays
  `Send`.
- 0.2.x versions only add things. A breaking change means 0.3.0 and a migration
  section in `CHANGELOG.md`.

## Finishing a change

- A fix comes with a test that fails on the old code.
- CI (`.github/workflows/ci.yml`) is the gate: format, Clippy and tests with and
  without `cli`, docs, Rust 1.85. Its semver job never fails the run: open its
  output when the API changed.
- Add user-visible changes to `CHANGELOG.md`.
- Report "matches UberWolfCli" only for a comparison made on a real game;
  otherwise write "tested on synthetic data".

## This repository is public

Commits, issues and release notes hold only what anyone may read. Call games
"a real Pro 3.7 game", never by title, and leave out personal details. Game
files, archives, executables and extracted output stay out of git: check
`git status` before each commit.
