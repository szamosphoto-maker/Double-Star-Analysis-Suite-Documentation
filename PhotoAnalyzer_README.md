# PhotoAnalyzer

Automated relative astrometry of visual double and multiple stars for the **Open Cluster Double Star Survey (OCDSS)**.

## Overview

PhotoAnalyzer measures catalogue-selected stellar pairs on FITS image sequences with celestial WCS solutions. It determines position angle (PA), angular separation (ρ), magnitude difference (Δm), and observation epoch, combines measurements from multiple exposures, and produces IsoTool-compatible measurement workbooks. It supports both known Washington Double Star Catalog (WDS) pairs and externally selected Gaia DR3 candidate pairs.

This documentation describes the supplied `photoanalyzer(3).py` source snapshot. Its header identifies it as v1.7, whereas the startup banner reports v1.5; the active processing path, rather than either version label, is documented below.

## Requirements and configuration

Command-line Python application; the supplied configuration uses Windows paths. Recommended compatibility versions stated in the source:

|Package|Version|
|-|-|
|Python|3.11.9|
|NumPy|1.26.4|
|SciPy|1.12.0|
|Astropy|6.1.3|
|Photutils|1.13.0|
|openpyxl|3.1.5|
|astroquery|0.4.7 (optional ESA Gaia access only)|

Install the active third-party dependencies:

```bash
python -m pip install numpy==1.26.4 scipy==1.12.0 astropy==6.1.3 photutils==1.13.0 openpyxl==3.1.5
```

The header also lists pandas 2.2.3, but the supplied implementation does not import it. No GUI is required. Internet access is needed for WDS-mode Gaia identification, not for the image fitting itself.

Edit the constants near the beginning of the script when changing the working environment:

|Setting|Default|
|-|-|
|`OUTPUT\_DIR`|`D:\\Astro\\Isotool\\output`|
|`WDS\_FILE`|`D:\\Astro\\catalogs\\wdsweb\_summ2.txt`|
|`ENABLE\_ESA\_GAIA`|`False`|
|`MIN\_MEASURABLE\_SEPARATION\_ARCSEC`|1.0″|
|`WDS\_FIELD\_MARGIN`|1′|
|`GAIA\_MATCH\_RADIUS`|12″|
|`MIN\_CUTOUT\_HALF\_SIZE`|14 pixels|
|`MAX\_POSITION\_SHIFT\_PIX`|3 pixels per coordinate|
|`OUTLIER\_SIGMA`|4|
|`MIN\_VALID\_FRAMES`|3|
|`DIRECT\_COMPANION\_MAX\_ARCSEC`|10″|
|`DIRECT\_COMPANION\_MAX\_RATIO`|0.50|

## Input data and usage

Place the FITS files in `OUTPUT\_DIR` (not in subdirectories). Supported extensions are `.fit`, `.fits`, `.fts`, and `.new`. The primary HDU must contain usable image data and a celestial WCS. Singleton leading axes are removed; remaining three-dimensional data are median-combined along the first axis. Images without finite pixels or with unsupported dimensions are rejected. The program does not calibrate or plate-solve images.

Header usage:

* `DATE-OBS` (fallback `DATE`): exposure start in UTC; required for measurement timing.
* `EXPTIME`: exposure duration in seconds; defaults to zero if absent or unparsable.
* `OBJECT`, `TELESCOP` (fallback `INSTRUME`, then `UNKNOWN`), `FILTER`: series grouping. If `OBJECT` is absent, a trailing frame number is removed from the filename where recognized.

Files are sorted by filename and grouped by these keys, not by observing night. Keep different epochs or unrelated sequences in separate runs.

Run the script from a terminal:

```bash
python photoanalyzer.py
```

Use the actual script filename if different. The mode is selected automatically: any `.vo` file in the working directory activates Candidate mode; otherwise WDS mode runs. If several `.vo` files exist, the first in sorted order is selected. Keep only the intended candidate VOTable in the directory. Earlier interactive mode-selection functions are present but not called by `main()`.

### WDS mode

Requires the local fixed-width USNO WDS summary file `wdsweb\_summ2.txt`. The reader extracts WDS ID, discoverer designation, component designation, last PA and separation, catalogue magnitudes, and precise RA/Dec. Rows without usable coordinates, ID, PA or separation are skipped. The original component designation is preserved, including blank values.

Before any measurements, a field-specific working catalogue is generated for each series from its first FITS image. The WCS footprint is prefiltered by the centre-to-farthest-corner radius plus a 1′ margin, followed by a pixel-boundary check for both expected components. The secondary position is initially derived from the catalogue coordinate, PA and separation using a spherical offset. Only field-selected pairs enter subsequent measurement processing; separations below 1″ are excluded from fitting.

### Candidate mode

Requires a TOPCAT VOTable containing externally selected Gaia DR3 pairs, with coordinates in degrees and Gaia G magnitudes. Accepted column sets are:

|Component|Recommended|Legacy TOPCAT join|
|-|-|-|
|A|`source\_id\_A`, `ra\_A`, `dec\_A`, `g\_A`|`source\_id\_1`, `ra\_1`, `dec\_1`, `phot\_g\_mean\_mag\_1`|
|B|`source\_id\_B`, `ra\_B`, `dec\_B`, `g\_B`|`source\_id\_2`, `ra\_2`, `dec\_2`, `phot\_g\_mean\_mag\_2`|

Optional columns: `disc` / `discoverer` / `discoverer\_code`, `wds\_id` / `wds` / `wdsid`, and `separation` (arcsec). The first VOTable table is read, restoring TOPCAT FIELD names where possible. Although generic column-resolution helpers exist, the active reader accepts the two complete schemas above. IDs and coordinates must be usable; missing magnitudes are permitted. Self-pairs are rejected. PA and separation are recalculated from coordinates; a supplied separation differing by more than max(0.5″, 5% of calculated separation) triggers a warning.

Candidate consolidation:

1. Remove repeated and reciprocal pairs using unordered Gaia ID pairs; retain the first edge.
2. Build connected stellar networks using shared Gaia IDs. Store a coordinate and available G magnitude per source.
3. Group separate networks by their most frequent input WDS-format ID (or a coordinate-derived HHMMm±DDMM ID from the input primary, with deterministic tie-breaking).
4. Within each network, choose the brightest available G source as root (missing magnitudes sort last). Label direct neighbours by increasing separation, then traverse remaining connections in separation order. Independent networks in the same WDS group receive consecutive component labels, brightest-root network first.
5. Retain all original root-related edges. Retain a non-root edge only when its separation is ≤10″ and ≤0.5 times the separation between the root and the earlier-labelled endpoint. Log other edges as `wide\_branch`; do not generate new edges.
6. Remove unused component labels and renumber retained components. Assign `NEW1`, `NEW2`, etc. in sky-coordinate order and append `†` to each candidate WDS-format system ID. A group with only one retained pair has a blank component designation; groups with several retained pairs have explicit labels.

Each measurable candidate is checked against each frame's pixel boundaries. Gaia IDs are inherited directly from the input table, not re-queried. Candidate grouping is a geometric bookkeeping procedure, not a physical hierarchy or binding test. TOPCAT selection and removal of already known WDS pairs must be performed externally.

## Processing and methodology

### Source detection and component references

For each frame, estimate the background and noise by 3σ-clipped statistics. Run DAOStarFinder at 6 times the background noise with trial FWHM values of 2, 2.5, 3, 3.5, 4, 5 and 6 pixels. Choose the trial yielding the most detections; apply the sharpness interval (0.1, 1.5) if it retains sources. DAO centroids are initial estimates, not the final astrometry.

In WDS mode, build system-wide component reference coordinates on the first frame that passes image preparation. Parse normal two-letter and `Aa,Ab` designations; blank or unrecognized designations are treated as isolated pairs internally. Traverse catalogue PA/separation links, prioritizing A-related edges so that pairs such as BD use the actual B and D references rather than starting from A.

Where an A–B reference pair is 1″ to below 20″, attempt geometric registration using distinct local image maxima above 8 times the estimated noise, a common translation (up to 18 pixels initially), vector consistency and rejection of near-equal alternative solutions. Otherwise retain estimated WDS positions or nearby DAO detections. On every subsequent frame (including the first measurement frame), project the stored sky references through its WCS and refresh local peaks; AB registration allows up to 20 pixels of translation. Other components are searched within max(8 pixels, 2.5 × FWHM), at 6 times background noise. Ambiguous or overlapping peak assignments are rejected and predicted positions may be retained as fit seeds. Component references are not treated as independently confirmed identifications.

Candidate mode starts directly from its supplied coordinate geometry rather than using the WDS system-reference registration procedure.

### PSF fitting

**The active implementation uses a simultaneous two-component PSF at all separations.** The source contains separate single-star/wide-pair fitting routines and constants of 12″ and 60″, but the current processing loop does not call them.

Both stars are fitted with rotated elliptical two-dimensional Gaussian profiles sharing widths σx, σy and orientation θ, with independent centroids and amplitudes A1 and A2 and a constant background B:

```text
I(x,y) = B + Σ Ai exp\[-0.5 ((x′i/σx)² + (y′i/σy)²)]
```

Nearby DAO detections within max(5 pixels, 2.5 × FWHM) initialize the fit; if both point to the same detection (within 0.5 pixels), use the two expected positions instead. The cutout half-size is max(14 pixels, ceil(expected separation in pixels + 4 × FWHM)). The entire cutout must lie inside the image. SciPy bounded least squares minimizes noise-scaled residuals with `soft\_l1` loss, a maximum of 3000 evaluations, and position bounds of ±3 pixels from the fit seeds. The fitted component order is chosen to minimize displacement from the expected A/B geometry.

Convert fitted centroids to sky coordinates using each frame's WCS. PA is the spherical position angle from primary to secondary (north through east, 0–360°); ρ is their spherical angular separation in arcseconds. The shared Gaussian shape makes the integrated flux ratio equal to the amplitude ratio:

```text
Δm = |−2.5 log10(A2/A1)|
FWHM = 2.35482 × sqrt(|σx σy|)
RMS = sqrt(mean((image − model)²))
JD\_UTC = JD(exposure start + EXPTIME/2)
```

The magnitude difference is unsigned and refers to the image passband, not necessarily Gaia G. The time is the mid-exposure UTC Julian Date, not HJD or BJD.

### Quality control and aggregation

Reject failed fits, nonpositive or effectively negligible component amplitudes, nonfinite Δm or Δm >10 mag, fitted separation below 1″, and excessive geometric deviation from the current fit reference: |ΔPA| >30° (circular difference) or |Δρ| >max(3″, 0.3 × reference separation). A peak amplitude/noise ratio below 5 produces a console warning in the active joint fit, not automatic rejection. FWHM and fit RMS are diagnostics, not independent rejection thresholds.

A pair needs at least three successful frames before and after filtering. Compute circular PA residuals about the circular mean, then apply a joint finite-value and median/MAD mask to PA residuals, ρ and Δm. For each variable the threshold is 4 × 1.4826 × MAD from its median; if fewer than four finite samples or MAD is zero/invalid, retain finite values without that variable's clipping. JD must be finite.

Final PA and its scatter are the circular mean and circular standard deviation. Final ρ and Δm are arithmetic means; their uncertainties are population standard deviations (`ddof=0`). JD is the mean of retained exposure epochs. The errors describe between-frame scatter, not standard errors of the mean or propagated absolute calibration uncertainties. Mean fitted component RA/Dec are computed from the same retained frames for Gaia identification.

### Gaia DR3 identification (WDS mode)

Search each measured component independently with a 12″ cone around its mean measured position. Query `source\_id`, `ra`, `dec`, `pmra`, `pmdec`. Propagate Gaia J2016.0 positions to the mean observation epoch when both proper-motion components are available; otherwise use catalogue coordinates. Select the nearest propagated source from the first service yielding a usable match.

Service order:

1. ARI Heidelberg TAP (`gaiadr3.gaia\_source\_lite`): `https://gaia.ari.uni-heidelberg.de/tap/sync`
2. AIP Potsdam TAP (`gaiadr3.gaia\_source`): `https://gaia.aip.de/tap/sync`
3. ESA Gaia Archive (`gaiadr3.gaia\_source`, astroquery): disabled by default; optional fallback.

Partner TAP requests use ADQL, synchronous POST and VOTable responses, with a 20-second timeout. Each service is attempted once per component; exceptions or no usable match cause fallback. If all fail, the ID is blank. Gaia IDs are stored as decimal text to avoid Excel floating-point precision loss.

**Important:** there is no separate maximum post-propagation residual, magnitude-consistency test or unique-source constraint for the two component matches. Both components can receive the same Gaia ID. Such assignments must be checked before IsoTool/BinaryTool analysis; they do not prove that the image measurement is invalid. Missing or ambiguous identities can be investigated with StarDataTool.

## Output files

All files are written to `OUTPUT\_DIR`. UTF-8 CSV files include a BOM.

|File|Content|
|-|-|
|`<series>\_WDS\_field.txt`|Original full WDS records selected for the first image footprint (WDS mode).|
|`<series>\_WDS\_field.csv`|WDS IDs, discoverer/component, catalogue PA, ρ, magnitudes, primary coordinates and measurability flag.|
|`candidate\_reordered.csv`|Retained candidate input indices, assigned identifiers and labels, original discoverer, proximity class, ordered Gaia IDs, G magnitudes and expected geometry.|
|`candidate\_excluded.csv`|Rejected wide-branch edges, IDs, expected/reference/allowed separations and reason.|
|`candidate\_status.csv`|Retained candidate pairs, attempted and successful frames, final measurement flag and status/rejection reason.|
|`<WDS\_ID>\_photo\_measurements.csv`|Per-frame PA, ρ, Δm, JD, pixel and sky coordinates of both stars, FWHM, fit RMS, fit status, method and error note.|
|`<WDS\_ID>\_measure.xlsx`|Final IsoTool-compatible measurements, one row per successfully summarized pair.|

The per-system files are generated only for WDS IDs with at least one successful summary. The dagger is removed from filenames but retained in data. Failed frame fits are recorded with blank numeric measurements and error notes where exported; completely unreadable frames are skipped. A successful per-frame fit may later be excluded from aggregation without a separate per-frame clipping flag. Candidate status counts are pre-clipping fit counts; they do not report the final retained-frame count.

The XLSX contains the `Summary` sheet with exactly these 12 columns:

```text
wds\_id, disc, comp, pa, pa\_err, rho, rho\_err, dmag, dmag\_err,
jd\_utc, gaia\_pri, gaia\_sec
```

PA and its uncertainty are in degrees; ρ and its uncertainty are in arcseconds; Δm and its uncertainty are in magnitudes. Gaia IDs are text. The retained-frame count is printed to the console but not exported in this workbook. The active method label is `DOUBLE\_PSF\_LEGACY\_ALL\_SEPARATIONS`.

## Limitations and operational notes

* This is catalogue-guided measurement, not blind discovery of all visual doubles. Candidate generation is external.
* The 1″ threshold is a software limit, not a guarantee of actual instrumental resolution. Seeing, sampling, crowding, saturation, passband and WCS quality affect the result. The current Gaussian model does not explicitly model saturation or unrelated neighbouring stars.
* A joint cutout for very wide pairs may be expensive or rejected near an image edge; the separate-PSF implementation is inactive.
* Historical WDS geometry or unpropagated candidate coordinates can be inaccurate at the image epoch. Reference and geometry checks cannot guarantee correct component identification.
* The first-frame WDS footprint limits the series target list. Later frames with additional coverage do not add new WDS targets.
* Independent image-based detection and Gaia cross-identification are distinct. Inspect blank, duplicate and suspicious Gaia IDs; do not infer physical association from catalogue matches or candidate proximity.
* The code's source header recommends calibration on known WDS pairs and comparison with AstroImageJ before scientific use. This documentation is a static source review, not a new numerical validation.
* Output filenames do not include the series key in per-system files; a later series containing the same WDS ID can overwrite earlier output. Archive results between runs. Existing unrelated output files are not cleaned automatically.

## OCDSS integration

```text
WCS FITS images + WDS catalogue / TOPCAT candidates
                     ↓
                PhotoAnalyzer
                     ↓
             \*\_measure.xlsx
                     ↓
           rendezo\_batch / IsoTool
                     ↓
                 BinaryTool
```

PhotoAnalyzer supplies measurements rather than stellar masses, cluster memberships or binding classifications. The downstream tools are separate programs; PhotoAnalyzer does not launch them. StarDataTool can investigate problematic catalogue identifications; HisTool can support subsequent historical astrometry and dynamical analysis.

