# Blood notes

Field notes from building this game with Blood 0.0.30 and blood-web `8c85c3e`: what
worked, what was missing and what broke, each with a minimal reproduction where there
is one. Blood is pre-alpha, so every entry names the version it was seen on. Earlier
notes from the same author's blood-factory (Blood 0.0.29) are not repeated unless they
were seen again here.

## What worked

- **The first build drew the picture.** About 3 000 lines of renderer, shaders,
  simulation and island were written before anything could be run in a browser. They
  compiled after a handful of small fixes (listed below) and the first page load showed
  the scene with depth, shadows and outlines. The skill file and `blood map --sig` were enough to write
  against APIs never used before.
- **`blood check` is instant** (under a second for the workspace) and a release build of
  the island to `wasm32` takes 4 to 11 seconds on a 4-core VM.
- **First-party packages.** `math` (`Mat4.look_at_rh`, `perspective_rh_no`,
  `orthographic_rh_no`) and `noise` (`perlin2`, and `periodic_fbm2`, which tiles: exactly
  what a repeating paper texture needs) meant no matrix or noise code here.
- **Exhaustive `match` is a translation system.** One enum of texts and one `match` per
  language: a text missing in French is a compile error, with no framework.
- **Capabilities.** Every package that ships has `caps: []`. That the simulation cannot
  read a clock is checked by the compiler, not by a convention.
- **Tests show values.** A slope test failed with `963 >= 900`, which was enough to see
  that the zone's relief was too strong for its cell size.
- **Property tests found a real bug.** With 200 seeds, "a walk never ends in a trunk"
  failed on a gentle diagonal push: the facing vector was normalised with too coarse a
  length and came out as (1000, 1000). Eight seeds had not found it.
- **Enums as content.** Ten quests, seven recipes, sixteen items are enums with
  exhaustive `match`es for what they ask, give and say. Adding a quest without its
  French thanks, or an item without a rarity, does not compile. The test that plays
  the game to the end is short because the simulation's goal is data too: walk to where
  it points, do what it says.
- **Adding content is guided by the compiler.** A new villager, place or quest is a new
  enum variant; `blood check` then lists every `match` that lacks an arm: her mesh, her
  limbs' colours, her lines in English and in French, her quests' titles. Thirty-odd
  places per villager, none forgotten.
- **Struct fields with defaults** (`pub stage: Stage = .Pencil`) let a struct grow a
  field without touching the places that build it.
- **A refactor by the compiler.** Splitting a 700-line file into six, and turning one
  world into four places, were both done by moving code and following `blood check`
  until it was quiet; the tests then passed the first time in both cases.
- **More lints that earned their keep**: `while_push_grow` (reserve before growing a
  vector in a loop), `shadowed_param`, `conditional_assert` on a test whose checks sat
  inside a loop that might not run.
- **Versioned saves were cheap.** `std.json.Cursor` with `field`, `opt_str` and
  `opt_bool` reads five versions of a save in one function, each version's fields
  behind an `if version >= n`.
- **`blood lint` found real things**: a property test that asserted nothing, a helper
  that no production code reached, `Copy` structs of 72 and 96 bytes, a function taking
  four strings in a row, and one taking two booleans.
- **Triple-quoted strings hold GLSL as written**, and the first line break after `"""`
  is dropped, so `#version` stays on the first line as GLSL requires.
- **Tooling in Blood.** The browser test (a DevTools client over `http.WsConn`), the
  static server, gzip budgets (`std.compress.gzip.compress`), SHA-256 and
  `@derive(cli.Command)` are all in the box. The repository has no other language.

## Gaps and friction

### blood-web: `GpuBuffer` cannot be extended

`web.GpuBuffer`'s byte buffers are private and there is no way to append a raw opcode.
Adding depth testing (ADR 2) therefore meant writing a second encoder of the same
format, `packages/render/gl.blood`, rather than four functions beside the existing
ones. A test keeps the two byte-identical for the opcodes they share.

```blood
let g = web.GpuBuffer.new()
g.ops.push_byte(0xd0u8)   // private field: not reachable from another package
```

A public `GpuBuffer.raw_op(bytes)`, or the depth opcodes themselves (blood-web issue
118), would remove the duplicate.

### blood-web: the optional adapters are still not shipped by the site builder

As on 0.0.29: `web.build.Site` emits the core runtime, but `blood-gpu.js` must be added
by hand with `site.add_asset` and a `web.Head.Tag.script`. Without it `Cmds.gpu` does
nothing, silently.

### blood-web: `ButtonOptions` has no `lang`

`Attrs` has `lang`, `ButtonOptions` does not, so a button whose label is in another
language ("Français" on an English page) cannot use `View.button`:

```blood
v.button("language", "Français", .Language, lang: "fr")   // extra_struct_field: lang
```

Workaround: `v.el("button", key: .., lang: ..)` with `v.attr("type", "button")` and
`v.on_click(..)`.

### `.None` and tuple literals need a type in `match` arms

A `match` whose arms are a call and a bare `.None`, or a call and a tuple of float
literals, is refused until the binding is annotated:

```blood
let lang = match root.opt_str("lang")? {
    .Some(code) => .Some(known_lang(code)?),
    .None => .None,        // unsupported_type: .None has no expected type here
}
let (right, up) = match pad.stick() {
    .Some(stick) => stick.push(),
    .None => (0.0, 0.0),   // untyped_literal
}
```

`let lang: Option<Lang> = match ..` and `let (right, up): (f32, f32) = match ..` fix
both. The other arm already fixes the type, so the annotation feels redundant.

### `?` on an `Option` needs the function to return an `Option`

```blood
priv fn metric(..) -> f64 fails { Stuck } {
    return field(entry, "value")?.as_f64() ?? -1.0
    // type_mismatch: `x?` returns the empty or error variant early
}
```

Reasonable, but `?` on a failing call and `?` on an `Option` look the same at the call
site and mean different things for the signature. A `match` was needed.

### Private helpers of two test files collide

`priv fn` is private to the package, not to the file, so two test files of one package
cannot each have a `priv fn meadow()`:

```
duplicate_definition: `inkvale.sim.meadow` is declared in terrain_tests.blood and world_tests.blood
```

Test helpers need distinct names per package.

### `match move` on a `Result` cannot hand its payload on

```blood
match move restored {
    .Ok(world) => adopt(mut s, move world),   // view_escapes
    .Err(_) => {}
}
```

The arm binds a view into the matched value even under `match move`, so a non-`Copy`
payload cannot be moved out. Catching at the call was the way:

```blood
let world = inkvale.persistence.restore(text, zone) catch {
    LoadError.Newer => { ...; return }
    LoadError.Unreadable => { ...; return }
}
adopt(mut s, move world)
```

### Methods are private to their file, free functions and fields to their package

`priv fn Type.method` cannot be called from another file of the same package, while a
free `priv fn`, a `priv const` and a `priv` field can. Splitting a long file therefore
means turning its private methods into free functions (`load(mut r, ...)` for
`r.load(...)`). It reads as an accident more than a rule.

### A test's `let` cannot shadow a function of the package

```blood
let .Some(pointer) = pointer(s) else { ... }
assert (pointer(s) ?? pointer).way == HERE   // found `Pointer`; expected a callable
```

Once a local is named like a function, the function is out of reach for the rest of
the block. The error says what was found, which makes it quick to see.

### A private method called from another file resolves to something else

`priv fn Sound.index(sound) -> u64` in one file, `SOUNDS[i].index()` in a test file of
the same package:

```
rejected trait_impl: no impl of `std.arena.Ordinal` for `inkvale.app.Sound`
```

The method is private to its file, so the call falls through to a trait method of the
same name that the type does not implement. The message names the trait, not the
privacy. Seen three times now; the fix each time was `pub` or a free function.

### A closure that captures cannot be bound to a name

```blood
let sine = |t: u32| -> i32 { quarter[t.to_u64()] }   // captures `quarter`
```

```
unsupported closure: a closure or function can be stored or returned only as a
`fn(T) -> R`, and only if it captures nothing
```

A small free function took its place.

### `str` has no `slice`

Capitalising a first letter took `std.text.byte`, `std.text.ascii_upper`,
`std.text.push_byte` and `std.text.strip_prefix` with a `catch`. `std.text.upper` exists
for a whole string. A `str.split_at` or `str.slice` would have made it one line.

### A float accumulator needs its type

```blood
let held = 0.0
held = held * 0.985 + white * 0.015   // untyped_literal: the literal has no type from its slot
```

`let held: f32 = 0.0` fixes it. The message points at the later line, not the binding.

### Small missing conveniences

- A fixed array has no `.contains`: `COMMIT_TYPES.contains(kind)` on a `[str; 9]` is
  `dot_call: no method`. A loop, or `.to_vec()` first.
- `Vec.remove(i)` can fail with `NotFound` and must be handled even after `i` came from
  a search of the same vector; `retain` was simpler.
- An array's length must still be a written-out number, so "one entry per tree species"
  is `[u32; 3]` in three places.
- `blood map` refuses a package that has no source file yet
  (`no .blood source files found`), which is the moment one wants to read a dependency's
  signatures.

### Files written by `std.sys.Fs.write` are private to the user

Screenshots written by the tools arrive with mode `0600`. Committed as they are, they
would be unreadable for other users of a shared checkout; they were `chmod 644` by
hand. Not a problem in CI artifacts.

### Property tests on the default engine are slow

`blood test --seeds 200` without `--engine native` ran the simulation's two property
tests (400 steps against 70 trees each) for more than two minutes; with
`--engine native` the whole suite takes about two seconds. `packages/tools` always
passes `--engine native`.

### Seen again from 0.0.29

- **No clock on `wasm32-unknown-unknown`**: the module cannot time itself. Frame cost is
  measured from outside, through DevTools, in the browser test.
- **`blood lint` exits 0 on advice-level findings**: the tools require the line
  `ok: 0 lint findings`.
- **A formatted string cannot be passed straight to a `view str` option**: bind it
  first (`let label = lang.say(.SceneLabel)`).
- **Transitive capability grants live in the workspace root**: `http` needs `Grant`s
  for `schedule` and `tls.io` in `workspace.blood`.
- **The repository is ahead of the release**: `blood map` and `blood show` answer for
  the installed version; reading `main` does not.

### Seen in milestone 3

- **A view of a non-`Copy` element cannot be used inside a closure.** In a view
  function, `let page = hud.pages[i]` followed by `v.cls("ul", "x") { v => ... page.items ... }`
  is refused with `view_escapes: borrowed view`. Reading through the parameter
  inside the closure (`hud.pages[i].items`) is accepted, and so is making the
  element `Copy`. The sketchbook's entries are a flat `Vec` of a `Copy` struct for
  this reason.

  ```blood
  pub struct Page { pub items: Vec<u32> }
  pub struct Hud { pub pages: Vec<Page> }
  priv fn draw(hud: Hud, mut v: web.View<Press>) {
      let page = hud.pages[0]
      v.cls("ul", "x") { v => v.text("${page.items.len()}") }   // view_escapes
  }
  ```

- **A struct field with a default lets a struct grow without touching its literals.**
  `pub grove: Option<Spot> = .None` was added to `Zone` without changing the four
  zones that have no grove.
- **A test that fails on `a != b` with integers prints both**, which is the
  quickest way to read a measurement out of the simulation: the test player's time
  to the end of the story was read from a test written to fail, then removed.
- **An item added to an enum is found everywhere by the compiler**, and that is
  how each of the three new villagers and the fifth place were threaded through
  seven packages: write the variant, then follow `non_exhaustive_match` until
  `blood check` is quiet.

## Notes on WebGL through blood-web

- **A sampler that exists in a program must never point at a texture attached to the
  bound target**, even if the shader does not read it on that path: WebGL rejects the
  draw. The shadow map therefore always exists and always sits on unit 0, and the ink
  pass binds the scene's textures on units 1 to 3.
- **A depth texture must be sampled with nearest filtering** unless it has a compare
  mode; the patched adapter sets it.
- **Read pixels inside an animation frame**: the context has no `preserveDrawingBuffer`,
  so the browser test reads the canvas in a `requestAnimationFrame` callback.
- **The "no console errors" check earns its place**: a shader that fails to compile
  only logs; nothing in Blood can see it.
- **`cast` is a reserved word in GLSL ES 3.00.** A variable of that name compiles in
  no browser; only the browser suite saw it.
