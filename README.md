# Shell morphospace

An interactive 3D morphospace for shell shape. Three generative models share one
scene; sliders and presets generate the geometry live in the browser.

**Live demo:** <https://danlooo.github.io/shell-morphospace/>

No build step, no dependencies to install — everything lives in
[`index.html`](index.html). Three.js (r128) and TrackballControls load from a CDN
at runtime, so an internet connection is required on first load.

## Run

Open `index.html` in a modern browser. If the CDN is unreachable, the panel shows
a fallback message instead of the scene.

## Models

Tabs are ordered by publication year.

| Tab | Parameters | Aperture |
| --- | --- | --- |
| **Raup 1966** — general coiled shells | `W` whorl expansion, `D` distance from axis, `T` translation | circle |
| **Raup 1967** — ammonites | `W`, `D`, `T`, `Wh` relative whorl height, `Ww` relative whorl width, `R` ribs per whorl | ellipse |
| **Stanley 1970** — clams | `L` length, `H` height, `I` valve inflation, `R` radial ribs | — |
| **Ackerly 1989** — brachiopods, unequal valves | `L` length, `Wd` width, `Hp`/`Hb` pedicle/brachial valve depth, `F` fold/sulcus, `R` costellae | — |

Brachiopods have no single canonical parameterization; the tab is styled after
Ackerly's accretionary growth work but is not a reimplementation of his
growth-vector model.

Coiled models sweep an aperture along a logarithmic helico-spiral
(`a(θ) = W^(θ/2π)`); the ammonite tab scales the aperture in the coiling plane
(`Wh`) and across it (`Ww`), and modulates its size along the coil to create
ribs. Each geometry is centred and normalized to a constant on-screen size.

Presets: garden snail, nautilus, ammonite, whelk, uncoiled; goniatite, ceratite,
ammonite, heteromorph; round, cockle-like, elongate, scallop-like; terebratulid,
rhynchonellid, spiriferid, productid.

## Controls

- Drag to tumble freely, including over the poles; scroll or pinch to zoom.
- Sliders rebuild the mesh on the next animation frame.
- Auto-rotate toggle and **Reset view** apply to all models.
- On phones the panel becomes a collapsible bottom sheet; tap the handle to hide
  or show it. The camera reframes so the shell stays centred in the visible
  strip above the sheet.

## Scope and limitations

- The models are illustrative, not reconstructions: no lattice, spines,
  siphuncle, hinge plate or apertural modifications.
- The clam model is a stylized paired-valve dome; the Stanley 1970 tab is an
  attribution for the bivalve form/function morphospace, not a reimplementation
  of its measurements.
- The brachiopod model is likewise stylized: a full elliptical outline with two
  unequal domed valves. It has no hinge teeth, interarea, or pedicle opening,
  and productid spines are not modeled.
- Ribs are a simple sinusoidal modulation of the aperture, not a growth model.
- Aperture ellipse extrema (`D` near 0 with large `Wh`) can make whorls cross the
  coiling axis — a boundary of the morphospace rather than an error.

## References

- Raup, D. M. 1966. Geometric analysis of shell coiling: general problems.
  *Journal of Paleontology* 40: 1178–1190.
- Raup, D. M. 1967. Geometric analysis of shell coiling: coiling in ammonoids.
  *Journal of Paleontology* 41: 1–18.
- Stanley, S. M. 1970. Relation of shell form to life habits of the Bivalvia
  (Mollusca). *Geological Society of America Memoir* 125.
- Ackerly, S. C. 1989. Kinematics of accretionary shell growth, with examples
  from brachiopods and molluscs. *Paleobiology* 15: 147–164.

## Files

- `index.html` — markup, styles, and the full application (geometry, scene, UI).
