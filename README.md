# Pattern Cut v0.7.0 Beta

**MiAl · Panel perforation for OrcaSlicer** · [한국어](README_KO.md)

Apply a repeating pattern or a custom image to a flat or upright panel. Choose the whole panel or a selected area. Pattern Cut changes the slices and leaves the source model file intact.

**Requirements**  
Use an OrcaSlicer build with Python plugin support. The script declares Python 3.12+ and NumPy 1.26+.

## Installation and updates

1. Before updating, export your settings as JSON.
2. Extract the ZIP. In OrcaSlicer, go to **File → Plugins**, click the arrow beside **Browse plugins** and choose **Install local plugin**.
3. Select only `pattern_cut.py` and check **Activate**. Keep the filename unchanged and avoid duplicate installations.
4. Confirm v0.7.0 in settings. The configuration format is unchanged from v0.6.5.2 (schema 5).

## Quick start

1. Give each object a unique name. In section 01, select the target for your pattern.
2. Check the cutting direction in section 02. Automatic direction is calculated per object. Select an entry face manually to limit cut depth.
3. Choose the area, margins, pattern and tile size. Each layout cell represents one tile.
4. Save and slice again. Check holes, remaining thickness, narrow sections and layer connections in the sliced preview before printing.

## Changes in v0.7.0

- Import rejects multi-object settings that include partial cuts, exclusions, shape cuts or area arrays. Existing edits are preserved.
- Import checks preview dimensions, the saved single-object area and custom image thresholds.
- Click the preview prompt to select a target. No sample panel appears before selection.
- The cutting engine and built-in patterns are unchanged from v0.6.5.2.

## Working with models

- A pattern shared by multiple objects covers their entire areas. Add separate patterns for different objects. For multiple patterns on one face, use partial areas for all of them.
- Separate linked instances into independent objects and give each a distinct name.
- Irregular models use projected outlines. Patterns cannot wrap around curved surfaces.
- The layout shows tile placement. Use the sliced preview to check hole count and cut depth.

## Preview dimensions

- **Linked** — Dimensions follow the model and cutting direction. Reopen settings after resizing the model.
- **Manual** — Example dimensions affect only the preview.
- **Unavailable** — Check the example dimensions against the actual model if automatic sizing fails.
- **Direction unresolved** — If two or more sides tie for shortest, select the entry face in section 02.

## Verification

- **Recommended version** — OrcaSlicer 2.5.2
- **Tested on Windows 11** — Installation, slicing and a physical print were completed successfully.
- Compatibility with later OrcaSlicer versions has not been verified.

## Feedback and contributions

Report issues through the project's GitHub Issues. Include your operating system, OrcaSlicer version, reproduction steps, and expected and actual results. A shareable example and sliced preview help. For pull requests, explain the change and how you tested it.

## License and branding

© 2026 MiAl · [AGPL-3.0-only](LICENSE). Provided without warranty. When distributing a modified version, identify it as modified and date the changes. Do not use the MiAl or Pattern Cut names or icon to imply official distribution or endorsement.
