# eff_shadergen

Builds Smash Ultimate effect shaders from a part's settings. A part's shader is a Maxwell
(Tegra X1) vertex and pixel program in the effect file's BNSH archive, compiled by the game's
tools for that part's settings. Change a compiled setting, such as how a particle faces the camera,
how its colour is mixed or how many keys an animation has, and the old program no longer fits.
This crate builds the program again for the new settings, or builds one for a new part.

```toml
[dependencies]
eff_shadergen = { git = "https://github.com/Common-Leap/eff_shadergen", tag = "v0.1.0" }
```

## Entry points

`rebuild` has the calls an editor needs:

| Function | Result |
| --- | --- |
| `rebuild::vertex` | The part's vertex half for edited vertex settings, paired with its own pixel half |
| `rebuild::program` | The whole program for edited vertex and pixel settings, with the vertex half writing exactly the varyings the pixel half reads |
| `rebuild::fresh` | A whole program for a part with no program of its own, such as a new part |
| `rebuild::compiled` | The compiled settings of an emitter, to tell whether an edit changes its shader |

`archive` reads and writes the BNSH shader archive. Each of the game's 654 archives writes back to
its original bytes. `backend` lowers the generators' program form (`ir`) to Maxwell code with its
scheduling, shader header and control words.

## Checked against the game

Before `vertex` or `program` replaces a half, the generator must build that part's own game half
from the settings the part shipped with. The generated half is compared with the game's, which
`interp` runs, on realistic and perturbed inputs. A part that fails the check keeps its own
shader, and the error says why. `fresh` has no game half to compare with, so it checks only that the program is well formed, and
it refuses a setting the generators can't build yet.

Shaders are built for Smash Ultimate's format (vfx 22) only.

## Tests

```sh
EFF_CORPUS_ROOT=/path/to/export cargo test
```

`EFF_CORPUS_ROOT` is a folder holding Smash Ultimate's extracted `effect/` folder (or set
`EFF_CORPUS` to the `effect/` folder itself). The tests that compare against the game's shaders
skip without it. The programs in `src/bin` run these comparisons over every part in the game.

## License

MIT
