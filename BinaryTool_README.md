# BinaryTool — Measure Workbook Database Edition

## Overview

BinaryTool is the pair-level kinematic and dynamical analysis utility of the Open Cluster Double Star Survey (OCDSS). It combines measured relative astrometry with stellar parameters previously collected and estimated by IsoTool. It calculates projected and spatial separations, relative velocities, parallax consistency and gravitational binding indicators, while preserving measurements for pairs that lack sufficient stellar data.

The current source does not declare a numerical version. This documentation describes the supplied Measure workbook database edition.

## Main features

- Processing of individual measurement rows, including multiple component pairs and discoverer designations.
- Exact Gaia DR3 source-ID matching to local IsoTool stellar files.
- Local Washington Double Star Catalog (WDS) identification and metadata retrieval.
- Tangential (2D) or radial-velocity-inclusive (3D) relative velocity calculations.
- Projected escape velocity, parallax consistency, energy and additional dynamical indicators.
- Measurement-only output for missing Gaia counterparts, missing stellar files or insufficient calculation inputs.
- Pair-level TXT reports, cumulative CSV database and annual Excel observation logs.
- Optional launch of FullHRD and Plotter.

## Requirements and configuration

Python 3.10 or later (the source uses union type syntax); the exact tested Python and package versions are not declared. Install dependencies:

```bash
python -m pip install pandas astropy openpyxl
```

The program runs locally from the command line and does not query online catalogues. Edit the USER SETTINGS section to change paths.

| Setting | Default | Purpose |
|---|---|---|
| `BASE_DIR` | `D:/Astro/Isotool` | Program directory |
| `OUTPUT_DIR` | `D:/Astro/Isotool/output` | Measurement workbooks, stellar files and pair results |
| `WDS_CATALOG` | `D:/Astro/catalogs/wdsweb_summ2.txt` | Fixed-width WDS summary catalogue; optional but recommended |
| `LOG_DIR` | `D:/Astro/Logs` | Annual observation logs |
| `FULLHRD_FILE` | `BASE_DIR/fullhrd.py` | Optional downstream script |
| `PLOTTER_FILE` | `BASE_DIR/plotter.py` | Optional downstream script |
| `BINARY_RESULTS_FILE` | `OUTPUT_DIR/binary_results.csv` | Cumulative pair database |
| `LEGACY_BINARY_RESULTS_FILE` | `OUTPUT_DIR/binary_results.tsv` | Legacy database fallback |
| `PARALLAX_SIGMA_LIMIT` | 3.0 | Strict upper limit for normalized parallax difference |

## Input data

### Measurement workbook

Accepts `Measure.xlsx`, `Measure.xlsm`, `*_measure.xlsx` and `*_measure.xlsm`. Reads the first worksheet; ignores entirely empty rows and normalizes column headings to lowercase. Excel temporary lock files are excluded from manual discovery.

| Column | Meaning / unit |
|---|---|
| `wds_id` | WDS system identifier |
| `disc` | Discoverer designation |
| `comp` | Component designation; blank is valid for an ordinary pair |
| `pa`, `pa_err` | Position angle and uncertainty, degrees |
| `rho`, `rho_err` | Angular separation and uncertainty, arcseconds |
| `dmag`, `dmag_err` | Measured magnitude difference and uncertainty, mag |
| `jd_utc` | Julian Date, UTC |
| `gaia_pri`, `gaia_sec` | Gaia DR3 identifiers for the two measured components |

All column names must be present. WDS ID, discoverer, PA, separation, magnitude difference and JD must have valid values; uncertainties may be missing. PA is normalized modulo 360 degrees. Component labels are uppercased and whitespace removed. JD is converted to decimal year using `astropy.time.Time` (UTC).

Gaia IDs must be stored as text in Excel to prevent irreversible loss of precision. The parser accepts 1–19 decimal digits, strips quotes and a trailing `.0` where applicable, and treats malformed IDs as missing. If both nonempty IDs are identical, workbook validation stops before processing any rows. Correct the association or clear the unverified ID after checking the component identity; do not invent a replacement.

### Stellar TXT files

IsoTool-generated UTF-8 tab-separated files in `OUTPUT_DIR`, with columns `Data group`, `Parameter`, `Value`, `±`, `Error`. The index is built from `DR3 / Source_ID`, not the filename or coordinates. Files containing `_fulldata` in their stem are excluded. Both current English and selected legacy Hungarian field names are supported.

Required for full calculation: primary distance (`Computed / Distance (pc)`), both isochrone masses (`Isochrone / Mass`), and both Gaia proper-motion components (`DR3 / pmRA`, `pmDEC`). Optional inputs: Gaia parallaxes and errors, radial velocities (Gaia preferred, SIMBAD fallback), Galactic Cartesian coordinates (`Computed / x, y, z`), Gaia G magnitudes and primary RA/Dec. The two stellar files may be absent in measurement-only mode.

### WDS summary catalogue

Reads fixed-width records containing system ID, discoverer, component, first and last epochs, observation count, latest PA and separation, component magnitudes and coordinates. Matching uses WDS ID plus normalized discoverer/component designation, accepting blank and explicit AB as alternatives. Trailing `*` is removed for lookup; other candidate markers are not stripped by the lookup routine. If the catalogue or an exact record is missing, workbook identification is retained with an explicit unmatched status. No WDS historical measurement series is downloaded.

## Usage

Place the measurement workbook and available stellar TXT files in `OUTPUT_DIR`, then run:

```bash
python binarytool.py
```

When launched from IsoTool, the `ISOTOOL_MEASURE_FILE` environment variable selects the exact workbook. Otherwise, a single discovered workbook is selected automatically; multiple workbooks trigger a numbered selection prompt. The selected workbook is read without modification.

The workflow is: validate workbook → index stellar files and WDS catalogue → resolve each pair → calculate where possible → write pair report, update database and append annual log → optionally launch FullHRD and Plotter. Processing exceptions within individual rows are reported and subsequent rows are attempted. Optional scripts run with the current Python interpreter after confirmation (`y`, `yes`, `i`, `igen`).

## Processing and methodology

All quantities are evaluated for the primary and secondary **of the current measurement row**, not necessarily system components A and B. The source labels them A and B in the report. Masses are the IsoTool isochrone estimates; no FLAME mass adoption or new stellar fitting occurs here.

### Separation and velocity

Using measured angular separation $\rho$ in arcseconds and primary distance $d_A$ in pc:

- Projected separation: $s_{AU}=\rho d_A$; $s_{pc}=s_{AU}/206264.80624709636$.
- Relative proper motion: $\Delta\mu=\sqrt{(\mu_{\alpha*,B}-\mu_{\alpha*,A})^2+(\mu_{\delta,B}-\mu_{\delta,A})^2}$, in mas/yr.
- Tangential relative speed: $v_t=4.74047\,d_A\Delta\mu/1000$, in km/s.
- If both radial velocities exist: $\Delta RV=RV_B-RV_A$ and $v_{rel}=\sqrt{v_t^2+\Delta RV^2}$ (`3D`). Otherwise $v_{rel}=v_t$ (`2D tangential`). Gaia RV is preferred independently for each component; SIMBAD is the fallback.
- Cartesian separation: $d_{xyz}=\sqrt{(x_B-x_A)^2+(y_B-y_A)^2+(z_B-z_A)^2}$, in pc, if all six coordinates exist. This is reported separately and is not used as the separation in the escape-speed or energy calculations.

### Parallax consistency

$Z_\pi=|\pi_A-\pi_B|/\sqrt{\sigma_{\pi,A}^2+\sigma_{\pi,B}^2}$.

Agreement requires strictly $Z_\pi<3$. Missing values or a zero combined uncertainty give an unavailable statistic; the full-calculation agreement flag is then false. The code does not require positive parallaxes for this statistic or account for covariance.

### Mass and binding indicators

With masses in solar masses and separation in AU:

- Total mass: $M=M_A+M_B$; mass ratio: $q=M_B/M_A$.
- Projected escape speed: $v_{esc}=42.121\sqrt{M/s_{AU}}$ km/s.
- Velocity ratio: $R=v_{rel}/v_{esc}$; `velocity_bound` requires strictly $v_{rel}<v_{esc}$ (not equality).
- Period proxy: $P^*=10^{-6}\sqrt{s_{AU}^3/M}$ Myr, using projected separation in place of the semimajor axis.
- Binding-energy magnitude: $E_b=Gm_A m_B/s$, positive, with masses in kg and projected separation in metres.
- Relative kinetic energy: $E_k=\tfrac12\mu_r v_{rel}^2$, where $\mu_r=m_A m_B/(m_A+m_B)$ and velocity is converted to m/s.
- Energy criterion: $E_k<E_b$. Under consistent inputs this is essentially equivalent to the projected escape-speed criterion, not independent evidence.
- Tidal-radius proxy: $r_t=1.35 M^{1/3}$ pc.
- Dissolution-time proxy: $t_{diss}=r_t/(1.022712\,v_{rel})$ Myr, for positive radius and speed.

Constants: $G=6.67430\times10^{-11}$ SI, $M_\odot=1.98847\times10^{30}$ kg, $1\,pc=3.085677581491367\times10^{16}$ m. Nonpositive mass/separation values invalidate the relevant escape-speed and binding-energy calculations. The tidal and dissolution expressions are simplified proxies; no Galactic orbit or environmental model is integrated.

## Output data

| File | Contents |
|---|---|
| `<WDS>_<DISC><COMP>_fulldata.txt` | Identification, Gaia IDs and G magnitudes, measurement and uncertainty data, WDS summary, coordinate source, baseline from first WDS epoch, processing status and calculated values |
| `binary_results.csv` | UTF-8 BOM cumulative pair table for statistical analysis and TOPCAT |
| `<year>_log.xlsx` | Annual observation log under `LOG_DIR`, using the observation year |

The report uses WDS coordinates when available, otherwise primary Gaia coordinates; RA/Dec are written in **degrees**. Missing values appear as `--`. Filename sanitization removes characters outside ASCII alphanumerics, `+`, `-`, `_`, including candidate dagger markers. Existing report filenames are checked against available Gaia IDs; a component label may be requested to resolve a collision. Reports for the same pair can be overwritten by later observations. The collision check searches ID strings in existing report text, not an exact structured pair key; it cannot protect all cases with missing IDs.

The CSV includes identity, epoch/JD, measurement uncertainties, Gaia IDs and G magnitudes, distance, masses, separation, proper motions, RVs, velocity dimension, escape speed, `vrel_vesc`, `parallax_z`, binding flags, energies, tidal radius, dissolution time, period proxy, `processing_status`, report and workbook names. Rows are inserted or replaced by the exact key (`wds_id`, `discoverer`, `component`, `epoch`, `gaia_pri`, `gaia_sec`), with epoch formatted to five decimal places. A legacy TSV is read only when the CSV does not exist. Missing values are blank; a failed database read can result in rebuilding the table, so retain backups.

Annual logs contain a sequential number, WDS ID, discoverer/component, PA, separation and magnitude difference with available uncertainties, Gaia G magnitudes, epoch, blank aperture field and processing notes. Logs are append-only and reruns may create duplicate observations.

## Validation, uncertainty and limitations

- Missing Gaia IDs, missing stellar files or missing required distance/mass/proper motion produce measurement-only records rather than discarding observations. Calculation exceptions leave the calculated fields blank. Report-writing errors are noted; the program still attempts database and log output. `MEASUREMENT_ONLY` and `COMPLETE` in the CSV depend on stellar-file availability and the truthiness of the calculated primary distance, so `COMPLETE` does not guarantee every optional quantity or report is available.
- Input measurement uncertainties are preserved, and parallax uncertainties enter the normalized parallax statistic. No formal error propagation or Monte Carlo uncertainty is calculated for velocities, masses, separations, energies or binding ratios.
- The 3D velocity label means a combination of relative tangential motion and radial-velocity difference, not a full Cartesian space-velocity transformation. Both tangential terms use the primary distance; perspective effects and separate tangent-plane orientations are not corrected.
- Projected separation underestimates or equals true separation, and tangential speed underestimates or equals the corresponding speed including the radial component. A passing projected velocity or energy test does **not** establish gravitational binding. Missing RVs, uncertain distances/masses, unresolved multiplicity and astrometric systematics must be considered separately.
- RUWE is not evaluated or exported by BinaryTool. It must be assessed using IsoTool or supplementary catalogue data. There is no internal cluster-membership or OCDSS P/C/B classification; these are downstream sample-selection decisions. Parallax agreement is separate from the velocity/energy flags.
- The program does not fit orbits, analyze historical motion, infer dynamical ages, search for new Gaia counterparts, or measure image pixels. The magnitude difference is imported from the measurement workbook and is not necessarily a Gaia G-band difference.
- Source IDs are trusted as supplied; an exact stellar-file match is not proof of correct component identification. Duplicate stellar files for an ID are indexed by the last encountered filename in sorted order.

## Integration with OCDSS

`PhotoAnalyzer → rendezo_batch → IsoTool → BinaryTool`

PhotoAnalyzer supplies relative astrometry and Gaia identifiers; the batch utility organizes measurement files; IsoTool produces stellar parameters and structured TXT files. BinaryTool combines these into pair-level reports and a cumulative table. FullHRD and Plotter are optional visualization tools. TOPCAT can use the database for cluster membership and P/C/B selections. StarDataTool can investigate missing or questionable catalogue associations and published stellar parameters; HisTool provides independent historical astrometric and dynamical analysis where appropriate. Neither supplementary tool is a runtime dependency of BinaryTool.

