# Contributing to rust-radar

Thanks for helping. Bug reports, fixes and small features are all welcome. For
anything bigger, open an issue first so we can agree on the approach before you
spend time on it.

## Layout

| Path       | What it is                                                                 |
|------------|----------------------------------------------------------------------------|
| `src/`     | The server: pollers for NOAA MRMS and NHC, the archive, tile rendering, HTTP |
| `web/`     | The map page (MapLibre, plain JS, no build step)                           |
| `tests/`   | Rust integration tests; `tests/fixtures/` holds recorded NOAA data         |
| `desktop/` | Tauri Linux app that runs the server in-process. Separate Cargo workspace  |
| `deploy/`  | Scripts and config for running the server behind nginx on Ubuntu           |
| `docs/design/` | Design notes explaining why the server and desktop app work the way they do |

## Build and test

```bash
cargo run --release                      # server at http://127.0.0.1:8080
cargo test                               # Rust tests
node --test 'web/*.test.js'              # frontend logic tests (Node 21+)
```

Desktop app (needs `libwebkit2gtk-4.1-dev librsvg2-dev` and `cargo install tauri-cli --version '^2' --locked`):

```bash
cd desktop && cargo run
```

## Before you open a pull request

- `cargo fmt` and `cargo clippy --all-targets -- -D warnings` are clean.
- `cargo test` and the node tests pass.
- **Tests never touch the network.** Fetching goes through the `Fetcher` trait
  (`src/fetch.rs`); tests use `FakeFetcher` from the same file, with data
  from `tests/fixtures/`. If you need a new fixture, keep it small.
- Be gentle with the public data servers. Don't lower poll intervals or add
  parallel downloads without a good reason.
- Commit messages follow the existing style: `feat: …`, `fix: …`, `docs: …`,
  `refactor: …`, `ci: …`, with a scope where it helps (`fix(desktop): …`).
  Say what changed and why in plain words.

## License

By contributing, you agree that your contributions are licensed under the
same terms as the project (see the License section of the README).
