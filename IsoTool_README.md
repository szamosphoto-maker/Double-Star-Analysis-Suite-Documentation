# IsoTool — Stellar Parameter Estimation

**Version:** 2 (Measure workbook edition)  
**Project:** Open Cluster Double Star Survey (OCDSS)  
**Interface:** Python command-line utility, interactive prompts

## Overview

IsoTool retrieves catalogue data and estimates physical parameters for the individual Gaia DR3 sources associated with measured visual double and multiple stars. It reads a measurement workbook, processes each unique source once, and prepares structured stellar data for subsequent dynamical analysis with BinaryTool. It does not measure FITS images, discover pairs, or perform a Gaia cone search. AstroImageJ CSV input is no longer used.

## Requirements and installation

Python 3 with the following packages (exact Python and package versions are not pinned in this source):

```bash
pip install numpy pandas openpyxl astropy astroquery
```

Internet access is required for new catalogue queries. A local Gaia EDR3 photometric isochrone grid is mandatory. BinaryTool is optional for standalone operation. The default paths are Windows paths and can be edited in the `USER SETTINGS` section.

| Setting | Default | Purpose |
|---|---|---|
| `BASE_DIR` | `D:/Astro/Isotool` | Working installation directory |
| `OUTPUT_DIR` | `D:/Astro/Isotool/output` | Workbook, stellar files and summary CSV |
| `ISOCHRONE_FILE` | `D:/Astro/catalogs/izokrona_rendezett.txt` | Local isochrone grid |
| `BINARYTOOL_FILE` | `D:/Astro/Isotool/binarytool.py` | Optional downstream script |
| `USE_EXISTING_STAR_FILES` | `True` | Reuse existing source-specific TXT files |
| `ENABLE_ESA_GAIA` | `False` | Enable optional ESA TAP fallback |

## Input data

### Measurement workbook

Place one `Measure.xlsx` or `Measure.xlsm` in the output directory, or one existing `*_measure.xlsx` / `*_measure.xlsm` file. A single generic workbook takes precedence over renamed workbooks; multiple generic files or, in their absence, multiple renamed files cause an error. Only the first worksheet is read. Completely empty rows are ignored.

| Required column | Content |
|---|---|
| `wds_id` | WDS system identifier |
| `disc` | Discoverer designation |
| `comp` | Component designation; may be blank for ordinary doubles |
| `pa`, `pa_err` | Position angle and uncertainty (degrees) |
| `rho`, `rho_err` | Separation and uncertainty (arcseconds) |
| `dmag`, `dmag_err` | Magnitude difference and uncertainty (mag) |
| `jd_utc` | Julian date in UTC |
| `gaia_pri`, `gaia_sec` | Gaia DR3 primary and secondary source IDs, stored as text |

All rows must refer to the same WDS ID; multiple discoverer designations and component pairs are permitted. Numerical measurement fields must be finite; PA is normalized modulo 360 degrees. The code does not enforce positive separation or uncertainties. Blank source IDs are accepted; nonempty IDs must consist of digits. Identical primary/secondary IDs produce a warning, preserve the measurement and process the shared Gaia source only once. This is not a confirmation of component identity. Store IDs as text in Excel: precision already lost in numeric cells cannot be recovered.

A generic workbook is renamed to `<WDS_ID>_measure.xlsx` (or `.xlsm`), with a numeric suffix if the destination exists. An already recognized renamed workbook is not renamed. Close the workbook in Excel before running. Component codes are uppercased and whitespace removed internally; a blank code is treated as A/B for display and source labels; longer codes use `:primary` and `:secondary` labels.

### Isochrone grid

The whitespace-delimited text table must have a header with the following exact column names:

```text
logAge star_mass log_Teff log_g log_L [Fe/H] Gaia_G_EDR3 Gaia_BP_EDR3 Gaia_RP_EDR3
```

The grid is loaded once per run. Colour is calculated as `Gaia_BP_EDR3 - Gaia_RP_EDR3`. The grid's model family, release, age and metallicity coverage are properties of the supplied file, not specified by the script. Keep the actual grid and its provenance together with the software for reproducibility.

## Usage

```bash
python isotool.py
```

1. Validate paths and the measurement workbook; rename generic input.
2. Load the isochrone grid and index existing stellar TXT files by Gaia DR3 source ID.
3. Collect unique nonempty primary and secondary IDs and record missing IDs in the summary.
4. Reuse an existing stellar file if enabled; otherwise query Gaia DR3, SIMBAD and IRSA, compute parameters and fit the CMD grid.
5. Save stellar TXT files and update the cumulative stellar CSV.
6. Answer `y` or `n` to the optional BinaryTool launch prompt (`yes`, `i`, `igen` are also accepted as affirmative).

If IRSA does not return a usable reddening, enter a non-negative E(B-V) value manually or press Enter to leave it missing. The run is not fully unattended in that situation. Set `USE_EXISTING_STAR_FILES = False` to force fresh retrieval and calculation.

## External data sources

| Source | Retrieved data and behaviour |
|---|---|
| Gaia DR3 `gaia_source` | Exact source ID query; equatorial/Galactic coordinates, parallax, proper motions, radial velocity and available errors, G/BP/RP photometry, BP-RP, RUWE, IPD multiple-peak fraction, astrometric excess noise, duplicated-source flag |
| Gaia DR3 `astrophysical_parameters` | Left join by source ID; GSP-Phot Teff, logg, A_G, E(BP-RP), [M/H] |
| SIMBAD (Harvard mirror) | Main ID, object/spectral type, coordinates, RV, parallax and proper motion; exact Gaia identifier first, then 2-arcsec region fallback; first result used with warning if multiple |
| Caltech/IPAC IRSA Dust | Integrated E(B-V) from `ext SandF mean` (Schlafly & Finkbeiner recalibration); manual fallback |
| Local isochrones | Physical parameter estimates from the supplied Gaia EDR3 CMD grid |

Gaia queries use synchronous ADQL over TAP: ARI Heidelberg (`https://gaia.ari.uni-heidelberg.de/tap`) then Gaia@AIP Potsdam (`https://gaia.aip.de/tap`), each with a 45-second HTTP timeout and one attempt. Optional ESA synchronous then asynchronous fallback is disabled in this version. A returned empty table does not trigger a further mirror search. SIMBAD uses a 30-second timeout. There is no FLAME mass query in this implementation.

## Processing and methodology

### Distance, motion and coordinates

For positive parallax p in mas, prefer Gaia DR3, with SIMBAD as fallback when available under the expected column names:

- Distance (pc): `d = 1000 / p`.
- First-order distance uncertainty: `sigma_d = 1000 * sigma_p / p^2`.
- Total proper motion: `mu = sqrt(pmRA^2 + pmDec^2)`; missing Gaia components fall back to SIMBAD, then zero if still missing.
- Heliocentric Galactic Cartesian coordinates in pc: `x = d cos(b) cos(l)`, `y = d cos(b) sin(l)`, `z = d sin(b)`.
- Absolute G magnitude: `M_G = G - 5 log10(d) + 5`.
- Observed BP-RP is taken from Gaia or calculated from BP and RP if needed.

### Extinction and reddening

The first usable solution in the following priority order is selected:

1. Gaia GSP-Phot nonnegative A_G and E(BP-RP). If colour excess is absent, infer `E(BP-RP) = 1.3 A_G / 2.0`; infer `E(B-V) = A_G / 2.0`.
2. Distance-scaled IRSA reddening: `E(B-V) = E_inf * (1 - exp(-0.008 d |sin(b)|))`. Here d is in pc. Adopt `A_G = 2.0 E(B-V)` and `E(BP-RP) = 1.3 E(B-V)`.
3. Explicit zero-correction fallback, if the observed colour is plausible or missing.

For each candidate compute `M_G0 = M_G - A_G` and `BP-RP0 = BP-RP - E(BP-RP)`. Reject solutions whose corrected colour is outside [-0.60, 6.00] mag; missing colour does not itself reject a candidate. If no solution is plausible, the corrected values remain missing. The source, status (`OK`, `FALLBACK_NO_CORRECTION`, `NOT_AVAILABLE`) and rejected solutions are retained in the stellar record. Separate A_BP and A_RP are not calculated. IRSA is queried even when Gaia extinction is available.

### Direct CMD isochrone estimation

Use the extinction-corrected colour and absolute magnitude directly, with no cluster membership or age/metallicity prior imposed by the script.

| Setting | Value |
|---|---:|
| Initial colour tolerance | 0.10 mag |
| Initial absolute magnitude tolerance | 0.30 mag |
| Wide colour tolerance | 0.25 mag |
| Wide magnitude tolerance | 1.00 mag |
| Minimum model mass | 0.10 solar masses |
| Maximum nearest grid points | 5 |
| Solar effective temperature | 5772 K |

Search the initial rectangular CMD window; expand only if it is empty. If no point is found in the expanded window, or corrected CMD data are missing, no fit is produced. Rank eligible points by normalized CMD distance:

```text
D_i = sqrt(((colour_i - colour_obs)/colour_tol)^2 + ((M_G_i - M_G0)/mag_tol)^2)
w_i = (1/(D_i + 1e-6)) / sum_j(1/(D_j + 1e-6))
```

Use up to five nearest points, averaging model mass, log age, log Teff, log luminosity, logg and [Fe/H] with these weights. Convert weighted logarithmic age to Gyr (`10^logAge / 1e9`), Teff to K (`10^logTeff`), and derive radius in solar units using `R = 10^(0.5 logL) / (Teff / 5772)^2`. The nearest normalized distance is saved as `Fit delta`; it is not a statistical chi-square or a parameter uncertainty. The internal wide-search indicator is not exported by the current output writers.

## Output data

| File | Contents |
|---|---|
| `<WDS_ID>_measure.xlsx` or `.xlsm` | Original measurement workbook under system-based name; measurements are not recalculated |
| `<SIMBAD_main_id>.txt` or `Gaia_DR3_<source_id>.txt` | Structured stellar data per unique successfully retrieved Gaia source; sanitized filename, source ID appended on a name collision |
| `stellar_results.csv` | Cumulative stellar summary, UTF-8 with BOM; one record per identified source ID, plus missing-ID context records |

Stellar TXT files are UTF-8 tab-separated with columns `Data group`, `Parameter`, `Value`, `±`, `Error`. Groups are `SIMBAD`, `DR3`, `Caltech`, `Computed`, `Isochrone` and optional `STATUS`. They retain catalogue parameters, available astrometric/RV errors, extinction details, computed coordinates, model estimates and relevant warnings. Missing values use `--`; Gaia IDs are quoted text. Existing stellar files are indexed from their `DR3 / Source_ID` records, excluding `_fulldata.txt` files.

The CSV includes identity, coordinates, parallax, motion, RV, photometry, RUWE/IPD, distance and error, corrected CMD coordinates, extinction, Cartesian coordinates, model mass/temperature/luminosity/radius/age/gravity/metallicity and TXT filename. Fresh records also contain extinction source/status and rejected solutions; the existing-file summary reader exports a narrower set. Existing rows are replaced by source ID, not averaged. A legacy `stellar_results.tsv` may be read if the CSV does not exist. Missing-ID records use status `NO_GAIA_DR3_ID` and are keyed by WDS ID, discoverer, component, role and Excel row. Review these records if IDs are subsequently supplied; the code does not explicitly remove obsolete missing-ID rows. A failed Gaia query creates no stellar file and is reported on the console.

## Validation, uncertainties and limitations

- RUWE > 1.4 is flagged in the stellar TXT, not used to reject the source or alter the fit. RUWE is a quality indicator, not proof of multiplicity.
- Missing optional catalogue values do not prevent output when the Gaia source is found. Unavailable distance or fit is flagged; a missing Gaia source prevents creation of a stellar TXT.
- Inverse-parallax distances and linear errors are approximations, especially at low parallax significance. No parallax zero-point correction or Bayesian distance estimation is implemented.
- Missing proper motion replaced by zero affects the computed total; zero must not be interpreted as measured motion. SIMBAD fallback matches and returned field names require review.
- The IRSA dust scaling and fixed coefficients are approximate. A no-correction fallback is not evidence of zero extinction.
- The CMD fit is a local grid estimate rather than a probabilistic inference. No observational-error weighting, model parameter uncertainties, extinction uncertainty propagation, or age/metallicity degeneracy analysis is implemented. Unresolved multiplicity can bias photometric estimates.
- Gaia GSP-Phot catalogue parameters and isochrone estimates are kept distinct. FLAME or other published masses can be investigated independently with StarDataTool, but are not automatically imported here.
- No direct gravitational binding, relative velocity, or cluster-membership classification is performed. No plots are generated.
- Existing stellar files may contain results from earlier settings or catalogue retrievals; reuse does not revalidate or recalculate them. The CSV writer replaces the table from an empty frame if reading an existing summary fails; back up cumulative results. The numeric collision suffix added to a renamed workbook may not satisfy the standard discovery suffix on a later run.

## Integration with OCDSS

PhotoAnalyzer produces measurement workbooks; `rendezo_batch.py` may organize them for processing. IsoTool reads one WDS system at a time and produces stellar TXT and CSV data. On request it launches BinaryTool using the current Python interpreter, passing the workbook path via `ISOTOOL_MEASURE_FILE` and a JSON list of requested unique source IDs via `ISOTOOL_GAIA_SOURCE_IDS`. The list includes requested IDs even when retrieval failed. BinaryTool is responsible for downstream pair analysis. StarDataTool can investigate missing or questionable catalogue identifications, and HisTool can provide complementary historical analysis; neither is invoked automatically by IsoTool.

## Source references and maintenance

Catalogue provenance: Gaia DR3, SIMBAD (CDS), IRSA dust service (Schlafly & Finkbeiner 2011 recalibration), and the externally supplied isochrone grid. Cite the applicable catalogue publications and the actual grid in scientific work.

This README describes the supplied Measure workbook edition v2 source with ESA Gaia access disabled. It is a static code-based description, not a new execution or scientific validation of the software.
