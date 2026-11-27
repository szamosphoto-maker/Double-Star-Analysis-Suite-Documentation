# Plotter

Historical relative astrometry visualization for the OCDSS workflow.

## Overview

`plotter.py` creates separate relative-position diagrams for every measurable component pair in local USNO/WDS historical measurement files. It displays historical observations together with manually included SZM and Gaia DR3 measurements, enabling visual inspection of relative motion over time. It is a visualization utility, not a dynamical analysis or orbit-fitting program.

## Main features

- Automatic batch processing of local USNO/WDS text files.
- Recognition of multiple component-pair blocks within a single file.
- Fixed-width extraction of observation epoch, position angle, separation and observation note.
- Conversion of polar astrometry into Cartesian relative positions.
- Epoch-dependent colour coding of historical observations and distinct markers for SZM and Gaia measurements.
- Automatic generation of publication-resolution JPEG diagrams.
- Optional interactive display of each plot.

## Requirements

Use Python 3.10 or later (recommended; no exact runtime or package versions are declared in the source). External packages:

```bash
python -m pip install numpy matplotlib
```

Standard-library imports include `pathlib`, `re`, `typing` and `os` (the latter is unused). No internet connection, catalogue query, background image, Excel workbook or stellar parameter file is required.

## Configuration

Edit the `USER SETTINGS` section of `plotter.py` to adapt the paths or display behaviour:

| Setting | Default | Purpose |
|---|---|---|
| `INPUT_DIR` | `D:\Astro\Isotool\output` | Directory containing historical measurement files |
| `OUTPUT_DIR` | `D:\Astro\Isotool\output` | Destination for diagrams |
| `USNO_FILE_PATTERN` | `wds*.txt` | Input filename pattern |
| `SHOW_PLOTS` | `False` | Save without displaying; set to `True` to display each figure |

## Input data

The program expects local historical measurement TXT files in the USNO/WDS fixed-width format. It scans the input directory non-recursively, sorts matching paths and excludes filenames containing `_fulldata` (case-insensitive). UTF-8 is attempted first, with Latin-1 as a fallback for decoding errors.

Only data between the `MEASURES:` and `REFERENCES:` section markers are processed. A component-summary row must start without indentation and contain a designation, two four-digit epochs (optionally with decimal fractions), and an integer observation count. For example:

```text
ES  393AB    1900 2015   19 297 297 ...
```

The designation is normalized to `ES 393 AB` by collapsing whitespace and separating a trailing one- to four-letter uppercase component code from the discoverer number. Repeated normalized headings are accumulated into the same block within a file.

Historical measurement fields are extracted using these exact Python slices (zero-based, end exclusive):

| Field | Slice | Units / interpretation |
|---|---|---|
| Epoch | `line[7:16]` | Decimal year |
| Position angle | `line[19:26]` | Degrees |
| Separation | `line[35:43]` | Arcseconds |
| Note | `line[101:110]` | Optional observation identifier |

Epoch, PA and separation must be present and convertible to floating-point numbers. Missing or nonnumeric rows are skipped without terminating the current component block. Rows before the first recognized component header and empty blocks are ignored. The note may be blank.

SZM and Gaia measurements must already be present in these input blocks with the same fixed-width layout and appropriate note field. Plotter does not import them from other files or retrieve them online.

## Usage

1. Place the USNO/WDS measurement files in `INPUT_DIR`.
2. Adjust the settings if needed.
3. Run:

```bash
python plotter.py
```

All matching files and nonempty component blocks are processed automatically, without interactive pair selection. The console lists the detected files, component names, measurement counts and saved output paths. The final message reports the total number of plots saved and component blocks detected. If no input files or usable blocks are found, the program prints a diagnostic message.

## Processing and methodology

### Relative Cartesian coordinates

For each observation with position angle θ and angular separation ρ, the program computes:

$$x=-\rho\sin\theta,\qquad y=\rho\cos\theta$$

The angle is converted from degrees to radians before evaluating the trigonometric functions. Both output coordinates are in arcseconds. The reference component is implicitly at (0, 0), with north toward positive Y and east toward negative X (left). The reference component itself is not plotted as a separate marker.

### Observation classification and visual encoding

The observation note is converted to uppercase and classified by substring matching, in the following priority order:

| Observation | Condition | Marker |
|---|---|---|
| Special SZM epoch | Note contains `SZM` and `abs(epoch - 2023.413) < 0.01` | Green triangle, size 100 |
| Other SZM | Note contains `SZM` | Red cross, size 100 |
| Gaia | Note contains `GAIA` or `DR3`, and not `SZM` | Gold circle, size 50 |
| Historical | All remaining observations | Circle, size 40, black edge |

The special epoch is hard-coded. SZM and Gaia points are drawn above the historical points and receive legend labels with epochs rounded to three decimal places. Identical legend labels are suppressed, but the observations themselves are not deduplicated.

Historical points use the reversed `plasma_r` colour map, with colour determined by observation epoch. Each diagram has its own historical epoch colour scale and a colour bar labelled `Historical Observation Year`. Special observations are excluded from this scale. If all observations are special points, the colour-bar axis is hidden.

### Plot layout

Each component block produces a 7 × 6 inch Matplotlib figure. A two-column GridSpec (width ratio 1:0.05) reserves space for the relative-position plot and epoch colour bar. Both coordinate axes use equal spatial scaling, major and minor ticks, and no grid. Axis labels are `Relative X (RA, arcsec)` and `Relative Y (Dec, arcsec)`. The component designation appears in the title; a legend is included when special observations exist.

## Output data

One JPEG file is generated per nonempty component block:

```text
<source_file_stem>_<component_designation>_plot.jpg
```

For example, `wds12345+6789.txt` with component `ES 393 AB` produces `wds12345+6789_ES393AB_plot.jpg`.

Filename fragments have whitespace removed and Windows-invalid characters replaced with underscores. The output directory is created automatically if necessary. Figures are saved at 300 dpi with tight bounding boxes, optionally displayed, and then closed. Existing files with the same generated name are overwritten. No numeric result table or fitted trajectory is exported.

## Limitations

- Input parsing is specific to the expected USNO/WDS fixed-width structure and section markers; other historical data layouts require conversion.
- Measurements are not sorted by epoch, weighted, deduplicated, or filtered for outliers. The program does not explicitly reject nonfinite numeric values, negative separations or unusual position angles.
- No uncertainty fields are extracted and no error bars are drawn.
- No correction for quadrant ambiguity, precession, perspective effects or catalogue epoch differences is applied.
- The diagram shows discrete observed positions only. It does not fit linear, curved or orbital trajectories, calculate relative velocities or test gravitational binding.
- Historical colour scales are local to each plot; identical colours in different plots do not necessarily represent identical epochs.
- The SZM epoch distinction and Gaia/SZM classification depend on hard-coded rules and the supplied note text; their provenance is not independently verified.
- Normalized filename collisions and repeated runs may overwrite previously generated diagrams.

## Integration with OCDSS

Plotter is an optional historical-astrometry visualization tool. BinaryTool can launch it after its own processing, but Plotter does not consume BinaryTool `*_fulldata.txt` files, IsoTool stellar files or PhotoAnalyzer measurement workbooks directly. The necessary historical USNO/WDS files must be supplied separately.

It is complementary to HisTool, which is intended for quantitative historical astrometry and dynamical investigation. Plotter provides a simple observational overview without performing such calculations itself.

## Version and documentation scope

No numerical version is declared in the supplied source. This document describes the inspected `plotter.py` implementation. It is based on static source inspection; no runtime validation is claimed.
