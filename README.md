<!--
Section order follows the standard-readme spec (RichardLitt/standard-readme, MIT,
commit 5d18ad4db6a39fde5dc845258828153eda9828e8). Preview image, "Built with" and
"Acknowledgments" follow othneildrew/Best-README-Template (Unlicense, commit
fc444eb7b04b2e4863f6080b1507a219e95103fa). Both used as structure only; text written fresh.
-->
# Resonant Barrier Probe · 3D concept model

An iPhone-viewable 3D concept model of the Resonant Barrier Probe, in one HTML file. It is a **Class C mock**: a shape study you can turn and zoom. It is **not a medical device**, does not measure anything, and makes no clinical claim.

<p align="center">
  <img src="docs/preview-phone.png" alt="Phone view of the probe model: a dark cylindrical body with a white dome on top and a green indicator panel, under the title Resonant Barrier Probe" width="260">
</p>

## Contents

- [Background](#background)
- [View it](#view-it)
- [Controls](#controls)
- [How it behaves](#how-it-behaves)
- [Built with](#built-with)
- [Acknowledgments](#acknowledgments)
- [License](#license)

## Background

The page shows the probe's outer form (body, cap, dome and indicator panel) so it can be looked at from any angle on a phone. Nothing in the scene stands for a measured value.

## View it

There is no hosted copy yet. To view it:

1. Download `index.html` (or clone the repo).
2. Serve the folder locally, for example `python3 -m http.server 8000`, then open `http://localhost:8000/`.

The page loads three.js r128 from cdnjs, so it needs a network connection the first time.

## Controls

| Input | What it does |
|---|---|
| Drag (finger, mouse or pen) | Turns the model |
| Pinch, or mouse scroll | Zooms in and out |
| Leave it alone for 3 s | Auto-rotate resumes (unless Reduce Motion is on) |

The on-screen line always says which of these is active.

## How it behaves

- **Reduce Motion:** if the device asks for reduced motion, auto-rotate stays off and the label says so.
- **Battery:** the render loop runs only while the tab is visible and the model is moving; otherwise frames are drawn only when you touch it.
- **Sharpness:** the pixel ratio is capped at 2, so 3x phones do not draw more pixels than they can show.
- **Fallbacks:** if three.js fails to load, WebGL is unavailable, or the graphics context is lost, a short note appears instead of a blank screen.

## Built with

- [three.js](https://threejs.org/) r128 (MIT), loaded from cdnjs
- Plain HTML, CSS and JavaScript; no build step

## Acknowledgments

See [CREDITS.md](CREDITS.md) for every outside source, with license and commit.

## License

No license file is in this repo yet.
