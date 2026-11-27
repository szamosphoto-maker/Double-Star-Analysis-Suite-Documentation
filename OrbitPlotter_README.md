# OrbitPlotter

## Overview

`orbit_plotter.py` is an offline command-line visualization utility for the OCDSS workflow. It reconstructs apparent visual double-star orbits from published orbital elements included in USNO/WDS Data Request text files and overlays the corresponding historical astrometric measurements. It produces a separate figure for every recognized orbital solution, including multiple published solutions for the same pair.

No numerical version is declared in the source code.

## Main features

- Automatic extraction of orbital elements and historical measurements from a WDS Data Request file.
- Component-specific matching of orbital solutions and measurements.
- Keplerian orbit projection onto the plane of the sky.
- Separate highlighting of SZM measurements.
- Non-interactive JPEG export using the Matplotlib Agg backend.
- No separate ORB6 catalogue, internet connection or IsoTool stellar files required.

## Requirements

Python 3.10 or later is recommended for the source's type annotations. No exact dependency versions are specified.

```bash
pip install numpy matplotlib
```

All other imports belong to the Python standard library. The required external data are the USNO/WDS Data Request TXT files containing orbital elements.

## Configuration and usage

Run from the intended working directory:

```bash
python orbit_plotter.py
python orbit_plotter.py --input "output/wds16147+3352.txt"
python orbit_plotter.py --input "output/wds16147+3352.txt" --output "plots"
```

| Argument | Function |
|---|---|
| `--input` | Explicit path to a WDS Data Request text file. |
| `--output` | Destination directory; defaults to `output`, relative to the current working directory. |

Without `--input`, exactly one `wds*.txt` file must exist in the selected output directory. Zero or multiple matches cause an argument error. To process several input files, invoke the script separately for each file. The output directory is created if needed after valid orbital solutions are found. There are no interactive prompts.

## Input data

The file is read as UTF-8 with optional BOM; invalid characters are replaced. The WDS identifier is extracted from the first 500 characters (`WDS HHMMm±DDMM`) or the filename (`wdsHHMMm±DDMM`); otherwise `unknown` is used.

### Orbital elements

The parser reads the `ORBITAL ELEMENTS:` section up to `ORBITAL EPHEMERIDES:` (or end of file). Each accepted row contains the following fields in order:

| Field | Meaning |
|---|---|
| Name | Discoverer and component designation |
| P, unit | Orbital period; parser accepts `y` (years) or `m` (minutes, as interpreted by the code) |
| a, unit | Angular semimajor axis; `a` (arcsec) or `m` (milliarcsec) |
| i | Inclination, degrees |
| Ω | Longitude of ascending node, degrees |
| T, unit | Periastron epoch; `y`, `d` (JD − 2400000), or `m` (MJD), as interpreted by the code |
| e | Eccentricity |
| ω | Argument of periastron, degrees |
| Grade | Integer published orbit grade |
| Reference | Single-token orbital reference code |

The parser is regular-expression based. Unmatched rows are silently skipped. If no orbital solution is recognized, execution terminates. The ephemerides and linear elements are not plotted.

### Historical measurements

The `MEASURES:` section is read up to `ORBITAL ELEMENTS:`. Component headings are recognized from the designation, two four-digit epochs (1700–2099) and observation count. Measurements use fixed-width Python slices (zero-based, end-exclusive):

| Field | Slice | Unit |
|---|---|---|
| Epoch | `[7:17]` | Decimal year |
| Position angle | `[19:27]` | Degrees |
| Separation | `[35:44]` | Arcsec |

Numeric qualifiers such as `:107.6` and `q  3.9` are tolerated by extracting the first number. Blank fields and `.` are treated as missing. Rows shorter than 44 characters, incomplete measurements, epochs outside 1700–2100 and non-positive separations are skipped. Position angles are reduced modulo 360°. A case-sensitive standalone `SZM` token anywhere in a measurement row marks a local measurement.

Orbit and measurement designations are matched by removing punctuation and whitespace and ignoring case. Component letters remain part of the match key. There is no automatic blank-component/AB equivalence or coordinate-based cross-identification.

## Processing and methodology

### Apparent orbit

The angular semimajor axis is converted from mas to arcsec when necessary. For each of 1,500 eccentric-anomaly samples E spanning 0 to 2π, the code computes:

- True anomaly: ν = 2 atan2(√(1+e) sin(E/2), √(1−e) cos(E/2)).
- Radius: r = a(1−e cos E).
- Argument of latitude: φ = ω + ν.
- East offset: X = r[sin Ω cos φ + cos Ω sin φ cos i].
- North offset: Y = r[cos Ω cos φ − sin Ω sin φ cos i].

Angles are converted to radians internally. Ω follows the north-through-east position-angle convention. The resulting curve is the full projected apparent orbit, not an orbit fitted to the supplied measurements.

### Measurement overlay

Observed relative positions are calculated as X = ρ sin θ and Y = ρ cos θ. The horizontal axis is inverted so east appears left and north appears up. Both axes have equal angular scale.

### Epoch-dependent positions (implemented helper, not used by the plotting workflow)

`Orbit.mean_anomaly()` computes M = 2π frac((t−T)/P) with compatible time units. For year-based epochs, minute periods are converted using 365.25 days per year. For day-based epochs, decimal years are converted to UTC calendar dates and then MJD; a `d` epoch is shifted by −0.5 day. The helper also contains conversion factors for hours, days and centuries, although the active orbit parser does not accept those period codes.

`positions_at_years()` solves Kepler's equation E−e sin E=M by Newton iteration (up to 100 iterations, maximum correction below 10⁻¹² rad; initial E=M for e<0.8, otherwise π) and projects the result with the same equations. Neither helper is called by `plot_one()` or `main()`. Thus the current exported figures contain no epoch-specific predicted positions, residuals or goodness-of-fit calculations.

## Output data

One JPEG is saved per recognized orbital solution:

```text
orbit_<WDS_ID>_<designation>_<reference>.jpg
```

Designation and reference fragments are sanitized for filenames. Figures are 8 × 8 inches at 250 dpi, with tight layout.

| Graphic element | Meaning |
|---|---|
| Black curve | Calculated apparent orbit |
| Red star at origin | Primary component |
| Viridis-coloured points | Non-SZM measurements, coloured by observation epoch |
| Crimson crosses | SZM measurements |

The title identifies the pair, WDS ID, published orbit reference and grade. An annotation lists period, semimajor axis and eccentricity in their original units. The plot includes a legend but no epoch colour bar. If no matching historical measurements exist, the orbit is still plotted with an explanatory annotation. Console output reports the number of orbital solutions and matching measurements for each figure. Existing files of the same name are overwritten.

## Limitations

- Only the specific WDS text layout and orbital-row syntax implemented by the parser are supported. Other unit codes or numeric formats may be skipped. The period/epoch unit interpretations above describe the code, not independently verified catalogue conventions.
- The projection assumes a valid elliptic orbit; there is no explicit validation of eccentricity, positive period or positive semimajor axis.
- The published orbital elements and grades are reproduced, not recalculated or assessed. All recognized grades are plotted.
- No orbital fitting, uncertainty propagation, residual analysis, measurement weighting, outlier rejection or dynamical binding assessment is performed.
- Historical measurements are not deduplicated. Matching relies on normalized designation strings, not Gaia IDs.
- Multiple solutions with identical WDS ID, designation and reference can overwrite one another.
- The default file search does not explicitly exclude BinaryTool fulldata files if their names match `wds*.txt`.
- Time conversions in the unused prediction helper are approximate calendar-based conversions, not a precision astronomical timescale implementation.

## Integration

OrbitPlotter is an independent optional visualization utility for OCDSS. It complements `plotter.py` (historical relative-position plots without a published orbital curve) and HisTool (historical dynamical analysis). It is not a replacement for either numerical analysis or orbit determination. Its only scientific input is the WDS Data Request file; it does not depend on PhotoAnalyzer, IsoTool or BinaryTool outputs.

Retain the script for systems with published orbital solutions and retain the original USNO/WDS Data Request files for reproducible figures.
