<p align="center">
  <img src="assets/icon.png" width="112" height="112" alt="Pattern Cut">
</p>
<h1 align="center">Pattern Cut</h1>
<p align="center">by <strong>MiAl</strong> · <strong>English</strong> · <a href="README_KO.md">한국어</a> · <a href="CHANGELOG.md">Changelog</a></p>
<p align="center">Perforate flat or upright panels in OrcaSlicer while keeping your original model intact.</p>
<p align="center">
  <img src="https://img.shields.io/badge/version-v0.7.0%20Beta-137B69" alt="v0.7.0 Beta">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0--only-24282D" alt="AGPL-3.0-only"></a>
</p>
<p align="center">
  <a href="https://cloud.orcaslicer.com/p/5cc8733eae96"><img src="https://img.shields.io/badge/Subscribe%20on%20Orca%20Cloud-137B69?style=for-the-badge" alt="Subscribe on Orca Cloud"></a>
  <a href="https://github.com/MiAl0000/Pattern-Cut/issues/new"><img src="https://img.shields.io/badge/Report%20an%20issue-343B42?style=for-the-badge" alt="Report an issue"></a>
</p>

## Choose a pattern and where to cut

| Task | How to do it |
| --- | --- |
| Repeat a pattern | Choose a preset or load an image, then set tile size and rotation. |
| Keep a solid border | Set edge margins or limit the pattern to a selected area. |
| Leave material on the back | Select the entry face and specify a cut depth. |
| Work with several panels | Use a shared pattern for whole panels or add a separate pattern per object. |

**Recommended** · OrcaSlicer 2.5.2 with Python plugin support. The plugin requires Python 3.12+ and NumPy 1.26+.

## Installation and updates

If you already use Pattern Cut, export your settings as JSON first. When switching to Orca Cloud, disable the local copy to avoid running the plugin twice.

### Orca Cloud (recommended for Windows)

1. Open [Pattern Cut on Orca Cloud](https://cloud.orcaslicer.com/p/5cc8733eae96), sign in and select **Subscribe**.
2. Sign in to OrcaSlicer with the same account and open **File → Plugins**.
3. If Pattern Cut is missing, click **Refresh**. Check **Activate** next to Pattern Cut.

### Manual installation

1. [Download the v0.7.0 Beta ZIP](https://github.com/MiAl0000/Pattern-Cut/archive/431743c833e444422d28b71c13d57732a0ab72b0.zip), extract it and open the folder inside.
2. In OrcaSlicer, open **File → Plugins**, click the arrow beside **Browse plugins** and choose **Install local plugin**.
3. Select only `pattern_cut.py` and check **Activate**. Keep the filename unchanged.
4. Confirm v0.7.0 in settings. The configuration format is unchanged from v0.6.5.2 (schema 5).

## Quick start

1. Give each object a unique name. In section 01, select the target for your pattern.
2. Check the cutting direction in section 02. Automatic direction is calculated per object. Select an entry face manually to limit cut depth.
3. Choose the area, margins, pattern and tile size. Each layout cell represents one tile.
4. Save and slice again. Check holes, remaining thickness, narrow sections and layer connections in the sliced preview before printing.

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

## Changes in v0.7.0

- Import rejects multi-object settings that include partial cuts, exclusions, shape cuts or area arrays. Existing edits are preserved.
- Import checks preview dimensions, the saved single-object area and custom image thresholds.
- Click the preview prompt to select a target. No sample panel appears before selection.
- The cutting engine and built-in patterns are unchanged from v0.6.5.2.

## Feedback and contributions

Report issues through [GitHub Issues](https://github.com/MiAl0000/Pattern-Cut/issues). Include your operating system, OrcaSlicer version, reproduction steps, and expected and actual results. A shareable example and sliced preview help. For pull requests, explain the change and how you tested it.

## License and branding

© 2026 MiAl · [AGPL-3.0-only](LICENSE). Provided without warranty. When distributing a modified version, identify it as modified and date the changes. Do not use the MiAl or Pattern Cut names or icon to imply official distribution or endorsement.
