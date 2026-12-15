<h1 align="center">Autodesk Alias Concept 2026 - Class-A Surface Modeling and Sketching on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-2563eb?style=flat&labelColor=161b22" alt="Release v1.0"></p>

<p align="center"><i>Autodesk Alias Concept 2026 - NURBS surfacing, subdivision modeling, curvature analysis, Class-A workflow</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Autodesk Alias Concept 2026 on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Download Button</h2>

<p align="center">
  <a href="https://haticenikitin.github.io/autodesk-alias-concept-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a curvature comb overlay to the Align and Continuity tools so surface transitions can be judged without switching to the diagnostic panels.
* Fixed a crash in the Skin and Draft tools when editing closed NURBS profiles with more than 200 control points.
* Improved viewport shading refresh by up to 40 percent on large subdivision sets during orbit and pan.
* Removed the deprecated DXF 2000 exporter; DXF 2010 is now the only DXF option in the Save As dialog.
* Updated the IGES translator to handle trimmed surfaces written by IGES 5.3 exporters with nonstandard parameter ranges.

## Recent releases

| Version | Date | Highlights |
|---|---|---|
| 2026.2 | 2025-11-18 | Curvature comb overlay, viewport refresh speedup, DXF 2000 exporter removed |
| 2026.1 | 2025-09-30 | SubD edge crease weights, IGES 5.3 fixes, skin collapse bug fixed |
| 2026.0.2 | 2025-08-12 | Draft tool memory fix, STEP import tolerance regression resolved |
| 2026.0.1 | 2025-07-24 | Hotfix for layer state restore, undo stack leak patched |
| 2026.0 | 2025-06-18 | Initial 2026 release, new multi-surface offset, updated curvature plots |

## Core features

* Build and edit Class-A surfaces with NURBS, including Blend, Square, and Surface Fillet tools.
* Switch between subdivision and NURBS representation on the same object without rebuilding topology.
* Evaluate surface quality with curvature combs, porcupine plots, and zebra stripe analysis.
* Trace and refine 2D curves in the sketching tools, then project them onto 3D surfaces.
* Exchange geometry through IGES, STEP, DXF 2010, and native Wire and IGES neutral files.
* Trim, split, and offset surfaces while preserving continuity where the operation allows it.
* Organize large assemblies with layer states, reference planes, and bookmarked views.
* Run batch operations on curve and surface checks through the built-in scripting console.

## Migration from previous versions

Version 2026 changes the DXF exporter to DXF 2010 only, so drawings that relied on the DXF 2000 output will need to be re-exported. Preference files moved from the user profile location used in 2025 to the current Autodesk Alias preferences folder, and the old layer state files are no longer read automatically. Subdivision objects saved in 2025 open with crease weights preserved, but the legacy subdivision crease value is remapped to the new weighted scale.

Before upgrading, export your 2025 preferences through Preferences > Export Settings and copy any custom layer states to a separate folder. On Windows, run the 2026 installer over the existing installation, then use Preferences > Import Settings to load the exported file and confirm that your layer states, scripting paths, and display presets carry over. Keep the 2025 installation until you have verified the import, since uninstalling 2025 removes the old preference folder.

## FAQ
​
### Can I open surfaces modeled in an earlier Alias release?

Yes. Native Wire files and neutral formats from 2025 and earlier open directly, with subdivision crease values remapped to the weighted scale introduced in 2026.
​
### Does the subdivision to NURBS conversion preserve my edge creases?

It does. Crease weights are carried through the conversion and remain editable on the resulting NURBS patch boundaries.

### What happens to DXF drawings I exported previously?

Existing DXF 2000 files are untouched on disk, but they can no longer be written from 2026. Re-export them as DXF 2010 from the Save As dialog.

### Can I run multiple Alias versions side by side?

Version 2026 installs into its own program folder, so it can coexist with 2025. Only the preferences location is shared, and the import step decides which settings the new version reads.

## Notes

Autodesk and Alias are trademarks of Autodesk, Inc. Windows is a trademark of Microsoft Corporation. Autodesk Alias Concept 2026 is a commercial product distributed by Autodesk; this page describes release history and upgrade guidance only.

<!-- m:371f26199a -->
