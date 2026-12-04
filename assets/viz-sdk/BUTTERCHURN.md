# Butterchurn authoring for PlayBro

PlayBroViz is a declarative scene format for shapes, particles and audio bindings.
Butterchurn uses the feedback renderer and EEL equations of the MilkDrop ecosystem.
To browse converted examples, see
[the tested Butterchurn catalog](butterchurn-catalog.html).
Open an entry and save its JSON file. Import one or several JSON
files under **Get More → Import Butterchurn presets**. Compatibility depends on the
features used by each preset. PlayBro does not redistribute this catalog.

## Starter preset

Save this JSON as `Jade Feedback.json`, import it, play music and select it in Library.

```json
{
  "version": 2,
  "baseVals": { "wave_a": 0.85, "wave_mode": 2, "wave_r": 0.1, "wave_g": 0.9, "wave_b": 0.6, "decay": 0.96, "zoom": 1.02 },
  "init_eqs_eel": "",
  "frame_eqs_eel": "rot=0.02*sin(time)+0.01*bass;",
  "pixel_eqs_eel": "zoom=zoom+0.01*cos(12*y+time);",
  "shapes": [],
  "waves": [],
  "warp": "",
  "comp": ""
}
```

## Import profile

Use Butterchurn EEL v1 or v2 JSON with `init_eqs_eel` present. EEL runs as
WebAssembly in a separate rendering worker. Expressions that run for each
pixel or wave point have a smaller operation budget and cannot use loops.
Shape instance counts, wave sample counts and drawing dimensions are capped.
Avoid the legacy JavaScript equation fields.

Use Butterchurn's `warp` and `comp` GLSL shader fields for feedback and
compositing. The worker compiles the shaders in WebGL 2. Compatible `for`
loops share a per-fragment iteration budget. Preprocessor directives,
`while` and `do` shaders, and shaders outside the render budget are rejected.
PlayBro switches to Spectrum if the renderer fails or stops responding.
The music stays in the player while the worker renders.

Select local PNGs alongside the JSON if it requires an external
`sampler_name` texture. Use `name.png` for that sampler. Up to four external
samplers can be attached. A PNG can be up to 1024 × 1024 and 512 KB.
Export embeds validated PNGs. The optional `"texture": "grain.png"` setting
still applies a separate fixed overlay.

The [tested Butterchurn catalog](butterchurn-catalog.html) lists presets that
compiled and produced visible frames in the compatibility check. Only share
assets you have permission to distribute.

## Guide for AI and manual iteration

Provide this page and the starter example. Ask for one valid JSON object that
uses the profile above, describes the desired colors and motion, and uses simple
equations tied to the music. Start with a working preset, then change one value
or equation at a time. Save as JSON, import, and preview while playing audio.
If import reports a field, simplify its expression or check if the source
requires legacy JavaScript, unsupported shader constructs, or local textures. Provide the precise error and the
JSON to an AI if you want it to propose a compatible revision.
