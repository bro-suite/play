# PlayBro Skin SDK · version 1

**AI Bridge: Bring Your Own AI.**

A skin is UTF-8 JSON with the extension .playbroskin (ordinary .json also imports). Edit it in any text editor. Start with {"formatVersion":1,"name":"My skin"} and add only the overrides you need. Each import is a separate library entry. Use the sample files as starting points.

## Import and assets

Open Skins (diamond in the title bar), then Add skin → Add skin from file or Add skin from clipboard. Select one JSON file and optionally up to 32 PNG, WebP or JPEG files in the same file picker. A graphic named play.png is referenced in JSON as "assets/play.png". Image filenames may use letters A–Z/a–z, digits, underscores and hyphens, followed by a lower-case extension. You can work with normal files exported from any graphics editor. PlayBro embeds them automatically in exported .playbroskin files. The optional root assets object is a map of those paths to matching data:image/png, data:image/jpeg or data:image/webp Base64 URLs for self-contained files. No network URLs, HTML, SVG, JavaScript, executable hooks or arbitrary CSS are accepted.

Total selected file size and JSON length are limited to 8 MB. Encoded images may total up to 7 MB and each image may be up to 2048 × 2048 pixels. The assets limit is 32. GIF and custom fonts are unsupported.

## Static decorations (stage 1)
Optional root `decorations` contains up to 12 independent, non-interactive elements. Each has required `x`, `y`, `width`, `height` in percentages of the player, plus optional `opacity` (0–100), `rotate` (−180–180 degrees), `shape` (rectangle, ellipse, diamond or hexagon), hex `color`, image asset reference and `fit` (contain, cover or fill). x/y locate the element centre. Elements paint behind positioned controls and never receive input. They are static: no state, arbitrary code or animation. Decoration skins have a 16-million-pixel aggregate decoded-image budget in addition to the existing encoded limits. Older skins retain their previous limits.

### Layout additions (stage 2)
Decorations may set `anchor` to center, top-left, top, top-right, left, right, bottom-left, bottom or bottom-right. The anchor is aligned with the percentage x/y point; omitted anchor retains the original center behavior. `visible:false` hides a decoration and `hideNarrow:true` hides it at the narrow breakpoint. Optional root `narrowMaxWidth` sets this breakpoint from 240 to 1200 CSS pixels (default 420). `nineSlice` (1–128 source pixels) uses a selected image as a stretchable border; image is required. Component styles accept uniform `margin` in pixels and text `align` (left, center, right); `iconSize` sets the icon dimensions in pixels on a component. Core controls cannot be hidden. The optional root `breakpoints` accepts up to four `{maxWidth, view}` entries (240–1600 px); matching views cascade from larger to smaller widths after `narrow`. State-driven visibility is not yet available.

## Layers and layout

The root accepts formatVersion (required, 1), name (required), author, design, modes, narrow, narrowMaxWidth, breakpoints, decorations and assets. A View object may appear in design, in modes for mini, compact, expanded, normal, theatre or fullscreen, and in narrow (default up to 420 CSS pixels; configurable using narrowMaxWidth). Overrides cascade by property from design to the current mode and then narrow. An omitted property retains the earlier value or the built-in default. Changing skins does not replace player controls, video, audio graph or playlist. Existing availability rules apply (for example, subtitle selection only appears when applicable).

Each View supports theme, preferredSize, layout, components and visualizer. preferredSize is [width,height] in pixels. It sets preferred page dimensions for a browser tab and an advisory window size when switching modes in an installed app. The browser controls outer window resize and fullscreen. The theme contains surface, text, accent, font and cornerRadius. Set colorScheme to light or dark to match native browser controls to the skin. Fonts: system, mono, serif, rounded, industrial, humanist, geometric, editorial, neo, terminal, soft, script, botanical, display, precision, fashion, playful, space, slab. Colors use #RRGGBB or #RRGGBBAA. Existing controls can define their own foreground and background overrides; set components individually when a theme token is insufficient.

layout.columns defines the panel grid, e.g. ["2fr","1fr","80px"]. layout.rows optionally defines track heights, with "auto" also allowed. layout.gap is in pixels. With layout.controls "individual" (the default with a grid), the transport and tools wrappers flatten so their buttons and volume group can occupy separate cells. Use "grouped" to put transport/tools in cells as groups. Stage, timeline, equalizer and status are direct children of the panel grid. Coordinates are one-based. A component cell is {"column":1,"row":2,"columns":3,"rows":1}; span defaults to one. Unassigned panel items use grid auto-placement. Place two components into the same cell, with layer set on one or both, to overlap them. Items inside the title bar, stage, playlist, timeline, volume or equalizer retain their parents. Their positions can be adjusted with x, y and layer. This keeps the native video and its subtitle and fullscreen behavior intact.

## Track placement

Set trackPlacement.title independently in design, modes, narrow or breakpoints: overlay (default), below, appHeader (beside the logo), or hidden. Legacy header remains an alias for appHeader. The window title is always updated independently of the placement; visibility depends on browser and OS. Legacy windowTitle skin values migrate to hidden. Users can override title placement per skin or restore Skin default. Legacy trackPlacement.artwork values remain accepted; album artwork follows title placement and is hidden for appHeader and hidden. The PlayBro name and app-header media title use the bundled Roboto Condensed Medium at 14 CSS px; brand font settings do not override these header texts. Brand color and graphics remain skin-controlled. Components.trackInfo supports font (system, mono, serif, rounded, industrial, humanist, geometric, editorial, neo, terminal, soft, script, botanical, display, precision, fashion, playful, space, slab), fontSize in pixels, textShadow, textOutline, boxShadow and backdropBlur. Use background with #RRGGBB for a solid fill or #RRGGBBAA for a translucent fill without fading the text.

## Component reference

- Window: surface (entire app), titleBar (header), brand (app name and icon), layoutMode, language, about, skins.
- Media: stage (content well), artwork, trackInfo, visualizer (canvas).
- Queue: playlist (content overlay), playlistList (scroll area), playlistRow (each row), playlistPlay, playlistDrag, playlistRemove, playlistToggle, playlistClear, playlistReconnect.
- Audio/tools: equalizer (whole panel), equalizerBand (each range input), tools (secondary control bar), open, folder, subtitleTrack, captions, fullscreen, snapshot, visualMode, manageViz, vizFullscreen, equalizerToggle, status.
- Playback: transport (button group), shuffle, previous, playPause, stop, next, repeat, volume (group), volumeSlider (range input), timeline (group), elapsed, seek (range input), duration.

## Component properties and states

- background, color, border are colors; borderWidth, radius, padding, width, height and fontSize are pixels; weight is numeric font weight; opacity is 0–100.
- gradient is {"type":"linear","angle":180,"colors":["#FFFFFF","#444444"]} or {"type":"radial","colors":["#FFFFFF","#444444"]}. Two to 16 hex colors; linear angle is 0–360 degrees (default 180). Images layer above gradients.
- borderTop, borderRight, borderBottom, borderLeft set individual edge colors; borderTopWidth, borderRightWidth, borderBottomWidth, borderLeftWidth set edge widths in pixels (0–12), overriding border and borderWidth. Applies to components, hover, focus, active and thumb. For a bevel, use light top/left and dark bottom/right.
- Use 8-digit hex colors (#RRGGBBAA) for translucent backgrounds, borders and gradient stops without fading text or children. opacity (0–100) fades the whole component including its contents. backdropBlur (0–24 px) blurs content behind a translucent component when supported by the browser. It applies to component, hover, active, focus and thumb styles. Example: {"background":"#24567899","backdropBlur":12,"border":"#FFFFFF80","borderWidth":1}. This only blurs content inside the web page; transparency through the native PWA window to the desktop is browser/OS controlled and not guaranteed. Blur can cost GPU resources; use sparingly.
- Text effects: use `textShadow` with `color` (#RRGGBB or #RRGGBBAA), optional `x` and `y` offsets (-24 to 24 px, default 0) and `blur` (0–32 px, default 0). Use `textOutline` with `color` and `width` (0–8 px). Example: {"textShadow":{"color":"#000000CC","x":1,"y":2,"blur":4},"textOutline":{"color":"#000000","width":1}}. Effects apply to components and their hover, active and focus styles, including track titles. Text outlines use browser text-stroke support; unsupported browsers retain readable unoutlined text.
- Components and their hover, active, focus and thumb styles support `boxShadow`: {"color":"#59F6D799","x":0,"y":2,"blur":12,"spread":1,"inset":false}. Offsets are -48–48 px, blur 0–64, spread -24–24; optional values default to zero/false. For an inset shadow set inset to true. `transitionMs` on a component sets a 0–2000 ms transition for color, background color, border color, box shadow and opacity; it is disabled when reduced motion is requested. Gradient type also supports conic (angle is its starting angle). Radial gradients accept shape circle (default) or ellipse. Each gradient color can be a hex string or a {"color":"#RRGGBB","position":50} stop (0–100 percent); at least two are required. Example: {"type":"linear","angle":180,"colors":[{"color":"#FFFFFF","position":0},{"color":"#334455","position":75},"#101820"]}. Gradients themselves switch immediately; only the listed properties transition.
- image assigns a background image, icon replaces a button glyph with a graphic. Both refer to assets/<filename>. fit is cover, contain or fill. Prefer icon for icon buttons and image for surfaces.
- shape is rectangle, ellipse, diamond or hexagon. Shapes clip the component including its descendants. Use radius for rounded corners. For custom silhouettes, polygon takes 3–16 [x,y] points in percentages and overrides shape. x and y translate in pixels, rotate takes degrees, layer sets stacking order.
- hover, active and focus take the same visual style fields. active covers pressed buttons and the currently playing row's play button. State overrides should preserve sufficient contrast and keyboard focus.
- thumb styles the native range thumb for seek, volumeSlider or equalizerBand. The component background styles the rail. Sizes and colors can be set independently.
- cell places a direct panel-grid child (see layout). Other components remain positioned inside their host.
- animation is {"kind":"pulse","ms":1200}; kinds are pulse, float and glow. Animations are finite and respect reduced motion.
- visualizer is a View setting: palette is a list of colors; bars sets the spectrum bar count; style is solid, segments or outline for Spectrum, or analog for stereo VU. Palette also colors the scope and VU output. Optional defaultId refers to an installed .playbroviz ID or spectrum, scope, vu or off. An explicit user choice takes priority.

## Validation and troubleshooting

The schema below is JSON Schema Draft 2020-12 and can be used with any compatible editor or validator. Import also checks image signatures, dimensions and asset references. PlayBro reports the JSON field path for validation problems. Unknown keys are errors; check spelling and formatVersion, remove comments/trailing commas, and use only listed properties. If buttons overlap in a small window, add narrow overrides or avoid fixed widths. For a missing asset, select it with the JSON or use a self-contained export. To test a layout, preview it while playing a file and check the playlist, sliders, focus, narrow windows and Fullscreen. Close with ×, Escape or a click outside to revert, or choose Apply to keep the preview.

## Instructions for an AI

Use this complete guide and schema as the contract. Given a user's design description, return exactly one valid version-1 .playbroskin JSON document, or provide the JSON and separate ordinary graphics with exact assets/ references if the user will import them together. Keep PlayBro's functional controls reachable. Start from a short override for simple requests; for radical layouts use a grid and explicit cells, plus a narrow override. Do not invent properties, reference PlayBro code, require a tool/plugin, or emit HTML, CSS, JavaScript or external URLs. State the suggested filename outside the JSON if the interface cannot attach a file. Check your result against the schema and the cross-field asset rules above.

A small custom layout example:
```json
{"formatVersion":1,"name":"Signal","design":{"layout":{"columns":["1fr","1fr"],"controls":"grouped"},"components":{"stage":{"cell":{"column":1,"row":1,"columns":2},"radius":24,"height":100},"transport":{"cell":{"column":1,"row":2,"columns":2}},"timeline":{"cell":{"column":1,"row":3,"columns":2}}},"visualizer":{"palette":["#45FFFF","#845AFF"],"bars":24,"style":"segments"}}}
```

## Complete machine-readable schema

```json
{
  "type": "object",
  "properties": {
    "formatVersion": {
      "const": 1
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
    "design": {
      "$ref": "#/$defs/view"
    },
    "narrow": {
      "$ref": "#/$defs/view"
    },
    "modes": {
      "type": "object",
      "properties": {
        "mini": {
          "$ref": "#/$defs/view"
        },
        "compact": {
          "$ref": "#/$defs/view"
        },
        "expanded": {
          "$ref": "#/$defs/view"
        },
        "normal": {
          "$ref": "#/$defs/view"
        },
        "theatre": {
          "$ref": "#/$defs/view"
        },
        "fullscreen": {
          "$ref": "#/$defs/view"
        }
      },
      "additionalProperties": false,
      "required": []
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
        "maxLength": 5600000,
        "pattern": "^data:image/(png|webp|jpeg);base64,[A-Za-z0-9+/]+={0,2}$"
      },
      "maxProperties": 32
    },
    "decorations": {
      "type": "array",
      "maxItems": 12,
      "items": {
        "$ref": "#/$defs/decoration"
      }
    },
    "narrowMaxWidth": {
      "type": "integer",
      "minimum": 240,
      "maximum": 1200
    },
    "breakpoints": {
      "type": "array",
      "maxItems": 4,
      "items": {
        "type": "object",
        "properties": {
          "maxWidth": {
            "type": "integer",
            "minimum": 240,
            "maximum": 1600
          },
          "view": {
            "$ref": "#/$defs/view"
          }
        },
        "required": [
          "maxWidth",
          "view"
        ],
        "additionalProperties": false
      }
    }
  },
  "additionalProperties": false,
  "required": [
    "formatVersion",
    "name"
  ],
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$defs": {
    "style": {
      "type": "object",
      "properties": {
        "background": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "color": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "border": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "radius": {
          "type": "integer",
          "minimum": 0,
          "maximum": 500
        },
        "borderWidth": {
          "type": "integer",
          "minimum": 0,
          "maximum": 12
        },
        "opacity": {
          "type": "integer",
          "minimum": 0,
          "maximum": 100
        },
        "fontSize": {
          "type": "integer",
          "minimum": 8,
          "maximum": 72
        },
        "weight": {
          "type": "integer",
          "minimum": 100,
          "maximum": 900
        },
        "padding": {
          "type": "integer",
          "minimum": 0,
          "maximum": 48
        },
        "width": {
          "type": "integer",
          "minimum": 16,
          "maximum": 1200
        },
        "height": {
          "type": "integer",
          "minimum": 16,
          "maximum": 900
        },
        "image": {
          "type": "string",
          "minLength": 1,
          "maxLength": 100,
          "pattern": "^assets/[a-zA-Z0-9_-]+\\.(png|webp|jpe?g)$"
        },
        "fit": {
          "enum": [
            "cover",
            "contain",
            "fill"
          ]
        },
        "shape": {
          "enum": [
            "rectangle",
            "ellipse",
            "diamond",
            "hexagon"
          ]
        },
        "x": {
          "type": "integer",
          "minimum": -200,
          "maximum": 200
        },
        "y": {
          "type": "integer",
          "minimum": -200,
          "maximum": 200
        },
        "layer": {
          "type": "integer",
          "minimum": -1,
          "maximum": 5
        },
        "rotate": {
          "type": "integer",
          "minimum": -180,
          "maximum": 180
        },
        "polygon": {
          "type": "array",
          "minItems": 3,
          "maxItems": 16,
          "items": {
            "type": "array",
            "minItems": 2,
            "maxItems": 2,
            "items": {
              "type": "integer",
              "minimum": 0,
              "maximum": 100
            }
          }
        },
        "gradient": {
          "$ref": "#/$defs/gradient"
        },
        "borderTop": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "borderTopWidth": {
          "type": "integer",
          "minimum": 0,
          "maximum": 12
        },
        "borderRight": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "borderRightWidth": {
          "type": "integer",
          "minimum": 0,
          "maximum": 12
        },
        "borderBottom": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "borderBottomWidth": {
          "type": "integer",
          "minimum": 0,
          "maximum": 12
        },
        "borderLeft": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "borderLeftWidth": {
          "type": "integer",
          "minimum": 0,
          "maximum": 12
        },
        "backdropBlur": {
          "type": "integer",
          "minimum": 0,
          "maximum": 24
        },
        "textShadow": {
          "$ref": "#/$defs/textShadow"
        },
        "textOutline": {
          "$ref": "#/$defs/textOutline"
        },
        "boxShadow": {
          "$ref": "#/$defs/boxShadow"
        },
        "font": {
          "enum": [
            "system",
            "mono",
            "serif",
            "rounded",
            "industrial",
            "humanist",
            "geometric",
            "editorial",
            "neo",
            "terminal",
            "soft",
            "script",
            "botanical",
            "display",
            "precision",
            "fashion",
            "playful",
            "space",
            "slab"
          ]
        },
        "margin": {
          "type": "integer",
          "minimum": 0,
          "maximum": 128
        },
        "align": {
          "enum": [
            "left",
            "center",
            "right"
          ]
        }
      },
      "additionalProperties": false,
      "required": []
    },
    "component": {
      "type": "object",
      "properties": {
        "background": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "color": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "border": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "radius": {
          "type": "integer",
          "minimum": 0,
          "maximum": 500
        },
        "borderWidth": {
          "type": "integer",
          "minimum": 0,
          "maximum": 12
        },
        "opacity": {
          "type": "integer",
          "minimum": 0,
          "maximum": 100
        },
        "fontSize": {
          "type": "integer",
          "minimum": 8,
          "maximum": 72
        },
        "weight": {
          "type": "integer",
          "minimum": 100,
          "maximum": 900
        },
        "padding": {
          "type": "integer",
          "minimum": 0,
          "maximum": 48
        },
        "width": {
          "type": "integer",
          "minimum": 16,
          "maximum": 1200
        },
        "height": {
          "type": "integer",
          "minimum": 16,
          "maximum": 900
        },
        "image": {
          "type": "string",
          "minLength": 1,
          "maxLength": 100,
          "pattern": "^assets/[a-zA-Z0-9_-]+\\.(png|webp|jpe?g)$"
        },
        "fit": {
          "enum": [
            "cover",
            "contain",
            "fill"
          ]
        },
        "shape": {
          "enum": [
            "rectangle",
            "ellipse",
            "diamond",
            "hexagon"
          ]
        },
        "x": {
          "type": "integer",
          "minimum": -200,
          "maximum": 200
        },
        "y": {
          "type": "integer",
          "minimum": -200,
          "maximum": 200
        },
        "layer": {
          "type": "integer",
          "minimum": -1,
          "maximum": 5
        },
        "rotate": {
          "type": "integer",
          "minimum": -180,
          "maximum": 180
        },
        "icon": {
          "type": "string",
          "minLength": 1,
          "maxLength": 100,
          "pattern": "^assets/[a-zA-Z0-9_-]+\\.(png|webp|jpe?g)$"
        },
        "hover": {
          "$ref": "#/$defs/style"
        },
        "active": {
          "$ref": "#/$defs/style"
        },
        "focus": {
          "$ref": "#/$defs/style"
        },
        "animation": {
          "type": "object",
          "properties": {
            "kind": {
              "enum": [
                "pulse",
                "float",
                "glow"
              ]
            },
            "ms": {
              "type": "integer",
              "minimum": 200,
              "maximum": 10000
            }
          },
          "additionalProperties": false,
          "required": []
        },
        "cell": {
          "type": "object",
          "properties": {
            "column": {
              "type": "integer",
              "minimum": 1,
              "maximum": 12
            },
            "row": {
              "type": "integer",
              "minimum": 1,
              "maximum": 16
            },
            "columns": {
              "type": "integer",
              "minimum": 1,
              "maximum": 12
            },
            "rows": {
              "type": "integer",
              "minimum": 1,
              "maximum": 16
            }
          },
          "additionalProperties": false,
          "required": [
            "column",
            "row"
          ]
        },
        "thumb": {
          "$ref": "#/$defs/style"
        },
        "polygon": {
          "type": "array",
          "minItems": 3,
          "maxItems": 16,
          "items": {
            "type": "array",
            "minItems": 2,
            "maxItems": 2,
            "items": {
              "type": "integer",
              "minimum": 0,
              "maximum": 100
            }
          }
        },
        "gradient": {
          "$ref": "#/$defs/gradient"
        },
        "borderTop": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "borderTopWidth": {
          "type": "integer",
          "minimum": 0,
          "maximum": 12
        },
        "borderRight": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "borderRightWidth": {
          "type": "integer",
          "minimum": 0,
          "maximum": 12
        },
        "borderBottom": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "borderBottomWidth": {
          "type": "integer",
          "minimum": 0,
          "maximum": 12
        },
        "borderLeft": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "borderLeftWidth": {
          "type": "integer",
          "minimum": 0,
          "maximum": 12
        },
        "backdropBlur": {
          "type": "integer",
          "minimum": 0,
          "maximum": 24
        },
        "textShadow": {
          "$ref": "#/$defs/textShadow"
        },
        "textOutline": {
          "$ref": "#/$defs/textOutline"
        },
        "boxShadow": {
          "$ref": "#/$defs/boxShadow"
        },
        "transitionMs": {
          "type": "integer",
          "minimum": 0,
          "maximum": 2000
        },
        "font": {
          "enum": [
            "system",
            "mono",
            "serif",
            "rounded",
            "industrial",
            "humanist",
            "geometric",
            "editorial",
            "neo",
            "terminal",
            "soft",
            "script",
            "botanical",
            "display",
            "precision",
            "fashion",
            "playful",
            "space",
            "slab"
          ]
        },
        "margin": {
          "type": "integer",
          "minimum": 0,
          "maximum": 128
        },
        "align": {
          "enum": [
            "left",
            "center",
            "right"
          ]
        },
        "iconSize": {
          "type": "integer",
          "minimum": 4,
          "maximum": 256
        }
      },
      "additionalProperties": false,
      "required": []
    },
    "view": {
      "type": "object",
      "properties": {
        "theme": {
          "type": "object",
          "properties": {
            "surface": {
              "type": "string",
              "minLength": 1,
              "maxLength": 9,
              "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
            },
            "text": {
              "type": "string",
              "minLength": 1,
              "maxLength": 9,
              "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
            },
            "accent": {
              "type": "string",
              "minLength": 1,
              "maxLength": 9,
              "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
            },
            "font": {
              "enum": [
                "system",
                "mono",
                "serif",
                "rounded",
                "industrial",
                "humanist",
                "geometric",
                "editorial",
                "neo",
                "terminal",
                "soft",
                "script",
                "botanical",
                "display",
                "precision",
                "fashion",
                "playful",
                "space",
                "slab"
              ]
            },
            "cornerRadius": {
              "type": "integer",
              "minimum": 0,
              "maximum": 500
            },
            "windowColor": {
              "type": "string",
              "minLength": 1,
              "maxLength": 9,
              "pattern": "^(system|#[0-9a-fA-F]{6})$"
            },
            "colorScheme": {
              "enum": [
                "light",
                "dark"
              ]
            }
          },
          "additionalProperties": false,
          "required": []
        },
        "preferredSize": {
          "type": "array",
          "items": {
            "type": "integer",
            "minimum": 160,
            "maximum": 2000
          },
          "minItems": 2,
          "maxItems": 2
        },
        "layout": {
          "type": "object",
          "properties": {
            "columns": {
              "type": "array",
              "items": {
                "type": "string",
                "minLength": 1,
                "maxLength": 8,
                "pattern": "^[1-9][0-9]{0,2}(px|fr)$"
              },
              "minItems": 1,
              "maxItems": 12
            },
            "rows": {
              "type": "array",
              "items": {
                "type": "string",
                "minLength": 1,
                "maxLength": 8,
                "pattern": "^(auto|[1-9][0-9]{0,2}(px|fr))$"
              },
              "minItems": 1,
              "maxItems": 16
            },
            "gap": {
              "type": "integer",
              "minimum": 0,
              "maximum": 40
            },
            "controls": {
              "enum": [
                "grouped",
                "individual"
              ]
            }
          },
          "additionalProperties": false,
          "required": [
            "columns"
          ]
        },
        "components": {
          "type": "object",
          "properties": {
            "surface": {
              "$ref": "#/$defs/component"
            },
            "titleBar": {
              "$ref": "#/$defs/component"
            },
            "brand": {
              "$ref": "#/$defs/component"
            },
            "layoutMode": {
              "$ref": "#/$defs/component"
            },
            "language": {
              "$ref": "#/$defs/component"
            },
            "about": {
              "$ref": "#/$defs/component"
            },
            "stage": {
              "$ref": "#/$defs/component"
            },
            "artwork": {
              "$ref": "#/$defs/component"
            },
            "trackInfo": {
              "$ref": "#/$defs/component"
            },
            "visualizer": {
              "$ref": "#/$defs/component"
            },
            "playlist": {
              "$ref": "#/$defs/component"
            },
            "playlistList": {
              "$ref": "#/$defs/component"
            },
            "playlistRow": {
              "$ref": "#/$defs/component"
            },
            "equalizer": {
              "$ref": "#/$defs/component"
            },
            "equalizerBand": {
              "$ref": "#/$defs/component"
            },
            "transport": {
              "$ref": "#/$defs/component"
            },
            "timeline": {
              "$ref": "#/$defs/component"
            },
            "elapsed": {
              "$ref": "#/$defs/component"
            },
            "seek": {
              "$ref": "#/$defs/component"
            },
            "duration": {
              "$ref": "#/$defs/component"
            },
            "shuffle": {
              "$ref": "#/$defs/component"
            },
            "previous": {
              "$ref": "#/$defs/component"
            },
            "playPause": {
              "$ref": "#/$defs/component"
            },
            "stop": {
              "$ref": "#/$defs/component"
            },
            "next": {
              "$ref": "#/$defs/component"
            },
            "repeat": {
              "$ref": "#/$defs/component"
            },
            "playlistToggle": {
              "$ref": "#/$defs/component"
            },
            "volume": {
              "$ref": "#/$defs/component"
            },
            "volumeSlider": {
              "$ref": "#/$defs/component"
            },
            "tools": {
              "$ref": "#/$defs/component"
            },
            "open": {
              "$ref": "#/$defs/component"
            },
            "folder": {
              "$ref": "#/$defs/component"
            },
            "subtitleTrack": {
              "$ref": "#/$defs/component"
            },
            "captions": {
              "$ref": "#/$defs/component"
            },
            "fullscreen": {
              "$ref": "#/$defs/component"
            },
            "visualMode": {
              "$ref": "#/$defs/component"
            },
            "equalizerToggle": {
              "$ref": "#/$defs/component"
            },
            "status": {
              "$ref": "#/$defs/component"
            },
            "skins": {
              "$ref": "#/$defs/component"
            },
            "playlistPlay": {
              "$ref": "#/$defs/component"
            },
            "playlistDrag": {
              "$ref": "#/$defs/component"
            },
            "playlistRemove": {
              "$ref": "#/$defs/component"
            },
            "snapshot": {
              "$ref": "#/$defs/component"
            },
            "manageViz": {
              "$ref": "#/$defs/component"
            },
            "vizFullscreen": {
              "$ref": "#/$defs/component"
            },
            "playlistClear": {
              "$ref": "#/$defs/component"
            },
            "playlistReconnect": {
              "$ref": "#/$defs/component"
            }
          },
          "additionalProperties": false,
          "required": []
        },
        "visualizer": {
          "type": "object",
          "properties": {
            "palette": {
              "type": "array",
              "items": {
                "type": "string",
                "minLength": 1,
                "maxLength": 9,
                "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
              },
              "minItems": 1,
              "maxItems": 16
            },
            "bars": {
              "type": "integer",
              "minimum": 8,
              "maximum": 96
            },
            "style": {
              "enum": [
                "solid",
                "segments",
                "outline",
                "analog"
              ]
            },
            "defaultId": {
              "type": "string",
              "minLength": 1,
              "maxLength": 80,
              "pattern": "^[a-z][a-z0-9._-]+$"
            }
          },
          "additionalProperties": false,
          "required": []
        },
        "trackPlacement": {
          "type": "object",
          "properties": {
            "title": {
              "enum": [
                "overlay",
                "header",
                "below",
                "hidden"
              ]
            },
            "artwork": {
              "enum": [
                "overlay",
                "header",
                "below",
                "hidden"
              ]
            }
          },
          "additionalProperties": false
        }
      },
      "additionalProperties": false,
      "required": []
    },
    "gradient": {
      "type": "object",
      "properties": {
        "type": {
          "enum": [
            "linear",
            "radial",
            "conic"
          ]
        },
        "angle": {
          "type": "integer",
          "minimum": 0,
          "maximum": 360
        },
        "colors": {
          "type": "array",
          "minItems": 2,
          "maxItems": 16,
          "items": {
            "anyOf": [
              {
                "type": "string",
                "minLength": 1,
                "maxLength": 9,
                "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
              },
              {
                "$ref": "#/$defs/gradientStop"
              }
            ]
          }
        },
        "shape": {
          "enum": [
            "circle",
            "ellipse"
          ]
        }
      },
      "required": [
        "type",
        "colors"
      ],
      "additionalProperties": false
    },
    "textShadow": {
      "type": "object",
      "properties": {
        "color": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "x": {
          "type": "integer",
          "minimum": -24,
          "maximum": 24
        },
        "y": {
          "type": "integer",
          "minimum": -24,
          "maximum": 24
        },
        "blur": {
          "type": "integer",
          "minimum": 0,
          "maximum": 32
        }
      },
      "required": [
        "color"
      ],
      "additionalProperties": false
    },
    "textOutline": {
      "type": "object",
      "properties": {
        "color": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "width": {
          "type": "number",
          "minimum": 0,
          "maximum": 8
        }
      },
      "required": [
        "color",
        "width"
      ],
      "additionalProperties": false
    },
    "boxShadow": {
      "type": "object",
      "properties": {
        "color": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "x": {
          "type": "integer",
          "minimum": -48,
          "maximum": 48
        },
        "y": {
          "type": "integer",
          "minimum": -48,
          "maximum": 48
        },
        "blur": {
          "type": "integer",
          "minimum": 0,
          "maximum": 64
        },
        "spread": {
          "type": "integer",
          "minimum": -24,
          "maximum": 24
        },
        "inset": {
          "enum": [
            true,
            false
          ]
        }
      },
      "required": [
        "color"
      ],
      "additionalProperties": false
    },
    "gradientStop": {
      "type": "object",
      "properties": {
        "color": {
          "type": "string",
          "minLength": 1,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "position": {
          "type": "integer",
          "minimum": 0,
          "maximum": 100
        }
      },
      "required": [
        "color",
        "position"
      ],
      "additionalProperties": false
    },
    "decoration": {
      "type": "object",
      "properties": {
        "x": {
          "type": "number",
          "minimum": 0,
          "maximum": 100
        },
        "y": {
          "type": "number",
          "minimum": 0,
          "maximum": 100
        },
        "width": {
          "type": "number",
          "minimum": 1,
          "maximum": 100
        },
        "height": {
          "type": "number",
          "minimum": 1,
          "maximum": 100
        },
        "opacity": {
          "type": "integer",
          "minimum": 0,
          "maximum": 100
        },
        "rotate": {
          "type": "number",
          "minimum": -180,
          "maximum": 180
        },
        "shape": {
          "enum": [
            "rectangle",
            "ellipse",
            "diamond",
            "hexagon"
          ]
        },
        "color": {
          "type": "string",
          "minLength": 7,
          "maxLength": 9,
          "pattern": "^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$"
        },
        "image": {
          "type": "string",
          "minLength": 1,
          "maxLength": 100,
          "pattern": "^assets/[a-zA-Z0-9_-]+\\.(png|webp|jpe?g)$"
        },
        "fit": {
          "enum": [
            "contain",
            "cover",
            "fill"
          ]
        },
        "anchor": {
          "enum": [
            "center",
            "top-left",
            "top",
            "top-right",
            "left",
            "right",
            "bottom-left",
            "bottom",
            "bottom-right"
          ]
        },
        "visible": {
          "type": "boolean"
        },
        "hideNarrow": {
          "type": "boolean"
        },
        "nineSlice": {
          "type": "integer",
          "minimum": 1,
          "maximum": 128
        }
      },
      "required": [
        "x",
        "y",
        "width",
        "height"
      ],
      "additionalProperties": false
    }
  }
}
```
