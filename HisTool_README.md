# HisTool v0.4.2 — Historical Astrometry and Dynamics

## Purpose

HisTool is an independent OCDSS research utility for analysing historical relative astrometry of visual double and multiple stars. It combines USNO/WDS historical measurements with locally available stellar parameters and optional manually supplied literature values. It provides an independent historical-motion comparison with BinaryTool's Gaia-based analysis, including cases with incomplete Gaia identifications or unreliable astrometric solutions. It does not retrieve catalogue data online, fit Keplerian orbits, or modify the original measurements.

## Installation and requirements

- Python 3 (3.10+ recommended for the source syntax).
- NumPy and Matplotlib; Tkinter for the graphical interface (normally included with standard Windows Python).
- No Excel installation, openpyxl, Astropy, external catalogue or internet connection is required. XLSX files are generated using the standard library.

```bash
pip install numpy matplotlib
```

## Input files and directory layout

The default archive root is `D:\Csillagászat\iTelescope képek`. Select the actual pair directory, not the entire archive. Directory discovery is non-recursive and accepts `wds*.txt`, excluding files containing `_fulldata` in their name. An explicit historical TXT file can also be supplied.

```text
pair_directory/
  wdsHHMMM+DDMM.txt        # USNO historical data request
  <stellar files>.txt     # optional IsoTool stellar reports
  <pair>_fulldata.txt     # optional BinaryTool report
  Plotter/               # default generated outputs
```

Historical data are mandatory; stellar and BinaryTool reports are optional. StarDataTool or other literature values can be entered manually with their uncertainties and references; StarDataTool reports are not directly parsed as such.

### Historical measurement parser

Reads component blocks within `MEASURES:`, ending at `REFERENCES:`, `ORBITAL ELEMENTS:` or `ORBITAL EPHEMERIDES:`. A non-indented summary row with first/last observation years identifies a component block. UTF-8 with BOM is tried first, then Latin-1. The following are the actual zero-based Python slices (end exclusive):

| Field | Slice | Unit/meaning |
|---|---|---|
| Epoch | `7:16` | decimal year |
| PA | `19:27` | degrees |
| PA uncertainty | `27:34` | degrees |
| Separation | `35:43` | arcsec |
| Separation uncertainty | `43:52` | arcsec |
| Aperture | `93:97` | m |
| Nights | `98:101` | count |
| Note/reference | `101:110` | text; first token used as reference |
| Technique | `110:114` | WDS code |
| Observation flags | `114:116` | reject X-flagged rows |

Only finite epochs in 1700–2200, finite PA and positive separation are accepted. PA is normalized modulo 360 degrees. Nonpositive uncertainties/nights are treated as missing. X rejection applies to the observation flag, not the spectroscopic technique code. Original source line numbers are retained. The parser does not automatically infer missing astrometry or correct measurement quadrants.

### Stellar data and pair identification

The WDS identifier is extracted from the historical filename. BinaryTool reports are matched by WDS and normalized discoverer/component designation (ordinary blank and AB components are equivalent). Ambiguous reports are not automatically adopted. IsoTool tab-separated stellar reports are indexed by exact Gaia DR3 source ID; conflicting files require manual selection. Historical HisTool reports are excluded from indexing.

Imported fields include identifiers, Gaia ID, parallax, RV, mass, uncertainties, provenance, RUWE, proper motions and isochrone fit delta. Parallax and RV prefer Gaia DR3, then SIMBAD; mass comes from IsoTool's Isochrone/Izokrón group. A computed distance may be used if positive parallax is unavailable. The pair separation and epoch prefer the matched BinaryTool report, otherwise the latest valid historical measurement. All relevant physical inputs are editable in the GUI. A/B in the stellar table denote the primary and secondary of the selected pair, not necessarily literal WDS A/B components.

## Running HisTool

```bash
python histool.py
python histool.py --input "D:/Astro/example_pair"
python histool.py --no-gui --input "D:/Astro/example_pair" --fit linear --weight weighted
python histool.py --no-gui --input "D:/Astro/example_pair/wds16147+3352.txt" --output "D:/Astro/results" --fit both --weight uncertainty
```

| Argument | Options / behaviour |
|---|---|
| `--input` | historical TXT or pair directory; required in batch mode |
| `--output` | custom output directory, batch only; default pair/Plotter |
| `--gui` | force GUI |
| `--no-gui` | batch processing |
| `--fit` | none, linear (default), quadratic, both |
| `--weight` | none, weighted (default), uncertainty |
| `--save-mode` | auto, only_positional, full (default) |

Windows and graphical display environments normally start the GUI; headless environments normally use batch mode. `--gui` takes precedence over `--no-gui`. Auto and Full both follow selected plot/fit options; Only Positional forces the positional plot without fitting. Batch processes every valid component block, with no interactive corrections or manually entered stellar values exposed via CLI.

## GUI workflow

1. Select the pair directory and component pair.
2. In **Astrometry**, inspect the historical measurements, choose weighting and fit, and select positional, theta/time and rho/time plots. Use Ctrl/Shift to select rows, then Q to toggle 180-degree quadrant corrections or P to toggle approximate J2000 precession corrections. Preview updates automatically.
3. In **Stellar Data**, inspect imported inputs; manually select stellar TXT files or supply missing/revised values and sources. Distances, total mass and RV difference update from inputs. Reset individual values or restore automatic data as needed. Manual changes to value/error without changed provenance are marked as manual overrides when running the analysis. Equal nonempty Gaia IDs are rejected in GUI analysis.
4. Click **RUN DYNAMICAL ANALYSIS**. Review the results, uncertainties, warnings and BinaryTool comparison in **Dynamics**.
5. Click **SAVE RESULTS**. Changes invalidate previous results and require rerunning the analysis before saving. **NEW ANALYSIS** selects another directory; unsaved edits/results trigger a confirmation.

The navigation preference is stored in `%LOCALAPPDATA%/HisTool/navigation.json` (or `~/.config/HisTool/navigation.json` when LOCALAPPDATA is absent). It contains only the last directory; per-pair settings are not automatically restored from prior outputs.

## Astrometric methods

### Coordinates and corrections

For PA theta measured north through east and separation rho in arcseconds:

```math
x=-\rho\sin\theta,\qquad y=\rho\cos\theta
```

The negative X sign places east on the left. The optional quadrant correction adds 180 degrees. The optional traditional RMC v5.6 precession correction is:

```math
\Delta\theta=-0.0056\,\frac{\sin\alpha}{\cos\delta}(t-2000),\qquad
\theta_{\rm used}=(\theta+180^\circ Q+\Delta\theta)\bmod 360^\circ
```

Q is 0 or 1; the precession term is applied only to selected rows. Coordinates are approximated from the rounded WDS designation in the filename. This is not a full IAU precession transformation and is undefined near the celestial poles. The user must determine which measurements actually require correction. Neither correction changes the original TXT or separation.

### Weighting

- **Unweighted:** all valid measurements receive equal weight.
- **Weighted:** relative ORB6-2017-informed weights, with explicit OCDSS approximations and an Hg exception. These are not inverse variances or exact official USNO coefficients.
- **Uncertainty:** generalized least squares with individual PA and separation uncertainties; measurements lacking either positive uncertainty are excluded from this fit.

The relative-weight formula is `W = W_tech * W_sep * sqrt(N_nights) * W_quality`. Missing nights default to 1. For positive aperture D (m), Rayleigh resolution is `0.1384 / D` arcsec and `W_sep = min(rho / (10 * Rayleigh), 1)`; missing/nonpositive aperture uses a neutral factor of 1. This is a surrogate, not the unpublished USNO separation polynomial. Uncertainty flags checked by the code (`raw_line[18:19]` or `[34:35]` equal to `:`) halve the quality factor; S/I measurements wider than 3 arcsec receive another factor of 0.5.

| Technique (as parsed) | Technique weight | Plot group |
|---|---:|---|
| M-prefix or T | 0.01 before 1830; 0.05 in 1830–1849; 0.1 from 1850 | IV for aperture >=0.4572 m, otherwise V |
| Hg | **40 fixed final weight**, no other factors applied | I |
| S/I prefix | 10 if aperture >=2.5 m; 7.5 if >=1.5 m; otherwise 5 | I >=3.5 m; II >=1.5 m; otherwise III |
| K prefix | 140 | I |
| C, E, P prefixes | 1 | III |
| H prefix (except Hg) | 1 | II, except Hw = III |
| A prefix | 1 | II |
| Other/unknown | 1 | III |

The 1830–1849 interpolation and several technique weights are provisional. The I–V groups are visualization classes, not USNO's 18 technique categories. The older method-code conversion helper is present but is not called by the active weighting routine. See the [USNO ORB6 page](https://crf.usno.navy.mil/wds-orb6) and [comparison implementation](https://github.com/nbettwy/wds-observation-weights-calculation), as referenced in the source; these references have not been independently verified for this README.

### Measurement covariance

For independent separation and PA errors (PA error converted to radians), the Cartesian covariance is:

```math
J=\begin{pmatrix}-\sin\theta&-\rho\cos\theta\\\cos\theta&-\rho\sin\theta\end{pmatrix},\qquad
C=J\,\mathrm{diag}(\sigma_\rho^2,\sigma_\theta^2)J^T
```

Uncertainty weighting whitens each point using the inverse Cholesky factor of C. Scalar weighting uses sqrt(W) for both coordinates.

### Linear and quadratic fits

The joint least-squares fit uses centered/scaled time for numerical stability; reported coefficients are converted back to physical time units. The reference epoch is the scalar-weighted mean epoch (arithmetic mean for uncertainty/unweighted fitting).

```math
x=x_0+v_x(t-t_0)+\tfrac12 a_x(t-t_0)^2,\qquad
y=y_0+v_y(t-t_0)+\tfrac12 a_y(t-t_0)^2
```

Linear models omit acceleration. A linear fit needs two distinct epochs, quadratic three; full matrix rank is required. There is no arbitrary 10/15-point or minimum-baseline cutoff. The quadratic suggestion requires `BIC_linear - BIC_quadratic >= 6` and at least one observation in each of three equal-width temporal bins. `BIC = n ln(max(SSE/n, 1e-30)) + k ln(n)`, where n counts Cartesian equations and k is 4 or 6. Compare BIC only for identical weighting and observation subsets. The suggestion does not override user selection or establish orbital motion. Exact-minimum fits can overfit and have no residual degrees of freedom.

The fitted angular motion is `mu = 1000 * hypot(v_x, v_y)` mas/yr. Linear slope covariance for scalar weights uses the weighted residual cross-covariance divided by `sum(W*(t-t0)^2)` with residual divisor N−2. For uncertainty GLS the inverse normal matrix is scaled by reduced chi-square and converted to physical slope units. The speed error is projected along the fitted velocity direction. Errors are unavailable for two observations or exactly zero fitted speed; quadratic speed uncertainty is not calculated. RMS is the unweighted Cartesian residual magnitude RMS.

An additional independent unweighted linear motion estimate is always calculated from all valid corrected measurements for the analysis summary, irrespective of displayed fit, including Only Positional mode. This is distinct from the selected-weight linear motion used for dynamics. Two epochs yield a displacement estimate without a residual-based error. Theta/time plots unwrap PA in epoch order; fitted theta and rho are derived from Cartesian models, not independent polar-coordinate fits.

## Dynamical analysis

Dynamics always uses the linear historical fit under the chosen weighting, even when the displayed fit is quadratic. If fitting is disabled or Only Positional mode is selected, the historical linear motion for dynamics is unavailable. Gaia proper motions are retained for reference but do not enter the historical velocity calculation.

### Distance, mass and separation

A positive manually supplied distance takes precedence over inverse parallax. Otherwise `d = 1000 / parallax` pc and `sigma_d = 1000 * sigma_parallax / parallax^2`, unless an explicit distance error is supplied. The primary's distance is used; there is no automatic substitution of the secondary's distance. Both component distances are reported where available. Total mass is `M = m_A + m_B`, with independent errors combined in quadrature. Projected separation is `s = rho * d` AU, with `sigma_s = hypot(d*sigma_rho, rho*sigma_d)`; parsec conversion uses 206264.806247 AU/pc.

### Relative motion and escape velocity

```math
v_t=4.74047\,\mu d/1000,\qquad
\Delta v_r=v_{r,B}-v_{r,A},\qquad
v_{3D}=\sqrt{v_t^2+\Delta v_r^2}
```

Velocities are in km/s, angular motion in mas/yr, and distance in pc. If either RV is missing, the result is 2D only. For positive component masses (solar units) and projected separation (AU):

```math
v_{esc}=42.121\sqrt{M/s},\qquad R_2=v_t/v_{esc},\qquad R_3=v_{3D}/v_{esc}
```

The nominal velocity criteria require strictly R < 1 (not <= 1). The preferred exported ratio is 3D when available, otherwise 2D. The maximum nominal permissible radial-speed difference is `sqrt(v_esc^2 - v_t^2)` when `v_t <= v_esc`; both signs define the interval. A strict radial criterion uses `abs(delta_RV) < Vz_max`. At equality the interval has zero width; if tangential speed exceeds escape speed no real interval exists. `Rz = abs(delta_RV)/Vz_max` is available only for positive Vz_max.

### Parallax and energy criteria

```math
Z_\pi=\frac{|\pi_A-\pi_B|}{\sqrt{\sigma_{\pi,A}^2+\sigma_{\pi,B}^2}},\qquad
E_b=\frac{Gm_Am_B}{s},\quad E_k=\tfrac12\frac{m_Am_B}{m_A+m_B}v^2
```

The parallax criterion requires Z < 3. Energy calculations use SI units and the available 3D or 2D speed. Binding energy is the positive potential-energy magnitude; potential energy is negative. The exported total energy is `E_k - E_b`; the energy criterion is `E_k < E_b`. These projected energy and speed criteria are not independent confirmations of binding.

### Uncertainty propagation

First-order independent-input propagation is used where the required errors are available. Missing errors are not silently replaced by zero for full uncertainties. Examples:

- `sigma_vt = (4.74047/1000) * hypot(d*sigma_mu, mu*sigma_d)`.
- `sigma_delta_RV = hypot(sigma_RV_A, sigma_RV_B)`.
- `sigma_v3 = hypot(vt*sigma_vt, delta_RV*sigma_delta_RV)/v3` for positive v3.
- `sigma_vesc = (vesc/2)*hypot(sigma_M/M, sigma_s/s)`; a separately labelled partial distance/separation-only error is available if mass errors are incomplete.
- For a velocity ratio R, propagation accounts for the shared primary distance in the numerator and escape speed. With `f = vt^2/v^2`, relative error contributions are `(f+0.5)*sigma_d/d`, `sigma_rho/(2*rho)`, `sigma_M/(2*M)`, `vt*(4.74047*d/1000)*sigma_mu/v^2`, and (3D only) `delta_RV*sigma_delta_RV/v^2`, combined in quadrature and multiplied by R.
- Energy uncertainties are propagated through primitive inputs (component masses, distance, angular separation, angular motion and RV difference), accounting for their shared use in kinetic and binding energies when deriving total energy and energy ratio errors.

The software reports either **Inconclusive; projected nominal test** or **Insufficient data**, not a confirmed bound/unbound classification. The BinaryTool comparison retains the original BinaryTool values; differences may reflect changed stellar inputs as well as different motion estimates.

## Outputs

All scientific outputs default to the selected pair's `Plotter` subdirectory. File prefix `<stem>` is the historical source stem and normalized component name, joined by an underscore; whitespace and unsafe filename characters are removed/replaced. Repeated saves with the same prefix overwrite existing output files of the same name.

| Output | Content |
|---|---|
| `<stem>_plot.jpg` | Relative Cartesian positions, historical year colour scale, optional fits; SZM points highlighted (special green triangle near 2023.413, otherwise red cross) |
| `<stem>_theta_time.jpg` | Unwrapped PA versus epoch, weight-group markers, optional fits |
| `<stem>_rho_time.jpg` | Separation versus epoch, weight-group markers, optional fits |
| `<stem>_measurements.csv` | Measurement audit: source line, original/used PA, separation, errors, technique, aperture, nights, reference, weight factors and provenance, corrections and model-use flag |
| `<stem>_measurements.xlsx` | `RMC_input` and `Measurements` worksheets |
| `<stem>_analysis.csv` / `.xlsx` | Per-pair fit diagnostics, BIC, sample sizes, RMS, motion, covariance, baseline, correction indices, independent historical estimate |
| `<stem>_dynamics.csv` / `.xlsx` | Stellar inputs and provenance, physical parameters, uncertainties, criteria and warnings; XLSX includes BinaryTool comparison |
| `<stem>_hist_fulldata.txt` | Grouped human-readable report; omits unavailable entries, compares original BinaryTool values when present |

JPG plots are saved at 300 dpi. CSV files are UTF-8 with BOM; TXT is UTF-8. XLSX outputs are native ZIP/XML workbooks, without third-party spreadsheet libraries. `RMC_input` includes corrected epoch/PA/rho, nights, author/reference, aperture, method, numerical weight (L), and text Roman weight class (M); X/Y and magnitude columns are left blank. Preserve RMC formula columns when pasting. The audit's `used_in_selected_model` flag is defined for a single selected linear or quadratic model, not Both mode; consult model counts and configuration for other modes. The full machine-readable dynamics exports retain additional fields (including potential and total energy) even where the concise TXT omits them.

## Scientific limitations and verification

- Historical mean relative motion is not necessarily the instantaneous orbital velocity, particularly when curvature is present.
- Projected separation underestimates true spatial separation; 2D motion omits radial velocity. The resulting tests are conditional, not definitive binding classifications.
- Astrometric weights are approximations, not an exact reproduction of the USNO ORB6 procedure. The Hg=40 exception is specific to OCDSS. Uncertainty-based fitting may select a much smaller subset.
- The approximate precession correction uses rounded WDS coordinates and is not suitable as a universal correction for every historical measurement. Verify reference equinoxes and component identities.
- Inverse parallax can be unreliable for large fractional uncertainties; the program warns for primary fractional parallax error > 0.1. Independent error propagation omits external correlations and systematic uncertainties. Low-significance speed errors are approximate.
- RUWE, Gaia proper motions and source identities are contextual diagnostics; no automatic RUWE-based rejection or physical-membership classification is performed. Verify manually assigned parameters, especially for missing Gaia sources.
- Sparse observations can support a mathematical fit without establishing curvature or a reliable error estimate. The model suggestion is not an orbit determination. Published orbit visualization belongs to OrbitPlotter.
- The historical source files, IsoTool reports and BinaryTool reports are not rewritten. Existing generated reports may be replaced by a new save. Retain the original observations and relevant versioned outputs for reproducibility.

## OCDSS integration

Use PhotoAnalyzer, IsoTool and BinaryTool for the standard measurement and Gaia-based analysis. Use StarDataTool to investigate problematic stellar identifications and published stellar parameters, then enter justified values and provenance in HisTool where necessary. HisTool is the targeted historical follow-up tool, not a mandatory stage for every pair. Plotter remains a lightweight positional plotting tool, and OrbitPlotter remains separate for published orbital solutions.

Version: **0.4.2**, as declared in the supplied `histool.py`. This documentation describes the inspected source; no new execution or numerical validation was performed for this documentation pass.
