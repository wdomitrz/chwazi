# chwazi

Chwazi Finger Chooser: put two or more fingers on a phone screen and it picks one
at random. A Rust rewrite of the original JavaScript PWA — the rules, the state
and the drawing are all Rust, compiled to WebAssembly; the page is a static shell
and a service worker.

Everything runs on the device. Nothing is stored and nothing is sent anywhere.

## Build

Two builds, in this order, because there are two targets:

```sh
rustup target add wasm32-unknown-unknown

# 1. the app itself
cargo build --locked --lib --target wasm32-unknown-unknown --release
wasm-bindgen --target web --no-typescript --out-dir dist --out-name app \
  target/wasm32-unknown-unknown/release/chwazi.wasm

# 2. the rest of the static site
touch build.rs
cargo build --release --locked
```

`Cargo.toml` asks for `wasm-bindgen = "0.2"` and `Cargo.lock` records the one
version that means; the generator must be that version. A mismatch produces
bindings the page will not load, and it fails with "Chwazi could not start".

`dist/` is the whole publishable artifact: eight static files, no server and no
binary. Serve it with anything — `python3 -m http.server` in `dist/` is enough.

## Verify

```sh
cargo test --locked
cargo clippy --all-targets -- -D warnings
cargo clippy --lib --target wasm32-unknown-unknown -- -D warnings
```

87 tests, no browser: 56 over the pointer state machine in `src/chooser.rs` and 31
over the committed shell in `tests/shell.rs`.

## How it works

Each finger down becomes a player: a filled disc, a black gap, and a ring — 80px
across, pulsing between 0.935× and 1.065× its size, in a colour spread around the hue
wheel by `hsl(pointerId * 223 + 263, 100%, 40%)`. The sizes are measured off
screen recordings of the native app, not guessed, and the canvas is drawn at the
screen's full pixel density so the edges are smooth; the timing is taken from
kraphtuos/chwazi. Each ring arrives as a light track and a spinning wedge of
the player's colour eats it as the draw runs; the winner's ring keeps the
wedge's colour. Two or more players and 2500ms of stillness choose one at
random; the losers fade out and shrink away under the winner's colour as it
floods the screen, the winner's own mark is left visible as a hole in it, and
after a hold the colour recedes and the winner dissolves with it — or a touch
cancels it at once — leaving the app ready again 1.5 seconds after the winner
lifts. Marks whose fingers lift dim and fade as they shrink away rather than
vanishing, marks are stacked oldest-first so the newest finger is on top, and
each mark breathes out of step with the others.

`src/chooser.rs` is all of that, with no DOM and no clock, which is why it can be
tested exhaustively. `src/ui.rs` is the thin browser layer around it. See
[AGENTS.md](AGENTS.md) for the details and the two subtleties of the original.

## License

AGPL-3.0-only. Rewritten from `github.com/wdomitrz/chwazi`, also AGPL-3.0.
