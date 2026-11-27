# FullHRD

## 1. Overview

FullHRD (`fullhrd.py`) is an OCDSS visualization utility that plots the stellar components of all BinaryTool pair reports in a selected directory on a fixed Gaia Hertzsprung–Russell diagram (HRD) background. It uses observed Gaia BP−RP colour and absolute G magnitude from IsoTool stellar files, matched by Gaia DR3 source ID.

The script is a local, non-interactive plotting utility. It does not retrieve catalogue data, fit isochrones, determine cluster membership or perform dynamical calculations.

## 2. Main Features

- Automatic discovery of all BinaryTool `*_fulldata.txt` reports in the input directory.
- Matching of components to IsoTool stellar TXT files by Gaia DR3 source ID.
- Component-specific colours for single and multiple-star systems.
- Duplicate suppression for repeated occurrences of the same source ID with the same component label.
- Individual omission of components with missing identification or CMD data.
- Combined HRD export as a 300 dpi JPEG image.

## 3. Requirements

- Python 3.10 or later (3.11 is suitable for the OCDSS environment).
- Matplotlib; install with `python -m pip install matplotlib`.
- Standard-library modules: `re`, `pathlib`, `typing`.
- BinaryTool pair reports and corresponding IsoTool stellar TXT files.
- The original calibrated HRD background image `gaia_hrd_background.png`.

No network connection, Gaia query, FITS file, Excel workbook, WDS catalogue or local isochrone table is required at runtime. IsoTool and BinaryTool are upstream data producers, not imported dependencies.

### Configuration

Edit the user settings at the beginning of `fullhrd.py` if necessary.

| Setting | Default | Purpose |
|---|---|---|
| `INPUT_DIR` | `D:/Astro/Isotool/output` | Directory containing pair and stellar TXT files |
| `BACKGROUND_PATH` | `D:/Astro/Isotool/assets/gaia_hrd_background.png` | Required fixed HRD background |
| `OUTPUT_PATH` | `INPUT_DIR / "HRD_all_components.jpg"` | Output image |
| `COMPONENT_COLORS` | A–L and `?` | Component colour mapping |

## 4. Input Data

### BinaryTool pair reports

All files matching `*_fulldata.txt` directly inside `INPUT_DIR` are read in sorted filename order. Subdirectories are not searched. The reports use `Key: value` lines, split at the first colon. The relevant keys are:

| Key | Purpose |
|---|---|
| `Discoverer` | Identification in diagnostic messages (defaults to `--`) |
| `Components` | Pair component labels |
| `Gaia DR3 Source_ID A` | First component source ID |
| `Gaia DR3 Source_ID B` | Second component source ID |

### IsoTool stellar files

All other `*.txt` files in the same directory are considered for the stellar index. The first line containing `Source_ID` and a sequence of at least ten digits provides the index key. Source IDs remain strings, avoiding numeric conversion.

The stellar files must contain tab-separated records with at least three fields: data group, parameter name and value. The second and third fields supply the parameter and numeric value; the data group and uncertainty fields are not used.

Accepted colour names: `BP–RP (obs)`, `BP-RP (obs)`, `BP–RP (observed)`, `BP-RP (observed)`.

Accepted absolute magnitude names: `M_G (obs)`, `M_G (observed)`.

Both values must be present for a component to be plotted. The corrected `BP-RP0` and `M_G0` fields are not used.

## 5. Usage

Place the required pair and stellar files in the configured input directory and the background PNG in the configured assets directory. Run:

```bash
python fullhrd.py
```

Alternatively, accept the optional FullHRD launch prompt at the end of BinaryTool processing. FullHRD processes the entire input directory, not just the workbook most recently processed by BinaryTool. To plot a restricted sample, prepare a directory containing only the desired pair reports and associated stellar files and adjust `INPUT_DIR`.

## 6. Processing and Methodology

1. Check that the input directory and background image exist.
2. Index stellar TXT files by source ID.
3. Read pair reports and extract both component IDs and labels.
4. Resolve each component to its stellar file and read observed CMD coordinates.
5. Skip missing data and repeated `(component label, source ID)` combinations.
6. Group accepted points by component label, transform them into background-image pixel coordinates and draw the combined diagram.
7. Save the image and close the Matplotlib figure.

### Component assignment

The `Components` field is converted to uppercase. The first two alphabetic characters define the respective labels (`AB` → A/B, `BC` → B/C, `AC` → A/C). Blank or missing labels, `--`, `—`, `NONE` and `N/A` default to A/B. One letter yields that letter and `?`; no letters yields A/B.

| Component | Colour | Component | Colour |
|---|---|---|---|
| A | Blue | G | Magenta |
| B | Red | H | Brown |
| C | Green | I | Gold |
| D | Orange | J | Olive |
| E | Purple | K | Pink |
| F | Cyan | L | Teal |
| ? | Gray | Other | Gray |

### CMD-to-pixel transformation

The background is an existing raster image, not a numerically generated HRD. The hard-coded linear calibration is:

```text
x = 95 + (BP-RP + 0.714) × 95.5
y = 955 + (M_G - 16.46) × 43.00
```

The image reference point is `(95, 955)` at BP−RP = −0.714 mag and M_G = 16.46 mag. The horizontal and vertical scales are 95.5 and 43.00 pixels per magnitude, respectively. Pixel y increases downward; brighter absolute magnitudes therefore appear higher on the image.

Markers are circular, size 5 points, with black edges of width 0.6 points. The plotting axes are hidden and limits follow the background image dimensions. A legend includes the configured labels present in the sample, positioned at the centre right (anchor 0.85, 0.65; font size 5).

## 7. Output Data

| File | Content |
|---|---|
| `HRD_all_components.jpg` | Combined colour-coded HRD, JPEG, 300 dpi, tight bounding box, zero padding |

The output is overwritten when the script is run again. No CSV, numerical summary or separate per-system diagram is generated. The image is saved without opening an interactive plot window. Console messages identify missing IDs, missing stellar files, missing CMD values and the saved image path.

## 8. Validation, Error Handling and Limitations

- Missing input directory, missing background PNG or no plottable data terminates execution with an explanatory message.
- Missing IDs, unmatched stellar files and absent or non-numeric CMD values cause individual components to be skipped; the other component can still be plotted.
- Unreadable stellar files are skipped during indexing. Other file read/write errors are not comprehensively handled.
- Duplicate suppression is by label AND source ID, not source ID alone. A star appearing under different labels can be plotted multiple times. Multiple stellar files with the same ID overwrite the index entry according to directory iteration order.
- Complex hierarchical labels such as `Aa,Ab` are not preserved: the uppercase first-two-letter rule reduces this example to A/A.
- Labels outside A–L and `?` use gray markers but do not receive legend entries unless added to `COMPONENT_COLORS`.
- The fixed pixel calibration is specific to the original background PNG; replacing, cropping or rescaling the background requires recalibration. The source and provenance of that image are not specified in the script.
- No explicit finite-value or CMD-range validation, uncertainty bars, RUWE filtering, pair-status filtering or membership filtering is performed. Out-of-image points can be clipped.
- Observed absolute magnitude and colour are used without extinction correction. This is a descriptive CMD visualization, not an intrinsic stellar-parameter or evolutionary fit.

## 9. Integration

```text
IsoTool ───── stellar TXT files ──┐
                                 ├─ FullHRD → HRD_all_components.jpg
BinaryTool ── *_fulldata.txt ─────┘
```

FullHRD is an optional visualization stage in OCDSS. It is not required for PhotoAnalyzer, IsoTool or BinaryTool calculations. Retain the script together with its background PNG if combined component HRDs are needed.

## 10. Version

No explicit version number is declared in the inspected source file. This documentation describes the supplied `fullhrd.py` implementation.
