# chwazi

Chwazi Finger Chooser: a multi-touch finger chooser for a phone passed around a
table. Every finger on the glass becomes a coloured circle; after 2500ms of
stillness one of them is chosen at random and its colour takes the screen (the
wait is kraphtuos/chwazi's 500ms arrival plus 2000ms countdown; see the timing
table below). All
application logic, state and rendering are Rust. `cargo build` generates the
**static PWA** into `./dist` — a front-end-only site any file host can serve,
with no server and no runtime dependency on a binary. Nothing is stored, nothing
is sent anywhere.

AGPL-3.0-only. See `LICENSE`.

This is a standalone, private repository, seeded with the history of the public
JavaScript PWA it replaces (`github.com/wdomitrz/chwazi`). The rewrite keeps the
author's behaviour, geometry, colours and wording; the JavaScript is gone.

## Build and run

Two builds, because there are two targets. Nothing generated is committed.

```
# 1. the site: compile the crate to wasm and run the bindings generator
rustup target add wasm32-unknown-unknown
cargo build --locked --lib --target wasm32-unknown-unknown --release
wasm-bindgen --target web --no-typescript --out-dir dist --out-name app \
  target/wasm32-unknown-unknown/release/chwazi.wasm

# 2. the rest of the site
touch build.rs
cargo build --release --locked
```

Step 1 writes `dist/app.js` and `dist/app_bg.wasm`; step 2 adds the six files
`build.rs` owns. The order matters: step 2's cache hash covers the wasm, so
running it first would pin a version to whatever the previous build left behind.

The `touch build.rs` is not redundant. `build.rs` writes into the source tree
rather than `OUT_DIR`, so Cargo cannot see that anything changed and will not
re-run it for a second identical invocation, leaving a `dist/` with the two wasm
artefacts and none of the six shell files — the exact half-built site this shape
of project has already had.

`Cargo.toml` asks for `wasm-bindgen = "0.2"` and `Cargo.lock` records the one
version that means, because `wasm-bindgen-futures`, `js-sys` and `web-sys` each
depend on an exact `wasm-bindgen`. The CLI must be that version — a mismatched
generator emits bindings the runtime will not load, and the page then fails to
start with "Chwazi could not start". Both workflows read the version from
`Cargo.lock` instead of naming it, so there is nothing to keep in step. In a
bare or non-login shell call it by absolute path (`~/.cargo/bin/wasm-bindgen`).

There is **no `[[bin]]`, no run step and no server**: this is a browser-only app,
so the build is the whole story. `dist/` can be published by nginx, Caddy, GitHub
Pages or `python3 -m http.server`.

### After any change to the chooser or the drawing

Run **both** steps again, in order. Neither artefact is committed, so there is
nothing to forget to commit, but a `dist/` built from a stale wasm will ship an
app that predates the source.

## The static site

Eight files, none of them committed:

- `app.js` and `app_bg.wasm` come from `wasm-bindgen` (step 1). They are the app
  itself and exist nowhere else in the tree.
- `index.html`, `icon.svg`, `icon-192.png`, `icon-512.png`,
  `manifest.webmanifest` and `service-worker.js` are written by `build.rs` during
  step 2.

`build.rs` writes only the files it owns, each under a scratch name and renamed
into place, so a host serving `dist/` never sees a half-written file. It does not
replace the directory, because the wasm step owns two files in there.

The service worker's cache name is derived from the bytes of every other file in
`dist/`, **including `app_bg.wasm`**, and from the worker's own source. So a
change to the Rust invalidates the cache, and so does a change to the caching
logic.

Everything the shell references is relative (`./app.js`,
`new URL('./', self.location.href)`, `start_url: "./"`), so one build works from
any subdirectory.

## Timings and sizes

The **sizes** are measured off screen recordings of the native app, and where each
number came from is recorded, because a number nobody can re-derive is a number
nobody can correct. The **timings** were retimed in December 2026: the user asked
for the timing of [kraphtuos/chwazi](https://github.com/kraphtuos/chwazi) — a
faster, snappier feel than the native app — but for nothing else from it, so the
geometry, colours and drawing here are untouched and every duration below names
the constant it was taken from.

| | value | where it came from |
|---|---|---|
| `REGISTRATION_TIME_MS` | 500 | kraphtuos `RING_BUILD` (was 750; native measured 620) |
| `DRAWING_TIME_MS` | 2000 | kraphtuos `SELECT_DELAY` (was 2400; the original web app's 2500) |
| `CHOSEN_PLAYER_ANIMATION_TIME_MS` | 600 | kraphtuos `ANIM_ONE` (was 300; native measured 130) |
| `RESTART_DELAY` | 1500 | kraphtuos `HOLD_TIME` 0.8s + `EXIT_ONE` 0.7s (was 2000) |
| `SHRINK_TIME_MS` | 380 | kraphtuos `SHRINK_TIME`, a lifted mark shrinking away |
| `RECEDE_MS` | 700 | kraphtuos `EXIT_ONE`, the flood receding after the hold |
| `CANCEL_MS` | 320 | kraphtuos `EXIT_FAST`, a touch whooshing the flood away |
| `SPIN_SPEED_RAD_PER_S` | 4.5 | kraphtuos `SPIN_SPEED`, the countdown wedge's spinning start |
| halo track tint | colour +55% lightness | kraphtuos `lerp_col(col, white, 0.55)` |
| `SCALING_PERIOD_MS` | 1570.8 | kraphtuos bobs at 4 rad/s → 2π/4 ≈ 1570.8ms (native measured 808) |
| pulse desync | id × 2.3 rad | kraphtuos's per-ring bob seed, `(seed * 2.3) mod 2π` |
| `MAX_PULSE_SCALE` | 0.065 | pulse extremes 53.3 and 60.7 CSS px on an indicator-off recording |
| whole mark | 80 CSS px across | a player circle is 241 native px on a 1080px/3x screen |
| `MARK_RADIUS` | 57 | the ring band's outer edge, measured on indicator-off frames |
| `DOT_COLOUR` | rgb(252,202,150) | sampled from the mark's centre |
| `COLOUR_LIGHTNESS` | 49% | median over 1184 saturated pixels; the web app's 40% |

The wait a player feels is `REGISTRATION_TIME_MS + DRAWING_TIME_MS` — 2500ms from
the last change to who is on the glass, exactly kraphtuos's `RING_BUILD +
SELECT_DELAY` — and the glass is ready again `RESTART_DELAY` (1.5s) after the
winner lifts: 800ms of hold, then the flood receding over `RECEDE_MS`, the same
two beats kraphtuos plays. A touch during the result cancels it outright, so in
practice the wait ends when the next hand lands.

## Exits and the reveal, December 2026

Five behaviours adopted from kraphtuos/chwazi, on the user's list; the geometry
and colour of the marks are still this app's own.

- **Lifted fingers shrink away** (`SHRINK_TIME_MS`, smoothstep, anchored to the
  lift) instead of vanishing between frames. A departing mark is still in the
  map until its shrink finishes — `len`, the draw candidates, the draw clock
  and the two-player minimum all ignore it, so it can never win and never hold
  a window open. `tick` sweeps finished marks. The mark also **dims and fades**
  on its way out: `LIFT_DIM` (0.7) the moment its finger leaves, then its
  opacity follows its shrink down to zero (`Player::lift_alpha`), so a leaving
  mark steps back from the ones still on the glass and is gone rather than
  just deflated.
- **The losers are swallowed** rather than removed at the draw: they fade out
  and shrink under the winner's colour along the flood's own progress (gone by
  the halfway point of the wipe, at two thirds of their size — `SWALLOW_AT_HALF`)
  and their fingers — still on the glass — re-emerge as the colour later leaves.
- **Marks stack by arrival.** The draw order is oldest finger first, newest on
  top (`players_in_draw_order`, sorted by `joined_at` then id), because a
  pointer id is not an arrival order — ids arrive in whatever order the browser
  hands them out — so stacking by the map's id order would shuffle overlapping
  rings mid-round.
- **The reveal eases.** The hole closes on `1-(1-r)²` (kraphtuos's shape —
  most of the colour arrives early instead of stalling while the hole is
  huge). The winner's mark keeps its own size: the user asked for that growth
  taken back out, so the flood is the reveal and the mark is not rescaled.
- **The flood recedes after the hold.** `RESTART_DELAY` is 800ms of hold plus
  700ms of recede (`HOLD_SHARE` divides them); the hole re-opens on the same
  smoothstep, the winner dissolves along with it (`winner_dissolve`, the
  reference's `ws = 1 - flood_exit()`), and the reset clears an already-empty
  picture at the end of the recede.
- **The cancelled flood is drawn over the fresh round** (last, after the
  marks), so the colour sits on top of the round already starting underneath
  it. The winner breathes on its own pointer-id phase, not a zero offset.
- **A touch cancels the result.** A `pointerdown` while a winner is showing
  hands the flood to an overlay (`CANCEL_MS`, the reference's back-dating
  through `inv_smoothstep`, so a cancel mid-recede continues from the exact
  size the flood was at — `set_viewport` keeps the screen current because that
  arithmetic is *not* viewport-free), spends the result, and keeps every finger
  still on the glass as the players of the fresh round. The cancelling touch
  itself is not a player.

## The halo, December 2026

The two loadings are now the reference's own halo mechanism, on this app's band
geometry — the user asked to "handle it the same way":

- The **track**: a light tint of the player's colour (its lightness raised 55%
  of the way to white, the reference's `lerp_col(col, white, 0.55)`), unfurling
  both ways from the mark's own random `load_origin` as the finger arrives.
  Round caps while partial. This replaces both the old "ring is the loading"
  sweep and the darker resting ring.
- The **wedge**: the player's full colour growing over the track as the draw
  window runs, from a per-finger angle that spins —
  `wedge_angle(t) = (SPIN_SPEED_RAD_PER_S · elapsed + id × 2.3) mod 2π`. The
  modulo is load-bearing: iOS reports ids near 1.7e9, and an arc whose start
  angle is astronomically large is one Safari silently refuses to draw.
- A **winner's ring keeps the wedge's colour**; a player still waiting shows
  the track. The old `RING_DARKEN` darker-ring-at-rest is gone — the mark's
  disc and ring are one colour once loaded, and `ring_color` with it.
- The per-draw `draw_origin` is gone with the old per-draw sweep: the halo is
  per finger. `draw` takes no angle, and `Chooser::draw_origin` is gone.

Each mark's pulse is desynced by its pointer id —
`pulse_phase_for` spreads ids around the cycle with the reference's ×2.3 rad —
so a table of fingers breathes organically instead of in unison. The amplitude
and period are still this app's own.

The sizes above changed most from the 2013 original, and both changed for the
same reason: the original's values are a third to a quarter again as slow as the
app people actually use.

**The mark is a solid disc with a pale dot at its centre.** That is all of it: no
gap, no separate ring, and the colour runs unbroken from 13 to 36 CSS px with black
outside 40.

Two builds have now got this wrong, in opposite directions, and both were caught by
the recordings rather than by reasoning. The first merged a disc and a ring painted
edge to edge in one colour, which is a blob. The second "fixed" that by inserting a
3px black gap and a separate ring -- which the native app does not have either; I had
read them off a blurred 340px crop of a frame where two circles happened to overlap.

The white dot is what settled it, and for a reason worth keeping: it gives a frame
of video an unambiguous centre to scan radially from. Scanning out from the dot
shows one solid disc and nothing else, which no amount of squinting at a thumbnail
had managed to establish.

The dot is also why it *looks* the way it does rather than merely measuring right: a
disc of colour with a bright centre reads as a bead of light, which on a black screen
is the whole impression. `tests/shell.rs` pins the draw order, the sizes, the
lightness, and the absence of `destination-out` -- so a ring that comes back as a
draw call rather than as a constant cannot slip through.

**Smoothness is resolution, not anti-aliasing.** The canvas is sized to
`innerWidth × devicePixelRatio` (capped at 3) and drawn through a transform of the
same ratio, so a 40px circle is rasterised across 120 device pixels rather than
40 and stretched by the compositor. Sizing it in CSS pixels -- as this did, and as
the 2013 original did -- is visible as jagged edges on any modern phone. All the
arithmetic stays in CSS pixels, so no constant and no test changed with it.

**The reveal is a smoothstep over the first half, then a hold.** Measured 5%, 51%,
83%, complete across five frames — so the fill is done at the halfway point and
the rest of the window is the winner resting in its own colour. That is why the
native one reads as a snap rather than a sweep, and it is not something a shorter
duration alone would have got: a *linear* radius is fastest exactly where the
screen is densest, so it appears to stall halfway.

`MIN_WINNER_RADIUS` is derived from the ring rather than carried over, so it moves
whenever the ring or the swing does. Its one invariant is the author's: at the top
of the pulse the fill clears the winner's own ring by exactly `CHOSEN_SEPARATION`.

A circle appears on the frame after `pointerdown` — the same frame the original
drew it on, because the original also mutated its map in the event handler and
drew on the next `requestAnimationFrame`. Nothing is deferred, queued or
throttled between a finger landing and its circle.

The note below that looks like a caveat about speed is not: `reduced-motion` is
about *whether* the pulse runs, not how fast, and the pulse's rate is the same in
either case.

## The icon

`assets/icon.svg` is the app's own drawing of the **Chwazi brand mark**: a black
square carrying the same 2×2 dot grid as the official Chwazi app — the chosen
dot yellow, the other three blue — drawn flat: four circles, no shading. It is
the committed source of
truth: never deleted, never replaced by a PNG. `build.rs` rasterizes the 192 and
512 install PNGs from it with `usvg` + `resvg` + `tiny-skia` and copies the SVG
itself into `dist/`, so the
favicon the shell links and the PNGs the manifest declares are the same drawing.

The SVG is published *and* precached. Leaving it out of `dist/` looks cosmetic —
the page still runs — but `caches.addAll` rejects the whole worker install on one
404, so the app silently loses offline support. `tests/shell.rs` derives the
service worker's `ASSETS` list and checks every entry against the files the build
publishes, which is what catches that.

## The manifest

`build.rs` assembles it, so its icon list cannot drift from what was actually
rasterized. `name` ("Chwazi Finger Chooser"), `short_name` ("Chwazi") and
`display` (`fullscreen`) are the original's. The original declared no colours at
all, so these are new and were chosen for one reason: **black**, because the app
is black from edge to edge, and a black splash is the only colour that does not
flash white between the launcher and the first frame. `start_url` and `scope`
are both `"./"`.

The manifest declares **no `id`**. The member is the app's install identity, and
it is resolved against `start_url`'s *origin*, not the manifest's directory —
so the literal `"./"` this repo once shipped resolved to the bare
`wdomitrz.github.io` for every app in the family at once. Android treats a
manifest whose id matches an installed app as an update of that app, not a new
one, which is why the second app in the family refused to install while the
first was present. Left out, identity falls back to `start_url` — this app's
own mount point — which is exactly the identity the original manifest produced.

For the same reason the worker **never serves the manifest from its cache**.
The manifest decides what an install *is*; a cached copy would let a fresh
install read a manifest older than the last change to it and re-derive a stale
identity — and the origin's Cache Storage survives an uninstall/reinstall, so
the stale copy would outlive the app it came from. The manifest stays in the
worker's precache list so a broken one still fails the install loudly, but its
fetch handler passes it to the network unconditionally.

## Tests

```
cargo clippy --all-targets -- -D warnings
cargo clippy --lib --target wasm32-unknown-unknown -- -D warnings
cargo test --locked
```

- `src/chooser.rs` has 56 unit tests over the pointer state machine: add, move,
  lift, cancel, the two-player minimum, every draw-timer restart rule, winner
  selection and its anchoring, the `RESTART_DELAY` reset and its boundary, the pulse, the
  winner-radius geometry, the loser's swallow fade and shrink, the arrival-order
  draw stacking and the colour formula. `tests/shell.rs` asserts the
  file mentions no DOM crate at all.
- `tests/shell.rs` (31 tests) asserts the invariants of the committed shell: the
  page loads the generated bindings rather than a hand-written wasm ABI, exactly
  one `<script>`, no absolute URLs, the original's viewport and
  `touch-action: none` survive, exactly one `__VERSION__`, no `skipWaiting`,
  `dist/` ignored, no build artefact tracked, the original `app.js`/`sw.js`/
  `manifest.json`/`index.html` are gone, and every file the worker precaches is
  published.

There are no browser tests, no Node and no Chromium. `dist/` is gitignored, so
the release gate's exported tree never has it; `.github/workflows/build.yml` runs
both build steps on every push and then inspects the result — eight files, no
strays, no unsubstituted `__VERSION__`, bindings that export.

## Code map

- `chooser.rs`: the whole app's behaviour, with no DOM, no clock and no canvas.
  `Chooser` holds the players, the draw window and the chosen player; `Player`
  holds a pointer id, a position and the instant it was chosen. Timing is passed
  in as `f64` milliseconds, so a test can place every event at an exact instant.
  The random draw takes an index rather than a generator: the browser picks one
  from `getrandom`, and a test picks the one it wants to assert about.
- `ui.rs`: wasm-only. Pointer events in, `requestAnimationFrame` out, and the
  canvas. It holds no rules — every radius, angle and colour it draws comes out
  of `chooser.rs`.
- `ui.html`: the static shell. One black canvas, one module script whose whole
  body is `import('./app.js').then(m => m.default())`, and a hidden failure UI.
- `service-worker.js`: caches only a fixed app-shell allowlist, scope-specific
  content-versioned cache, atomic install, and a `skipWaiting` that answers
  only the page's `SKIP_WAITING` message. The page asks (`ui.rs`'s
  `nudge_worker_update`) and reloads on `controllerchange`: an installed copy
  updates on its next open, no update waits for a visit that never comes, and
  no page is ever swapped under without having asked.
- `build.rs`: writes the six files it owns into `dist/`, deriving the worker's
  cache version from the bytes of the other seven.

## Notes for anyone porting this app from the original

Two things in the original are subtler than they look, and both are pinned by a
test:

- **The pulse is symmetric.** `1 + 0.125 * sin(...)` means the circles grow to
  1.125 *and shrink to 0.875*. Anyone expecting only growth will get it wrong,
  and `MIN_WINNER_RADIUS` then looks 14px too small. It is not: the winner's ring
  is stroked at a centreline radius of 52 with a 12px stroke, so its outer edge
  is 58, which the pulse swings to 65.25, and the fill stops at 74.25 — leaving
  exactly the author's `CHOSEN_SEPARATION` of 8 at the tightest point of the
  breath. The author's arithmetic was right.
- **The reset is `RESTART_DELAY` (1.5s) after the winner lifts**, not after the
  draw. The winner's circle stays on screen after every other finger has left,
  because it is the hole in the colour, and the app is only reusable once it has
  gone. Since December 2026 that delay is hold-plus-recede, and a touch can
  cancel it outright -- see "Exits and the reveal" above.

One deliberate difference: the animation-frame loop is **one** `Closure` for the
life of the page. A `requestAnimationFrame` callback that forgets a fresh
`Closure` every frame leaks one JS function per frame.

## Known limitations

- Offline needs one successful online visit over HTTPS or localhost. Browser
  cache eviction, or clearing site data, removes it.
- The canvas is sized to `innerWidth`/`innerHeight` in CSS pixels, not scaled by
  `devicePixelRatio` — the original's behaviour, kept so every radius here is a
  CSS pixel and the picture is the picture the author shipped. On a
  high-density screen it is drawn softer than the browser could.
- `prefers-reduced-motion` is not honoured. This is a decision about *whether*
  the pulse runs, not about its speed — it runs at the kraphtuos 4 rad/s bob's
  1570.8ms period either way. The pulse is the app, not decoration: it is how a
  player tells their own finger apart from everyone else's. The original ignored
  the setting too, and a chooser whose circles do not breathe is a different app.
- A pointer event is handled before the frame that draws it, and the only work
  in that handler is the state change itself. The screen-reader announcement is
  written from the render loop rather than from the handler, so nothing but the
  chooser runs between a finger landing and its circle appearing.
