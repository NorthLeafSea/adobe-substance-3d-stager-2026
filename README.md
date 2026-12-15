<h1 align="center">Adobe Substance 3D Stager 2026 - Scene Composition and Render Studio on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-1668b0?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><i>Adobe Substance 3D Stager 2026 - scene composition, path-traced lighting, product render, 3D staging</i></p>

<p align="center"><img src="./assets/cover.png" alt="Adobe Substance 3D Stager 2026 on Windows, reference page banner" width="100%"></p>

<h2 align="center">Open Install Guide</h2>
​
<p align="center">
  <a href="https://northleafsea.github.io/adobe-substance-3d-stager-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added live camera-framing guides to the viewport so a layout can be checked against a target aspect ratio before a path-trace starts.
* Improved path-trace denoising speed on scenes with more than 40 light sources, cutting interactive refresh times by roughly a third on mid-range GPUs.
* Fixed a crash when re-importing an FBX file whose embedded texture paths pointed to a network share that was no longer reachable.
* Added USDZ export presets for Quick Look previews, including material and camera metadata, to the File > Export menu.
* Removed the legacy ray-trace preview mode from the Render dialog; path-traced preview now handles all interactive rendering.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3 | 2026-02-18 | Camera framing guides, faster denoise, FBX re-import fix |
| 2026.2 | 2026-01-14 | USDZ export presets, light list filtering, SSAO tuning |
| 2026.1.2 | 2025-12-09 | Material slot drag fix, viewport color management |
| 2026.1.1 | 2025-11-20 | Startup crash on hybrid GPUs, texture cache cleanup |
| 2026.1 | 2025-11-04 | New layout workspace, path-tracer update, SBSAR 2.6 |

## Core features

* Compose scenes on a layout workspace that places models, materials, and lights without leaving the viewport.
* Preview lighting live with a path tracer that updates as cameras, environment maps, and emissive surfaces change.
* Import OBJ, FBX, GLB, and USD assets and keep their material assignments on placement.
* Apply Substance materials and SBSAR files directly to surfaces, with adjustable tiling and projection.
* Set up multi-camera scenes and switch active cameras without rebuilding the render.
* Export stills as PNG, JPEG, PSD, and EXR, with optional alpha and per-camera output.
* Arrange props with snapping, alignment guides, and grouped transforms for product layouts.
* Manage lights from a single list with per-light intensity, color temperature, and visibility toggles.

## Migration from previous versions

Scenes saved in Stager 2025 open in 2026 with their geometry, materials, and cameras intact, but the legacy ray-trace preview setting is dropped because that mode no longer exists. Custom render presets stored in the old preferences file are not carried over automatically, and the workspace layout has been rebuilt around the new layout panel, so panel positions reset on first launch. SBSAR packages compiled for older versions should be re-exported from Substance Designer if they use nodes added after 2.6.

Before upgrading on Windows, open Edit > Preferences > Save and export your render presets to a folder outside `%APPDATA%\Adobe\Stager`, then copy your custom material library from `Documents\Adobe\Stager\Materials`. Install the 2026 build, start it once to create the new preferences folder, and re-import the exported presets from the Render dialog. Old scenes can then be opened and re-saved in the new format; keep the originals until you have confirmed the output.
​
## FAQ
​
### Can Stager 2026 open scenes created in Stager 2025?

Yes. Scene files from 2025 load with geometry, materials, and camera setup preserved. The file is upgraded to the 2026 format when you save it, so keep a copy of the original if you still need it in the older version.

### Which file formats does the path tracer render to?

Renders export as PNG, JPEG, PSD, and EXR. EXR output keeps linear color data and can include alpha, which is useful when the render will be composited in another tool.

### Does the layout workspace support multiple cameras in one scene?

Yes. You can add several cameras to a scene, switch the active one from the camera list, and queue renders for each. Per-camera output settings are kept with the scene.

### Where are custom materials stored on Windows?

User materials live in `Documents\Adobe\Stager\Materials`. Back up that folder before a major upgrade so custom Substance materials can be restored afterward.

## Notes

Adobe Substance 3D Stager is a trademark of Adobe Inc. This page is an independent release-notes summary and is not affiliated with or endorsed by Adobe. Feature availability and version numbering are set by Adobe and may differ between subscription plans and regional builds.

<!-- m:b3204821e2 -->
