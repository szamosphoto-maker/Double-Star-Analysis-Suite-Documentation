# PhotoAnalyzer — Automated Relative Astrometry

**Version:** 3.5.5.5 — adopted stable release  
**Interface:** Python command line  
**Default PSF mode:** `COMPONENT_LEGACY`

## Overview

PhotoAnalyzer measures visual double and multiple stars on WCS-calibrated FITS image sequences. It supports individual stellar systems, wide-field surveys and the Open Cluster Double Star Survey (OCDSS). It measures position angle (PA), angular separation (ρ), magnitude difference (Δm) and observation epoch, and exports IsoTool-compatible workbooks. Known WDS pairs and externally selected Gaia DR3 candidates are supported.

Relative astrometry is the primary objective. Photometric uncertainty alone does not invalidate a usable astrometric measurement. Catalogue positions guide identification and tracking; final astrometry is derived from image pixels.

## Requirements and configuration

The source lists Python 3.11.9, NumPy 1.26.4, SciPy 1.12.0, Astropy 6.1.3, Photutils 1.13.0, openpyxl 3.1.5 and astroquery 0.4.7 as compatibility targets, not a newly verified dependency lock.

```bash
python -m pip install numpy==1.26.4 scipy==1.12.0 astropy==6.1.3 photutils==1.13.0 openpyxl==3.1.5 astroquery==0.4.7
```

| Setting | Default / purpose |
|---|---|
| `OUTPUT_DIR` | `D:/Astro/Isotool/output` — inputs and results |
| `WDS_FILE` | `D:/Astro/catalogs/wdsweb_summ2.txt` |
| `ENABLE_ESA_GAIA` | `True` |
| `GAIA_CREDENTIALS` | `D:/Astro/catalogs/gaia_credentials.txt` |
| `AIP_TOKEN_FILE` | `D:/Astro/catalogs/aip_token.txt` |
| `GAIA_NETWORK_TIMEOUT` | 45 seconds |
| `MIN_MEASURABLE_SEPARATION_ARCSEC` | 1.0 arcsec; software floor |
| `MIN_VALID_FRAMES` | 1 |
| `OUTLIER_SIGMA` | 4 |

Keep credentials and tokens outside version control. Internet access is needed for uncached Gaia field retrieval, not for pixel fitting. No GUI is required.

## Input and usage

Place calibrated FITS images (`.fit`, `.fits`, `.fts`, `.new`) in the configured output directory. Images must have a usable celestial WCS and observation time. PhotoAnalyzer does not calibrate or plate-solve images. Keep unrelated observing epochs in separate runs. Series grouping uses object, telescope/instrument and filter metadata. The epoch is the UTC mid-exposure Julian Date.

```bash
python photoanalyzer_v3_5_5_5.py
```

Use the actual installed filename if renamed. A candidate VOTable activates candidate processing; otherwise the local WDS catalogue is used. Keep only the intended candidate input in the working directory.

### WDS mode

The fixed-width WDS summary catalogue supplies system identifiers, discoverer and component labels, coordinates, latest PA and separation, and catalogue magnitudes. The first image defines the field and the target list. System-wide component references are constructed from catalogue geometry, including non-A-related pairs. Original component designations are preserved.

### Candidate mode

Candidate selection is external (e.g. TOPCAT). Supported VOTable schemas include:

| Component | Recommended | Legacy TOPCAT join |
|---|---|---|
| A | `source_id_A`, `ra_A`, `dec_A`, `g_A` | `source_id_1`, `ra_1`, `dec_1`, `phot_g_mean_mag_1` |
| B | `source_id_B`, `ra_B`, `dec_B`, `g_B` | `source_id_2`, `ra_2`, `dec_2`, `phot_g_mean_mag_2` |

Include `pmra_A`, `pmdec_A`, `pmra_B`, `pmdec_B` where available (mas/yr); coordinates are degrees at Gaia reference epoch J2016.0. Optional WDS identifiers, discoverer codes and separation can be supplied. Candidate IDs are inherited rather than independently reassigned by an online search. Duplicate and reciprocal edges are consolidated, connected components grouped, and candidate labels assigned. The current candidate writer uses `NEW` designations and a dagger on candidate WDS-format identifiers. This geometric organization does not establish physical hierarchy or binding. Review candidate grouping and known-system associations before publication.

## Processing and methodology

### First-frame image characterization

Background and noise are estimated from image statistics. DAOStarFinder supplies image detections. Isolated stellar profiles provide an empirical FWHM; the isolation search can relax when too few acceptable profiles are available. Gaia–DAO cross-matching supplies a field-specific completeness curve in 0.5-mag bins with at least 20 Gaia sources per bin. G50 and G90 are first downward crossings of 50% and 90% completeness, where available; neither is a hard limiting magnitude.

The experimental WDS selection threshold is

`rho_min = max(2 × maximum pixel scale, 0.7 × measured FWHM)`

with angular quantities in arcseconds. The separate 1-arcsec software floor also applies. WDS magnitudes fainter than G50 can exclude targets unless distinct Gaia-associated DAO detections support both components. Missing catalogue magnitudes alone do not exclude a target. If reliable FWHM or G50 cannot be obtained, adaptive WDS selection stops. These thresholds are operational selection proxies, not calibrated instrumental resolution or completeness guarantees.

### Gaia identification and reference construction

A field-level Gaia DR3 catalogue is retrieved and cached as FITS under `gaia_cache/`. The full catalogue remains available for ambiguous or non-DAO cases; a reduced image-matched subset supports efficient identification. Positions are propagated using available proper motions. Final component association uses measured positions, positional consistency and magnitude information for ambiguity resolution. A 5-arcsec local association limit is used in the active reference matching path. Shared components retain their identity; distinct components must not silently acquire the same source ID. Missing or unresolved associations remain blank without automatically discarding astrometry.

### Adaptive aperture and robust PSF measurement

The first frame establishes component-specific measurement references, aperture sizes, saturation information and successful pair methods. Suitable resolved components are measured with adaptive apertures. Close, saturated or otherwise unsuitable aperture measurements can use a robust two-component PSF, with special treatment of unresolved saturated blends.

The adopted `COMPONENT_LEGACY` mode uses unmasked, noise-scaled bounded least squares with SciPy `soft_l1` loss. Two elliptical Gaussian profiles have independent amplitudes and centroids but share shape and background. Local pixel windows are used for wide pairs and a joint region for close pairs. Robust loss reduces the influence of large residuals but does not reconstruct clipped flux or guarantee unbiased saturated centroids.

Within each image, an accepted component centroid is reused in subsequent pair fits involving the same component. For example, AB, AC and AD share one measured A position. Fixed centroid parameters are removed from the optimization vector and restored before evaluating the full model. The cache is reset for each image. This improves internal consistency but introduces correlated errors between pairs sharing a component.

Composite components such as AB in AB,C are measured as joint intensity photocentres using a suitable enclosing aperture, not as the arithmetic mean of separate stellar coordinates or as a barycentre. Composite flux is measured from the joint aperture. A Gaia identifier used as a composite proxy is not a Gaia measurement of the photocentre itself.

### Subsequent frames

WCS projection and guide-based registration where available predict component positions. Targeted centroid or inherited PSF methods measure the components again on each exposure. Identification and measurement conditions are transferred, not the measured coordinates from the previous exposure. WCS-only registration is a fallback. There is no routine second global detection or PSF pass. Failed fits and inconsistent target positions are recorded rather than forcing measurements.

### Diagnostic PSF modes

```bash
python photoanalyzer_v3_5_5_5.py --psf=LEGACY
python photoanalyzer_v3_5_5_5.py --psf=MASKED
python photoanalyzer_v3_5_5_5.py --psf=COMPONENT
python photoanalyzer_v3_5_5_5.py --debug
```

`LEGACY` provides robust unmasked pair fitting without the new fixed-centroid reuse; `MASKED` excludes saturated pixels in the relevant PSF path; `COMPONENT` is the alternative component-based fitting strategy. These are comparison modes, not the adopted production default. `--debug` writes additional diagnostic files under `Debug/`.

### Quality control and aggregation

PA is measured north through east using spherical sky coordinates, and separation is in arcseconds. Geometry checks, fit validity and target consistency are evaluated before aggregation. Negligible fitted amplitudes and convergence failures can invalidate a PSF fit. Astrometric outlier rejection uses circular PA residuals and separation with robust median/MAD filtering. Photometry is selected separately, preferring unflagged measurements and retaining flagged estimates when appropriate. Δm is unsigned and refers to the image passband, not necessarily Gaia G.

PA is summarized by circular mean and circular standard deviation; separation and magnitude difference use arithmetic means and population scatter. One valid exposure is sufficient for a summary, but its scatter is unavailable (`SINGLE_FRAME`), not zero. No successful exposure means no measurement summary. Between-frame scatter is not a complete absolute uncertainty budget.

## Output files

| File | Contents |
|---|---|
| `<WDS_ID>_measure.xlsx` | IsoTool-compatible per-system summary |
| `<series>_Photo_Measurement.xlsx` | Consolidated measurement and diagnostic workbook |
| `<series>_gaia_missing.txt` | Missing Gaia associations, only when present |
| `gaia_cache/*.fits` | Reusable field catalogue cache |
| `Debug/` | Optional detailed diagnostic exports |

The measurement workbook preserves the 12-column `Summary` interface:

```text
wds_id, disc, comp, pa, pa_err, rho, rho_err, dmag, dmag_err,
jd_utc, gaia_pri, gaia_sec
```

Gaia identifiers are stored as text. Missing uncertainties or photometry must not be interpreted as zero. The diagnostic workbook contains `Measurements`, `Individual`, `Frames`, `Components`, `Gaia_IDs`, `Tracking`, `Methods`, `WDS_status`, `Completeness`, `Image_quality` and applicable candidate sheets. Fit-success counts are distinct from the number of exposures retained after clipping. Reuse markers such as `REUSED_CENTROID_A/B` identify shared centroid use. Archive outputs between observing series because per-system filenames can be reused.

## Validation and limitations

- The adopted release was selected after comparative tests on individual systems and cluster fields, including NGC 6124 and the eastern Pleiades field. These tests support operational consistency, not a universal absolute accuracy claim.
- PSF collapse, saturation, crowding, low signal-to-noise, incorrect first-frame references and imperfect registration can reduce measurement completeness. Do not relax acceptance criteria merely to increase the number of pairs.
- Saturated photometry is an estimate; its scatter does not quantify systematic clipping bias. `DMAG_SATURATED`, `DMAG_ESTIMATE`, `DMAG_MISSING` and `DMAG_CLEAN_ONLY` distinguish photometric conditions.
- Optimize exposure, filter and sampling for individual targets. For surveys, balance bright-star saturation, faint-star completeness and uniform field coverage.
- The first-frame target list and reference choices can propagate selection or identification errors. Inspect diagnostics, particularly single-frame results and ambiguous IDs.
- The program is catalogue-guided, not a blind double-star discovery or orbit-fitting tool. Physical association and cluster membership are downstream analyses.

## Integration

```text
WCS FITS + WDS / Gaia candidate list
                ↓
          PhotoAnalyzer
                ↓
          *_measure.xlsx
                ↓
       rendezo_batch / IsoTool
                ↓
            BinaryTool
```

StarDataTool and HisTool provide complementary catalogue and historical investigations. Cite WDS, Gaia DR3 and the relevant software and observational methods in scientific publications.

## Release note

Version 3.5.5.5 fixes reconstruction of the full PSF parameter vector when shared centroid coordinates are fixed. The adopted release name follows the final filename and startup version; older version text remains in the source header. This README documents the selected operational release without changing the Python source.
