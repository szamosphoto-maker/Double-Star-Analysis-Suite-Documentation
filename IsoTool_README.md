# IsoTool — Stellar Parameter Estimation

**Version 3.1 · Catalogue-first Measure workbook edition**

## Overview

IsoTool retrieves and consolidates stellar parameters for visual double and multiple stars identified by Gaia DR3 source IDs. It is the stellar-characterisation stage of the PhotoAnalyzer–IsoTool–BinaryTool workflow and can also process independently prepared measurement workbooks. The Open Cluster Double Star Survey (OCDSS) is one application, not a restriction on its use.

Catalogue values take precedence over model estimates. Missing optional data do not invalidate otherwise usable Gaia records. Every distinct Gaia source is processed once per workbook, including shared components of multiple systems.

## Requirements and configuration

Python 3 with:

```bash
pip install numpy pandas openpyxl astropy astroquery requests pyvo
```

Edit the user settings at the beginning of `isotool_v3.py`:

| Setting | Default / purpose |
|---|---|
| `BASE_DIR` | `D:/Astro/Isotool` |
| `OUTPUT_DIR` | `BASE_DIR/output` |
| `ISOCHRONE_FILE` | `D:/Astro/catalogs/izokrona_rendezett.txt` |
| `BINARYTOOL_FILE` | `BASE_DIR/binarytool_v3.py` |
| `USE_EXISTING_STAR_FILES` | `False`; refresh stellar data |
| `ISO_MASS_ERROR` | 0.10; assumed fractional isochrone mass uncertainty |
| `GAIA_CREDENTIALS` | Local ESA credentials file, username and password on separate lines |
| `AIP_TOKEN_FILE` | Local AIP authentication token, one token only |
| `SIMBAD_SERVER` | `ZA` |
| `ENABLE_FR_FALLBACK` | `False` |

Keep credentials and tokens outside the repository. ESA anonymous access is attempted when its credentials file is absent. AIP requires its token. Internet access is needed for catalogue queries; the isochrone grid is local and loaded only when needed.

## Input data

### Measurement workbook

Place `Measure.xlsx`, `Measure.xlsm` or a single `*_measure.xlsx` / `*_measure.xlsm` in the output directory. The first worksheet must contain these columns:

| Column | Meaning |
|---|---|
| `wds_id`, `disc`, `comp` | System, discoverer and component designation (blank component means AB) |
| `pa`, `pa_err` | Position angle and uncertainty, degrees |
| `rho`, `rho_err` | Angular separation and uncertainty, arcsec |
| `dmag`, `dmag_err` | Measured magnitude difference and uncertainty, mag |
| `jd_utc` | Julian Date, UTC |
| `gaia_pri`, `gaia_sec` | Exact Gaia DR3 source IDs, stored as text |

One workbook represents one WDS system, potentially containing several discoverer designations and component pairs. Generic workbooks are renamed using the WDS ID. Missing Gaia IDs are accepted and recorded; nonempty malformed IDs are rejected. Identical IDs produce a warning and are queried only once. All seven numerical measurement fields must currently be finite, including the uncertainty fields. Missing uncertainties or photometry must not be replaced with invented zeros to satisfy this validation.

### Isochrone grid

The local whitespace-delimited PARSEC grid must include `logAge`, `star_mass`, `log_Teff`, `log_g`, `log_L`, `[Fe/H]`, `Gaia_G_EDR3`, `Gaia_BP_EDR3`, and `Gaia_RP_EDR3`. Use a scientifically appropriate grid and retain its provenance. IsoTool does not download the grid automatically.

## Usage

```bash
python isotool_v3.py
```

The program validates the workbook, collects unique source IDs, retrieves stellar data, writes the reports and offers to launch BinaryTool. A generic workbook takes priority over renamed workbooks; if several renamed workbooks exist without a generic one, selection is ambiguous and processing stops. Close the workbook in Excel before renaming.

## External data sources

- Gaia DR3 `gaia_source`: astrometry, photometry, radial velocity and quality indicators.
- `astrophysical_parameters` and `astrophysical_parameters_supp`: GSP-Phot, GSP-Spec and FLAME parameters, queried separately so optional-table failures do not discard astrometry.
- SIMBAD: exact Gaia DR3 identifier lookup, object classification, spectral type and supplementary astrometry/RV. No coordinate-based counterpart search.
- IRSA dust maps: integrated reddening only when catalogue extinction is incomplete; manual input or missing data are allowed if necessary.

Gaia TAP order is ESA → ARI Heidelberg → AIP Potsdam. SIMBAD defaults to South Africa → USA, with France optionally enabled. Network timeouts and cooldowns limit repeated failing queries. A valid empty response is not a service failure. Required Gaia astrometry has a bounded retry; optional tables may remain unavailable.

## Processing and methodology

### Distance, motion and photometry

Adopt positive GSP-Phot distance first, then inverse positive Gaia parallax, then inverse positive SIMBAD parallax. Inverse-parallax distance is `1000/parallax_mas` pc, with first-order uncertainty `1000*sigma_parallax/parallax_mas²`. No parallax zero-point correction or Bayesian distance inference is applied in this fallback. This stellar distance is distinct from BinaryTool's pair distance.

Gaia G and BP−RP uncertainties are estimated from flux errors. Total proper motion uncertainty includes the Gaia pmRA–pmDEC correlation when available. Parallax–proper-motion correlations are retained in the CSV. Radial velocity is adopted from Gaia first, SIMBAD only if absent; nonpositive RV errors are treated as unavailable.

### Extinction and reddening

GSP-Phot extinction and intrinsic absolute G magnitude are preferred. Missing extinction terms may be filled using distance-scaled integrated reddening:

```
E(B−V)(d) = E(B−V)_inf × [1 − exp(−0.008 d |sin b|)]
A_G = 2.0 E(B−V)
E(BP−RP) = 1.3 E(B−V)
M_G0 = G − 5 log10(d) + 5 − A_G
(BP−RP)_0 = BP−RP − E(BP−RP)
```

Distance is in pc. Intrinsic colours outside −0.60 to 6.00 mag trigger rejection and a manual reddening fallback. Missing corrections remain missing. IRSA regional scatter is not a calibrated stellar measurement uncertainty; propagated errors omit dust-model systematics. Shared distance dependence in the computed dust-corrected magnitude is propagated together.

### Stellar physical parameters

FLAME photometric and spectroscopic solutions are evaluated using positive mass and the leading FLAME quality flag. A valid non-giant solution is preferred; photometric solutions win ties. Flag 2 excludes the corresponding mass and age; flag 1 triggers a giant mass/age review warning. Atmospheric parameters preferentially follow the adopted mass solution where possible. Catalogue intervals are represented by half the lower-to-upper interval when valid; raw intervals are archived separately.

Only missing physical parameters are filled by direct CMD isochrone fitting. The initial window is ±0.10 mag in intrinsic colour and ±0.30 mag in absolute G, widened to ±0.25 and ±1.00 mag if empty. Grid masses below 0.10 solar masses are excluded. Up to five nearest grid points are averaged with inverse normalised CMD-distance weights. Isochrone masses receive an assumed 10% uncertainty; other model-derived uncertainties are not invented. This is a local CMD estimate, not a posterior distribution or a cluster-membership fit.

## Output data

| Output | Purpose |
|---|---|
| `<star>.txt` | Rounded human-readable stellar report, grouped by source, with warnings |
| `stellar_results.csv` | Machine-readable adopted parameters, errors, provenance, flags and report version |
| `raw_catalogues/<source_id>_*.vot` | Retrieved Gaia, Apsis and SIMBAD tables, when available |
| `previous_stellar/` | Backups of previous reports and summary tables |

CSV records are updated by exact source ID; missing-ID records retain workbook context. Existing legacy TSV summaries can be imported. The CSV is written atomically and preserves string IDs. `status=OK` indicates successful source processing, not completeness of all parameters. Failed sources are marked separately (`GAIA_UNAVAILABLE`, `GAIA_NO_MATCH`, `GAIA_AMBIGUOUS`); missing IDs use `NO_GAIA_DR3_ID`.

Quality indicators include RUWE > 1.4, NSS, duplicated-source warnings, FLAME flags, mass provenance, RV provenance and missing uncertainties. RUWE and NSS are warnings, not automatic exclusions. The TXT is rounded for reading; use the CSV for numerical work.

## Limitations and integration

IsoTool does not identify stars from images, determine cluster membership, classify gravitational binding or query MSC/SB9 in this edition. Catalogue parameters may be biased by unresolved multiplicity, extinction, variability and model assumptions. Isochrone ages and masses can be degenerate. A 10% assumed mass error does not represent a validated uncertainty for every star.

BinaryTool can be launched with the exact workbook path via `ISOTOOL_MEASURE_FILE`. Automatic launch is blocked when a required Gaia source query fails, to avoid stale reports. Missing Gaia IDs alone do not prevent launch. Review missing data and provenance before scientific interpretation.

## References and data acknowledgement

- Gaia Collaboration et al. (2023), Gaia DR3, A&A 674, A1.
- Creevey et al. (2023), Gaia DR3 Apsis, A&A 674, A26.
- Bressan et al. (2012), PARSEC, MNRAS 427, 127.
- Wenger et al. (2000), SIMBAD, A&AS 143, 9.
- Schlafly & Finkbeiner (2011), ApJ 737, 103.

Acknowledge the actual catalogue releases, isochrone grid and services used in any publication.
