# PlayBro Visualization SDK · format 1

**AI Bridge: Bring Your Own AI.**

A .playbroviz is UTF-8 JSON. Create it in any editor or ask an AI to write it. No service or plugin is required. Open Visualizations (✦), select Import visualization, and choose one JSON or .playbroviz plus its optional images. The scene previews over the current music. Apply saves the active choice and quality. Close, Escape or click outside to restore the applied choice. Reimport the same id to replace its library entry. Export includes the images in one file. Delete removes the library entry. Follow skin or player restores automatic selection. The ⛶ beside ✦ sends only the visualizer into fullscreen. Exit with Escape or the system fullscreen control.

## Structure and coordinates
Required root fields: formatVersion (1), id (stable lowercase identifier, e.g. org.example.orbit), name (display name) and scene. Optional author and assets. scene requires 1–24 ordered layers. Optional background is a hex color, trail is 0–0.96 (0 clears each frame), mirror duplicates drawing horizontally, vertically or both, palette is own or skin. A skin palette is used when available, with the layer color as fallback. Hex colors are #RRGGBB or #RRGGBBAA.

Each layer has type. x/y default to .5 and are fractions of canvas width/height. width/height default to .5 and use the same axes. radius defaults to .12 of the shorter side. rotate is degrees, opacity is 0–1, hue is degrees and replaces fill with an HSL color. Every one of these properties may be a number or a signal binding. Shapes are centered on x/y. fill defaults to cyan; stroke outlines paths and sets waveform or line color. gradient is a 2–8 color diagonal gradient for filled shapes and spectrum bars. blend is normal, add, screen or multiply. glow is a 0–16 pixel blur; low quality disables it and balanced caps it at 8. repeat distributes 1–48 copies across spread (fraction of width, default .5). index supplies each copy’s normalized position even if spread is zero. Later layers paint over earlier layers. The runtime clamps sizes and opacity to keep rendering bounded.

## Layer types
- circle, rectangle, polygon: filled shapes using radius or width/height. Polygon sides is 3–12, default 6.
- line: diagonal across the layer’s width and height.
- waveform: draws 128 recent samples across width, scaled by height.
- spectrum: draws logarithmic bars from available FFT bins. count is 8–96, default 40.
- particles: x/y is emitter origin. emit = continuous or beat; rate is particles per second or burst size (1–60). life is seconds (.1–8). speed is normalized canvas units per second (0–2). radius sets particle square size. Use one emitter per layer, without repeat.
- image: requires texture, an assets/ reference. Stretched to width/height. Use opacity, rotations, repeats and blend to composite it with other layers.
- cube: perspective cube. radius is a fraction of the shorter side (default .28, clamped to 0–.46). rotateX and rotateY are degrees or signal bindings (defaults 24 and 32). rotate rolls the projected cube. faceColors is an optional array of six hex colors ordered front, back, right, left, top, bottom. When omitted, the faces use the layer fill or hue, or the skin palette. Use stroke for the outline. A beat binding on radius creates a kick pulse. See Prism Cube for a full example.

## Signals and animation
A binding is {"input":"bass","range":[0.06,0.32],"smoothingMs":120}. The 0–1 signal is mapped linearly to the output range, which may descend. rms, peak, left, right represent dynamics. bass (20–180 Hz), mid (180–2400 Hz), treble (2400–15000 Hz) average spectral bins. band requires hz: [low,high] in ascending order, 20–20000 Hz. Resolution depends on the analysis window and sample rate. beat is a short decay after a detected bass transient, not a BPM measurement. sine and saw use period in seconds (.1–120, default 1) and optional phase (0–1). index maps 0–1 across duplicates. smoothingMs (0–3000) smooths all signals except index. Optional curve is 2–24 output values between 0 and 1, evenly spaced, linearly interpolated before smoothing. This allows eased or stepped-looking animation with compact JSON.

## Texture files and safety
Select ordinary PNG, WebP or JPEG alongside the JSON. Name a layer’s texture "assets/photo.png" and select photo.png. Filenames use ASCII letters/digits, hyphen, underscore and lowercase extension. Exports store assets as matching data:image/png, data:image/webp or data:image/jpeg Base64 URLs. No manual encoding is required. Limits: 12 images, 2048 × 2048 per image, 6 MB selected files, 5 MB combined encoded assets, 30 library entries. Arbitrary code, shaders, HTML, SVG and network URLs are rejected. Repetition budget: sum repeat × 6 for waveform, spectrum and cube, and repeat × 1 for other layers, at most 300. No repeated particle layer.

Quality modes cap scene rendering at 20/30/60 fps, resolution at 360×220 / 640×400 / 1080×640, and total live particles at 48/140/320. These are ceilings, not performance guarantees. Canvas 2D rendering suspends when playback pauses or the visualizer is hidden. Masking, continuous rendering and particles all consume resources; start with low quality if needed.

## Using skins
The skin chooses the canvas location and style. The visualization supplies what it draws. Set scene.palette to skin to use the skin colors. Skin SDK's visualizer.defaultId can name an installed visualization, or spectrum, scope, vu or off. A manual visualizer selection takes priority. If the requested custom scene is missing, Spectrum remains available. Existing skins retain their built-in spectrum options.

## Validation and troubleshooting
Validate JSON with Draft 2020-12 and the schema below. PlayBro also checks image signatures, references, size, frequency ordering and rendering budget. For an unknown-property error, use the path to find the field in this guide. For a missing image, check the exact case and select it together with the JSON. For a blank scene, verify music is playing, the visualizer is visible and bindings produce nonzero opacity and size. Test with bass-heavy and quiet tracks, a narrow window, a different skin and fullscreen. Reimport after each edit; use the same id for each iteration.

## Instructions for an AI
Use this entire guide and schema as the format contract. Given a design brief, return one valid .playbroviz JSON file. If the design needs graphics, provide separate supported images and exact assets/ references, or a self-contained export. Do not invent properties, write scripts, use a service, or require PlayBro source. Prefer signal bindings and explicit layer order. Design a distinctive composition using several kinds of visual elements and keep inside the rendering budget. If attachments are unavailable, return the JSON and state the intended filename outside it. Validate against the schema and all cross-field rules above.

Minimal bass-driven scene:

```json
{
  "formatVersion": 1,
  "id": "starter",
  "name": "Bass Orbit",
  "scene": {
    "background": "#0B1020",
    "layers": [
      {
        "type": "circle",
        "radius": {
          "input": "bass",
          "range": [
            0.06,
            0.32
          ],
          "smoothingMs": 120
        },
        "fill": "#6EE7FF"
      }
    ]
  }
}
```

3D scene graphs support box, plane, sphere, torus, cylinder, cone, pyramid and group. Place parent groups before children and set parent to the group id. Local pivot, transforms, paths and bindings compose with parent transforms. Mesh detail uses segments (6–32), torus uses tube (0.05–0.8). See planets.playbroviz. Repeated identical non-FFT objects can use hardware instancing; arrays extend along world X.

3D objects support spin in degrees per second, texture asset paths, textureTiling and textureOffset. UV mapping is spherical. scene.emitters defines bounded batched point particles with position, velocity, spread, rate, lifetime, maxParticles, size, color and optional radius, opacity and audio bindings. Total limit 1024 particles in 8 emitters. See planets.playbroviz.

Camera keyframes can specify anchor as a scene object id; their position and lookAt are offsets from the moving object world position. Keyframes blend in world space; omit camera.path to use anchored positions. Authors must prevent collisions.

3D scene.timeline supports intro/outro {unit: seconds or fraction, value} and optional introCamera/outroCamera shots (position, lookAt, fov, roll). It blends against the existing main camera using media time. Short tracks proportionally shrink phases to 90%; unknown duration has no outro and fraction intro waits for duration. Bindings can use currentTime, duration, remainingTime, trackProgress, introPhase and outroPhase (unknown duration values fall back to zero). Main camera speed bindings integrate playback-time deltas; seek or track change resets the camera clock. See planets.playbroviz.

3D paths can specify line {color, opacity, samples} for a thin world-space line sampled from the same curve. Closed paths draw closed lines. Samples: 8–256, default 128. Lines use depth testing but transparent intersections are approximate.

Emitters may set shape to disk (default) or sphereShell. Sphere shells are prefilled and distribute points uniformly over a surface, not in its interior; radius is at most 1000. Zero velocity and spread keeps them fixed in world space.

Optional scene.environment {texture, orientation, brightness} renders an embedded equirectangular panorama at infinity behind geometry. Orientation is yaw degrees, brightness 0–2; it follows camera rotation without translation. No six-face skybox or reflections.

3D bindings may use bpm, confidence, beatPhase, beatCount, beatDuration, onset, kick, snare, hihat beatPulse and rhythmPulse (kick/onset plus a confidence-weighted beat pulse). Tempo (70–180 BPM) and drum-band transients are approximate; BPM 0 means unknown and beatPulse falls back to onset at low confidence. Optional modulate multiplies the signal by another allowed source such as rms. Analysis is lazy and resets on seek or track change. See head-bop.playbroviz.

Torus accepts optional arc and startAngle in degrees. beatPulse and rhythmPulse bindings accept anticipation 0–0.3 seconds for confidence-gated online prediction. Live transient fallback cannot see future hits; there is no precomputed beat timeline.

Objects may use eventColor {source: kickHit | snareHit | drumHit, color, holdMs} for immediate unsmoothed event-to-color changes; drumHit is the union of real-time spectral-flux detections, without beat prediction. Hold is 10–1000 ms, measured against playback time. Detection is approximate and affected by FFT/render latency.

Drum Lab exposes labOriginal, labSuperFlux (general onset), labNmf and labHybrid as eventColor sources. These activate a shared PCM AudioWorklet with an approximate SuperFlux detector and fixed-template NMF. Optional labels use normalized screen coordinates. See 3d-guide.html for limitations and drum-lab.playbroviz.

Drum Lab V2 sources: labBass60, labBass120, labBassEnergy, labBassEnvelope. Optional scene.detectorGraph {seconds,refractoryMs,hysteresis} enables a realtime energy graph and configures the V2 detector. Avoid mixing V1 and V2 event sources; see 3d-guide.html for exact filter and timing details.

Drum Lab V2 optionally exposes labBeat events and labBpm, labConfidence, labBeatPhase bindings. These are estimated periodic pulses based on the timestamps from the selected detector or the deduplicated Blue + Green union, separate from transient events, and may be uncertain or half/double tempo. tempoDisplay draws the estimated BPM, confidence and phase; see 3d-guide.html.

Drum Lab V2 detectorGraph may set bpmSourceControl: true to enable the Green, Blue, Red, Purple or Blue + Green BPM-source selector. Blue + Green keeps the earliest observed event and suppresses subsequent events within 80 ms; the tempo tracker separately applies 170 ms input debounce. Green is the default; changing source resets the tempo tracker without resetting the bass detectors or graph.

## Complete schema

```json
{
  "type": "object",
  "properties": {
    "formatVersion": {
      "const": 1
    },
    "id": {
      "type": "string",
      "minLength": 1,
      "maxLength": 80,
      "pattern": "^[a-z][a-z0-9._-]+$"
    },
    "name": {
      "type": "string",
      "minLength": 1,
      "maxLength": 80
    },
    "author": {
      "type": "string",
      "minLength": 1,
      "maxLength": 80
    },
    "scene": {
      "type": "object",
      "properties": {
        "background": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "trail": {
          "type": "number",
          "minimum": 0,
          "maximum": 0.96
        },
        "mirror": {
          "enum": [
            "none",
            "horizontal",
            "vertical",
            "both"
          ]
        },
        "palette": {
          "enum": [
            "own",
            "skin"
          ]
        },
        "layers": {
          "type": "array",
          "items": {
            "$ref": "#/$defs/layer"
          },
          "minItems": 0,
          "maxItems": 24
        },
        "renderer": {
          "enum": [
            "canvas2d",
            "webgl3d"
          ]
        },
        "camera": {
          "type": "object",
          "properties": {
            "duration": {
              "type": "number",
              "minimum": 1,
              "maximum": 3600
            },
            "keys": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "time": {
                    "type": "number",
                    "minimum": 0,
                    "maximum": 3600
                  },
                  "position": {
                    "type": "array",
                    "items": {
                      "type": "number",
                      "minimum": -1000,
                      "maximum": 1000
                    },
                    "minItems": 3,
                    "maxItems": 3
                  },
                  "lookAt": {
                    "type": "array",
                    "items": {
                      "type": "number",
                      "minimum": -1000,
                      "maximum": 1000
                    },
                    "minItems": 3,
                    "maxItems": 3
                  },
                  "fov": {
                    "type": "number",
                    "minimum": 15,
                    "maximum": 120
                  },
                  "roll": {
                    "type": "number",
                    "minimum": -180,
                    "maximum": 180
                  },
                  "anchor": {
                    "type": "string",
                    "minLength": 1,
                    "maxLength": 48,
                    "pattern": "^[a-zA-Z0-9_-]+$"
                  }
                },
                "required": [
                  "time",
                  "position",
                  "lookAt",
                  "fov"
                ],
                "additionalProperties": false
              },
              "minItems": 2,
              "maxItems": 32
            },
            "bindings": {
              "type": "object",
              "properties": {
                "speed": {
                  "$ref": "#/$defs/audioBinding3d"
                },
                "fov": {
                  "$ref": "#/$defs/audioBinding3d"
                }
              },
              "additionalProperties": false
            },
            "path": {
              "type": "string",
              "minLength": 1,
              "maxLength": 48,
              "pattern": "^[a-zA-Z0-9_-]+$"
            },
            "lookAtObject": {
              "type": "string",
              "minLength": 1,
              "maxLength": 48,
              "pattern": "^[a-zA-Z0-9_-]+$"
            },
            "followPathDirection": {
              "enum": [
                true,
                false
              ]
            }
          },
          "required": [
            "duration",
            "keys"
          ],
          "additionalProperties": false
        },
        "objects": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "type": {
                "enum": [
                  "box",
                  "plane",
                  "sphere",
                  "torus",
                  "cylinder",
                  "cone",
                  "pyramid",
                  "group"
                ]
              },
              "position": {
                "type": "array",
                "items": {
                  "type": "number",
                  "minimum": -1000,
                  "maximum": 1000
                },
                "minItems": 3,
                "maxItems": 3
              },
              "rotation": {
                "type": "array",
                "items": {
                  "type": "number",
                  "minimum": -1000,
                  "maximum": 1000
                },
                "minItems": 3,
                "maxItems": 3
              },
              "scale": {
                "type": "array",
                "items": {
                  "type": "number",
                  "minimum": -1000,
                  "maximum": 1000
                },
                "minItems": 3,
                "maxItems": 3
              },
              "color": {
                "type": "string",
                "pattern": "^#[0-9a-fA-F]{6}$",
                "minLength": 7,
                "maxLength": 7
              },
              "count": {
                "type": "integer",
                "minimum": 1,
                "maximum": 96
              },
              "spacing": {
                "type": "number",
                "minimum": 0,
                "maximum": 100
              },
              "fft": {
                "type": "object",
                "properties": {
                  "low": {
                    "type": "number",
                    "minimum": 20,
                    "maximum": 20000
                  },
                  "high": {
                    "type": "number",
                    "minimum": 20,
                    "maximum": 20000
                  },
                  "min": {
                    "type": "number",
                    "minimum": 0.01,
                    "maximum": 100
                  },
                  "max": {
                    "type": "number",
                    "minimum": 0.01,
                    "maximum": 100
                  },
                  "attack": {
                    "type": "number",
                    "minimum": 0.001,
                    "maximum": 10
                  },
                  "decay": {
                    "type": "number",
                    "minimum": 0.001,
                    "maximum": 10
                  }
                },
                "required": [
                  "low",
                  "high",
                  "min",
                  "max",
                  "attack",
                  "decay"
                ],
                "additionalProperties": false
              },
              "gradient": {
                "type": "array",
                "items": {
                  "type": "string",
                  "minLength": 7,
                  "maxLength": 7,
                  "pattern": "^#[0-9a-fA-F]{6}$"
                },
                "minItems": 2,
                "maxItems": 8
              },
              "bindings": {
                "type": "object",
                "properties": {
                  "positionX": {
                    "$ref": "#/$defs/audioBinding3d"
                  },
                  "positionY": {
                    "$ref": "#/$defs/audioBinding3d"
                  },
                  "positionZ": {
                    "$ref": "#/$defs/audioBinding3d"
                  },
                  "rotationX": {
                    "$ref": "#/$defs/audioBinding3d"
                  },
                  "rotationY": {
                    "$ref": "#/$defs/audioBinding3d"
                  },
                  "rotationZ": {
                    "$ref": "#/$defs/audioBinding3d"
                  },
                  "scaleX": {
                    "$ref": "#/$defs/audioBinding3d"
                  },
                  "scaleY": {
                    "$ref": "#/$defs/audioBinding3d"
                  },
                  "scaleZ": {
                    "$ref": "#/$defs/audioBinding3d"
                  },
                  "colorR": {
                    "$ref": "#/$defs/audioBinding3d"
                  },
                  "colorG": {
                    "$ref": "#/$defs/audioBinding3d"
                  },
                  "colorB": {
                    "$ref": "#/$defs/audioBinding3d"
                  },
                  "emission": {
                    "$ref": "#/$defs/audioBinding3d"
                  },
                  "opacity": {
                    "$ref": "#/$defs/audioBinding3d"
                  },
                  "pathSpeed": {
                    "$ref": "#/$defs/audioBinding3d"
                  }
                },
                "additionalProperties": false
              },
              "emission": {
                "type": "number",
                "minimum": 0,
                "maximum": 2
              },
              "opacity": {
                "type": "number",
                "minimum": 0,
                "maximum": 1
              },
              "id": {
                "type": "string",
                "minLength": 1,
                "maxLength": 48,
                "pattern": "^[a-zA-Z0-9_-]+$"
              },
              "path": {
                "type": "string",
                "minLength": 1,
                "maxLength": 48,
                "pattern": "^[a-zA-Z0-9_-]+$"
              },
              "orientToPath": {
                "enum": [
                  true,
                  false
                ]
              },
              "parent": {
                "type": "string",
                "minLength": 1,
                "maxLength": 48,
                "pattern": "^[a-zA-Z0-9_-]+$"
              },
              "pivot": {
                "type": "array",
                "items": {
                  "type": "number",
                  "minimum": -1000,
                  "maximum": 1000
                },
                "minItems": 3,
                "maxItems": 3
              },
              "segments": {
                "type": "integer",
                "minimum": 6,
                "maximum": 32
              },
              "tube": {
                "type": "number",
                "minimum": 0.05,
                "maximum": 0.8
              },
              "spin": {
                "type": "array",
                "items": {
                  "type": "number",
                  "minimum": -1000,
                  "maximum": 1000
                },
                "minItems": 3,
                "maxItems": 3
              },
              "texture": {
                "type": "string",
                "minLength": 1,
                "maxLength": 100,
                "pattern": "^assets/[A-Za-z0-9_.-]+$"
              },
              "textureTiling": {
                "type": "array",
                "items": {
                  "type": "number",
                  "minimum": 0.01,
                  "maximum": 16
                },
                "minItems": 2,
                "maxItems": 2
              },
              "textureOffset": {
                "type": "array",
                "items": {
                  "type": "number",
                  "minimum": -16,
                  "maximum": 16
                },
                "minItems": 2,
                "maxItems": 2
              },
              "arc": {
                "type": "number",
                "minimum": 1,
                "maximum": 360
              },
              "startAngle": {
                "type": "number",
                "minimum": -360,
                "maximum": 360
              },
              "eventColor": {
                "type": "object",
                "additionalProperties": false,
                "properties": {
                  "source": {
                    "enum": [
                      "kickHit",
                      "snareHit",
                      "drumHit",
                      "labOriginal",
                      "labSuperFlux",
                      "labNmf",
                      "labHybrid",
                      "labBass60",
                      "labBass120",
                      "labBassEnergy",
                      "labBassEnvelope",
                      "labBeat"
                    ]
                  },
                  "color": {
                    "type": "string",
                    "pattern": "^#[0-9a-fA-F]{6}$",
                    "minLength": 7,
                    "maxLength": 7
                  },
                  "holdMs": {
                    "type": "number",
                    "minimum": 10,
                    "maximum": 1000
                  }
                },
                "required": [
                  "source",
                  "color",
                  "holdMs"
                ]
              }
            },
            "required": [
              "type",
              "position",
              "scale",
              "color"
            ],
            "additionalProperties": false
          },
          "minItems": 1,
          "maxItems": 24
        },
        "canvas": {
          "type": "object",
          "properties": {
            "opacity": {
              "type": "number",
              "minimum": 0,
              "maximum": 1
            },
            "blend": {
              "enum": [
                "normal",
                "multiply",
                "screen",
                "overlay",
                "darken",
                "lighten"
              ]
            },
            "background": {
              "type": "string",
              "minLength": 7,
              "maxLength": 9,
              "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
            }
          },
          "additionalProperties": false
        },
        "lighting": {
          "type": "object",
          "properties": {
            "intensity": {
              "type": "number",
              "minimum": 0,
              "maximum": 2
            },
            "bindings": {
              "type": "object",
              "properties": {
                "intensity": {
                  "$ref": "#/$defs/audioBinding3d"
                },
                "speed": {
                  "$ref": "#/$defs/audioBinding3d"
                }
              },
              "additionalProperties": false
            },
            "position": {
              "type": "array",
              "items": {
                "type": "number",
                "minimum": -1000,
                "maximum": 1000
              },
              "minItems": 3,
              "maxItems": 3
            },
            "path": {
              "type": "string",
              "minLength": 1,
              "maxLength": 48,
              "pattern": "^[a-zA-Z0-9_-]+$"
            }
          },
          "additionalProperties": false
        },
        "paths": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "id": {
                "type": "string",
                "minLength": 1,
                "maxLength": 48,
                "pattern": "^[a-zA-Z0-9_-]+$"
              },
              "type": {
                "enum": [
                  "catmullRom",
                  "bezier"
                ]
              },
              "points": {
                "type": "array",
                "items": {
                  "type": "array",
                  "items": {
                    "type": "number",
                    "minimum": -1000,
                    "maximum": 1000
                  },
                  "minItems": 3,
                  "maxItems": 3
                },
                "minItems": 2,
                "maxItems": 64
              },
              "duration": {
                "type": "number",
                "minimum": 1,
                "maximum": 3600
              },
              "closed": {
                "enum": [
                  true,
                  false
                ]
              },
              "loop": {
                "enum": [
                  true,
                  false
                ]
              },
              "easing": {
                "enum": [
                  "linear",
                  "smoothstep"
                ]
              },
              "keys": {
                "type": "array",
                "items": {
                  "type": "object",
                  "properties": {
                    "time": {
                      "type": "number",
                      "minimum": 0,
                      "maximum": 3600
                    },
                    "progress": {
                      "type": "number",
                      "minimum": 0,
                      "maximum": 1
                    },
                    "easing": {
                      "enum": [
                        "linear",
                        "smoothstep"
                      ]
                    }
                  },
                  "required": [
                    "time",
                    "progress"
                  ],
                  "additionalProperties": false
                },
                "minItems": 2,
                "maxItems": 32
              },
              "line": {
                "type": "object",
                "additionalProperties": false,
                "properties": {
                  "color": {
                    "type": "string",
                    "pattern": "^#[0-9a-fA-F]{6}$",
                    "minLength": 7,
                    "maxLength": 7
                  },
                  "opacity": {
                    "type": "number",
                    "minimum": 0,
                    "maximum": 1
                  },
                  "samples": {
                    "type": "integer",
                    "minimum": 8,
                    "maximum": 256
                  }
                },
                "required": [
                  "color"
                ]
              }
            },
            "required": [
              "id",
              "type",
              "points",
              "duration"
            ],
            "additionalProperties": false
          },
          "minItems": 1,
          "maxItems": 16
        },
        "emitters": {
          "type": "array",
          "maxItems": 8,
          "minItems": 0,
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": [
              "position",
              "velocity",
              "spread",
              "rate",
              "lifetime",
              "maxParticles",
              "size",
              "color"
            ],
            "properties": {
              "position": {
                "type": "array",
                "items": {
                  "type": "number",
                  "minimum": -1000,
                  "maximum": 1000
                },
                "minItems": 3,
                "maxItems": 3
              },
              "velocity": {
                "type": "array",
                "items": {
                  "type": "number",
                  "minimum": -1000,
                  "maximum": 1000
                },
                "minItems": 3,
                "maxItems": 3
              },
              "spread": {
                "type": "array",
                "items": {
                  "type": "number",
                  "minimum": -1000,
                  "maximum": 1000
                },
                "minItems": 3,
                "maxItems": 3
              },
              "rate": {
                "type": "number",
                "minimum": 0,
                "maximum": 200
              },
              "lifetime": {
                "type": "number",
                "minimum": 0.1,
                "maximum": 300
              },
              "maxParticles": {
                "type": "integer",
                "minimum": 1,
                "maximum": 512
              },
              "size": {
                "type": "number",
                "minimum": 1,
                "maximum": 20
              },
              "color": {
                "type": "string",
                "pattern": "^#[0-9a-fA-F]{6}$",
                "minLength": 7,
                "maxLength": 7
              },
              "opacity": {
                "type": "number",
                "minimum": 0,
                "maximum": 1
              },
              "radius": {
                "type": "number",
                "minimum": 0,
                "maximum": 1000
              },
              "bindings": {
                "type": "object",
                "additionalProperties": false,
                "properties": {
                  "rate": {
                    "$ref": "#/$defs/audioBinding3d"
                  },
                  "size": {
                    "$ref": "#/$defs/audioBinding3d"
                  }
                }
              },
              "shape": {
                "enum": [
                  "disk",
                  "sphereShell"
                ]
              }
            }
          }
        },
        "timeline": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "intro": {
              "type": "object",
              "additionalProperties": false,
              "properties": {
                "unit": {
                  "enum": [
                    "seconds",
                    "fraction"
                  ]
                },
                "value": {
                  "type": "number",
                  "minimum": 0,
                  "maximum": 3600
                }
              },
              "required": [
                "unit",
                "value"
              ]
            },
            "outro": {
              "type": "object",
              "additionalProperties": false,
              "properties": {
                "unit": {
                  "enum": [
                    "seconds",
                    "fraction"
                  ]
                },
                "value": {
                  "type": "number",
                  "minimum": 0,
                  "maximum": 3600
                }
              },
              "required": [
                "unit",
                "value"
              ]
            },
            "introCamera": {
              "type": "object",
              "additionalProperties": false,
              "properties": {
                "position": {
                  "type": "array",
                  "items": {
                    "type": "number",
                    "minimum": -1000,
                    "maximum": 1000
                  },
                  "minItems": 3,
                  "maxItems": 3
                },
                "lookAt": {
                  "type": "array",
                  "items": {
                    "type": "number",
                    "minimum": -1000,
                    "maximum": 1000
                  },
                  "minItems": 3,
                  "maxItems": 3
                },
                "fov": {
                  "type": "number",
                  "minimum": 15,
                  "maximum": 120
                },
                "roll": {
                  "type": "number",
                  "minimum": -180,
                  "maximum": 180
                }
              },
              "required": [
                "position",
                "lookAt",
                "fov"
              ]
            },
            "outroCamera": {
              "type": "object",
              "additionalProperties": false,
              "properties": {
                "position": {
                  "type": "array",
                  "items": {
                    "type": "number",
                    "minimum": -1000,
                    "maximum": 1000
                  },
                  "minItems": 3,
                  "maxItems": 3
                },
                "lookAt": {
                  "type": "array",
                  "items": {
                    "type": "number",
                    "minimum": -1000,
                    "maximum": 1000
                  },
                  "minItems": 3,
                  "maxItems": 3
                },
                "fov": {
                  "type": "number",
                  "minimum": 15,
                  "maximum": 120
                },
                "roll": {
                  "type": "number",
                  "minimum": -180,
                  "maximum": 180
                }
              },
              "required": [
                "position",
                "lookAt",
                "fov"
              ]
            }
          },
          "required": [
            "intro",
            "outro"
          ]
        },
        "environment": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "texture": {
              "type": "string",
              "minLength": 1,
              "maxLength": 100,
              "pattern": "^assets/[A-Za-z0-9_.-]+$"
            },
            "orientation": {
              "type": "number",
              "minimum": -360,
              "maximum": 360
            },
            "brightness": {
              "type": "number",
              "minimum": 0,
              "maximum": 2
            }
          },
          "required": [
            "texture"
          ]
        },
        "labels": {
          "type": "array",
          "minItems": 0,
          "maxItems": 8,
          "items": {
            "type": "object",
            "additionalProperties": false,
            "properties": {
              "text": {
                "type": "string",
                "minLength": 1,
                "maxLength": 48
              },
              "x": {
                "type": "number",
                "minimum": 0,
                "maximum": 1
              },
              "y": {
                "type": "number",
                "minimum": 0,
                "maximum": 1
              },
              "color": {
                "type": "string",
                "pattern": "^#[0-9a-fA-F]{6}$",
                "minLength": 7,
                "maxLength": 7
              }
            },
            "required": [
              "text",
              "x",
              "y",
              "color"
            ]
          }
        },
        "detectorGraph": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "seconds": {
              "type": "number",
              "minimum": 2,
              "maximum": 8
            },
            "refractoryMs": {
              "type": "number",
              "minimum": 40,
              "maximum": 500
            },
            "hysteresis": {
              "type": "number",
              "minimum": 1.01,
              "maximum": 1.4
            },
            "bpmSourceControl": {
              "enum": [
                true,
                false
              ]
            }
          },
          "required": [
            "seconds",
            "refractoryMs",
            "hysteresis"
          ]
        },
        "tempoDisplay": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "x": {
              "type": "number",
              "minimum": 0,
              "maximum": 1
            },
            "y": {
              "type": "number",
              "minimum": 0,
              "maximum": 1
            },
            "title": {
              "type": "string",
              "minLength": 1,
              "maxLength": 48
            },
            "confidenceLabel": {
              "type": "string",
              "minLength": 1,
              "maxLength": 48
            },
            "estimatingText": {
              "type": "string",
              "minLength": 1,
              "maxLength": 48
            }
          },
          "required": [
            "x",
            "y",
            "title",
            "confidenceLabel",
            "estimatingText"
          ]
        }
      },
      "required": [
        "layers"
      ],
      "additionalProperties": false
    },
    "assets": {
      "type": "object",
      "propertyNames": {
        "type": "string",
        "minLength": 1,
        "maxLength": 100,
        "pattern": "^assets/[a-zA-Z0-9_-]+\\.(png|webp|jpe?g)$"
      },
      "additionalProperties": {
        "type": "string",
        "minLength": 1,
        "maxLength": 2800000,
        "pattern": "^data:image/(png|webp|jpeg);base64,[A-Za-z0-9+/]+={0,2}$"
      },
      "maxProperties": 12
    }
  },
  "required": [
    "formatVersion",
    "id",
    "name",
    "scene"
  ],
  "additionalProperties": false,
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$defs": {
    "value": {
      "anyOf": [
        {
          "type": "number",
          "minimum": -720,
          "maximum": 720
        },
        {
          "$ref": "#/$defs/binding"
        }
      ]
    },
    "binding": {
      "type": "object",
      "properties": {
        "input": {
          "enum": [
            "rms",
            "peak",
            "left",
            "right",
            "bass",
            "mid",
            "treble",
            "band",
            "beat",
            "sine",
            "saw",
            "index"
          ]
        },
        "range": {
          "type": "array",
          "items": {
            "type": "number",
            "minimum": -720,
            "maximum": 720
          },
          "minItems": 2,
          "maxItems": 2
        },
        "hz": {
          "type": "array",
          "items": {
            "type": "number",
            "minimum": 20,
            "maximum": 20000
          },
          "minItems": 2,
          "maxItems": 2
        },
        "period": {
          "type": "number",
          "minimum": 0.1,
          "maximum": 120
        },
        "smoothingMs": {
          "type": "number",
          "minimum": 0,
          "maximum": 3000
        },
        "phase": {
          "type": "number",
          "minimum": 0,
          "maximum": 1
        },
        "curve": {
          "type": "array",
          "items": {
            "type": "number",
            "minimum": 0,
            "maximum": 1
          },
          "minItems": 2,
          "maxItems": 24
        }
      },
      "required": [
        "input",
        "range"
      ],
      "additionalProperties": false
    },
    "layer": {
      "type": "object",
      "properties": {
        "type": {
          "enum": [
            "circle",
            "rectangle",
            "polygon",
            "line",
            "waveform",
            "spectrum",
            "particles",
            "image",
            "cube"
          ]
        },
        "x": {
          "$ref": "#/$defs/value"
        },
        "y": {
          "$ref": "#/$defs/value"
        },
        "width": {
          "$ref": "#/$defs/value"
        },
        "height": {
          "$ref": "#/$defs/value"
        },
        "radius": {
          "$ref": "#/$defs/value"
        },
        "rotate": {
          "$ref": "#/$defs/value"
        },
        "opacity": {
          "$ref": "#/$defs/value"
        },
        "hue": {
          "$ref": "#/$defs/value"
        },
        "fill": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "stroke": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "gradient": {
          "type": "array",
          "items": {
            "type": "string",
            "minLength": 1,
            "maxLength": 9,
            "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
          },
          "minItems": 2,
          "maxItems": 8
        },
        "blend": {
          "enum": [
            "normal",
            "add",
            "screen",
            "multiply"
          ]
        },
        "repeat": {
          "type": "integer",
          "minimum": 1,
          "maximum": 48
        },
        "spread": {
          "type": "number",
          "minimum": 0,
          "maximum": 1
        },
        "sides": {
          "type": "integer",
          "minimum": 3,
          "maximum": 12
        },
        "count": {
          "type": "integer",
          "minimum": 8,
          "maximum": 96
        },
        "glow": {
          "type": "integer",
          "minimum": 0,
          "maximum": 16
        },
        "texture": {
          "type": "string",
          "minLength": 1,
          "maxLength": 100,
          "pattern": "^assets/[a-zA-Z0-9_-]+\\.(png|webp|jpe?g)$"
        },
        "emit": {
          "enum": [
            "beat",
            "continuous"
          ]
        },
        "rate": {
          "type": "number",
          "minimum": 1,
          "maximum": 60
        },
        "life": {
          "type": "number",
          "minimum": 0.1,
          "maximum": 8
        },
        "speed": {
          "type": "number",
          "minimum": 0,
          "maximum": 2
        },
        "rotateX": {
          "$ref": "#/$defs/value"
        },
        "rotateY": {
          "$ref": "#/$defs/value"
        },
        "faceColors": {
          "type": "array",
          "minItems": 6,
          "maxItems": 6,
          "items": {
            "type": "string",
            "minLength": 1,
            "maxLength": 9,
            "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
          }
        }
      },
      "required": [
        "type"
      ],
      "additionalProperties": false
    },
    "audioBinding3d": {
      "type": "object",
      "properties": {
        "source": {
          "enum": [
            "bass",
            "mid",
            "treble",
            "rms",
            "peak",
            "left",
            "right",
            "beat",
            "band",
            "currentTime",
            "duration",
            "remainingTime",
            "trackProgress",
            "introPhase",
            "outroPhase",
            "bpm",
            "confidence",
            "beatPhase",
            "beatCount",
            "beatDuration",
            "onset",
            "kick",
            "snare",
            "hihat",
            "beatPulse",
            "rhythmPulse",
            "kickHit",
            "snareHit",
            "drumHit",
            "labBpm",
            "labConfidence",
            "labBeatPhase"
          ]
        },
        "hz": {
          "type": "array",
          "items": {
            "type": "number",
            "minimum": 20,
            "maximum": 20000
          },
          "minItems": 2,
          "maxItems": 2
        },
        "multiplier": {
          "type": "number",
          "minimum": -1000,
          "maximum": 1000
        },
        "offset": {
          "type": "number",
          "minimum": -1000,
          "maximum": 1000
        },
        "min": {
          "type": "number",
          "minimum": -1000,
          "maximum": 1000
        },
        "max": {
          "type": "number",
          "minimum": -1000,
          "maximum": 1000
        },
        "attack": {
          "type": "number",
          "minimum": 0.001,
          "maximum": 10
        },
        "decay": {
          "type": "number",
          "minimum": 0.001,
          "maximum": 10
        },
        "modulate": {
          "enum": [
            "rms",
            "bass",
            "mid",
            "treble",
            "peak",
            "confidence",
            "onset",
            "kick",
            "snare",
            "hihat"
          ]
        },
        "anticipation": {
          "type": "number",
          "minimum": 0,
          "maximum": 0.3
        }
      },
      "required": [
        "source"
      ],
      "additionalProperties": false
    }
  }
}
```

## WebGL 3D
See 3d-guide.html and orbit-spectrum-three.playbroviz for the complete declarative 3D contract. The 3D renderer accepts box/plane rows, logarithmic FFT height bindings, per-array color gradients, reusable Catmull-Rom/Bézier paths and camera keyframes; it does not accept user code or shaders.

Scene canvas may declare opacity (0–1), blend (normal, multiply, screen, overlay, darken, lighten) and background (#RRGGBB or #RRGGBBAA). Unspecified properties retain the skin/player defaults.

3D object bindings: positionX/Y/Z, rotationX/Y/Z and scaleX/Y/Z each accept {source, hz?, multiplier?, offset?, min?, max?, attack?, decay?}. Sources: bass/mid/treble/rms/peak/left/right/beat/band. Band requires ascending hz pair. Value is smoothed with attack/decay in seconds, multiplied, offset and clamped, then added to the base transform (rotation degrees). See audio-bindings-example.playbroviz. Object bindings also support colorR/colorG/colorB, emission and opacity. camera.bindings supports speed and fov; lighting.bindings supports intensity and path speed. Binding values are added to their base values; camera speed adds to 1 and is clamped to 0.1–3, FOV to 15–120 degrees. Color channels and opacity clamp to 0–1, emission and intensity to 0–2. Light intensity scales the existing fixed face shading; emission brightens the same color without bloom. Opacity uses alpha blending with depth writes; overlapping transparent objects are not depth-sorted.

## 3D paths
scene.paths defines reusable paths with id, type catmullRom or bezier, points, duration, closed, loop, easing and optional timing keys {time, progress, easing}. Catmull-Rom is uniform; Bézier uses 3n+1 points, and closed Bézier endpoints must match. Closed paths are periodic. Open looping paths may jump unless their endpoints match. Timing keys must ascend from time/progress 0/0 to duration/1; easing is linear or smoothstep. Paths are parameter-based, not constant-distance; smoothstep stops at keys.

camera.path and object.path reference an id. Objects add the path position to their base position and may set orientToPath; camera may set followPathDirection or lookAtObject (object id), otherwise its existing keyframed lookAt is used. Camera keys support roll in degrees. lighting.path moves an optional positional light; lighting.position is the static alternative. camera.bindings.speed, object.bindings.pathSpeed and lighting.bindings.speed add to speed 1 and are integrated over time to avoid jumps. Built-in Orbit uses a closed Catmull-Rom camera path; path-engine-example.playbroviz demonstrates Bézier, moving object, lookAtObject and positional light. There is no collision detection or arc-length speed correction. Closed Bézier authors must align endpoint tangents for a smooth seam.

Audio marker bindings: `labBass60`, `labBass120`, `labBassEnergy` and `labBassEnvelope` refer to the Blue, Green, Red and Purple real-time detectors, respectively. In compatible numeric bindings they are 1 for 80 ms after a detection and otherwise 0; they are independent of BPM. They are estimates of low-frequency transients, not drum classifications.

The general Green BPM analysis exposes `bpm`, `confidence`, `beatPhase`, `beat`, and `bpmReliable` as read-only signals. Confidence and the lock duration are global user settings, not visualization parameters. `bpmReliable` is 1 only while confidence strictly exceeds the configured threshold. `bpm` is zero until the first accepted estimate and subsequently retains the last accepted value when confidence drops. In WebGL scenes, `number3d` objects have a `number` object with source, rounding (`round`, `floor`, `ceil`), extrusion, bevel, spacing and alignment (`left`, `center`, `right`). `visibility` compares a numeric source using `gt`, `gte`, `lt`, or `lte`. Digits use a seven-segment beveled mesh and cached GPU geometry. See `bpm.playbroviz` for a complete example.

3D scene labels also accept the generic numeric `visibility` comparison. For example, an analysis label can be shown while `bpm` is zero.

Scene `labels` overlay text on both canvas2d and webgl3d. Positions are normalized 0–1; `size` is in CSS pixels. Fonts are local system families only. Example: `{"text":"Hello","x":0.5,"y":0.8,"color":"#FFFFFF","size":18,"alignment":"center","fontFamily":"system","fontWeight":600,"opacity":0.9,"rotation":0}`. Optional `shadow` supplies color, blur, x and y; optional numeric `visibility` works as in 3D objects.

`text3d` objects use real extruded outlines with holes. Example object: `{"type":"text3d","position":[0,0,0],"scale":[1,1,1],"color":"#D7A928","text3d":{"text":"Hello","font":"sans","size":1,"extrusion":0.3,"spacing":1,"alignment":"center"}}`. Font profiles `sans` and `serif` are DejaVu Sans Bold and DejaVu Serif Bold (Bitstream Vera/DejaVu license); no bevel or complex shaping. `number3d.number.font` optionally selects the same glyph renderer; absent font retains the legacy seven-segment renderer.

Material V1: optional object `material` accepts `preset` (gold, chrome, iron, plastic, wood), `metallic`, `roughness`, and `specular` (each 0–1, overrides preset). Object `color` remains the base color; use a wood texture for wood grain. Optional `scene.reflectionEnvironment` has the same `texture`, `orientation`, `brightness` fields as `environment`, without changing the visible background; falls back to the skydome if omitted. Reflections and highlights are approximate, with no normal maps or refraction. Legacy shading remains default and is the fallback without OES_standard_derivatives. Example: `"material":{"preset":"gold","roughness":0.18}`.

Extruded font glyphs use interpolated normals on gently curved side segments; sharp corners and flat faces remain distinct. Bevel remains unsupported.
