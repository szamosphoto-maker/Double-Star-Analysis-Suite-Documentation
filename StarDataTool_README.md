# StarDataTool v0.9.6

Multi-catalogue stellar identification, cross-matching and data retrieval for the OCDSS workflow. StarDataTool supplements IsoTool and BinaryTool with published stellar parameters, historical catalogue identifiers, radial velocities, variability information and multiple-system data. It can also investigate components without a Gaia DR3 identifier. It does not automatically replace stellar parameters or establish gravitational binding.

## Requirements

* Python 3.11 recommended (source uses modern Python syntax).
* `astropy`, `astroquery`, `requests`; `matplotlib` for optional plots.
* Tkinter for the graphical interface and interactive folder selection.
* Internet access to remote astronomical services.
* Alternatively, the standalone Windows `StarDataTool.exe` can be used without a separate Python installation.

```bash
python -m pip install astropy astroquery requests matplotlib
```

The GUI source is `StarDataTool\_GUI.py`; `stardatatool.py` provides the same retrieval engine with a CLI default entry point. No external local catalogue database is required. The initial working folder is `D:\\Astro\\Isotool\\output` when available (GUI otherwise uses the home directory).

## Operating modes

|Mode|Input|Purpose|
|-|-|-|
|Batch|Working directory containing IsoTool stellar TXT files|Retrieve data for unique stars|
|Individual — stellar files|Selected stellar TXT files from one folder|Targeted retrieval or retry|
|Individual — manual identifier|Catalogue identifier, e.g. `TYC 3168-1714-1`|Resolve a star and investigate its Gaia DR3 counterpart|
|Missing component|BinaryTool `\*\_fulldata.txt` with exactly one valid Gaia DR3 ID|Reconstruct the missing component's position and search catalogues|
|Coordinate search|RA, Dec in degrees, decimal epoch, radius in arcsec|Identify catalogue candidates around a specified position|

### Launch examples

```bash
python StarDataTool\_GUI.py
python stardatatool.py --output "D:/Astro/Isotool/output"
python stardatatool.py "TYC 3168-1714-1" --output "D:/Astro/Isotool/output"
python stardatatool.py --stellar-file "star.txt" --output "D:/Astro/Isotool/output"
python stardatatool.py --missing "pair\_fulldata.txt" --radius 5 --output "D:/Astro/Isotool/output"
python stardatatool.py --coordinates 316.7 38.5 --epoch 2022.57 --radius 5 --output "D:/Astro/Isotool/output"
```

Without `--output`, the CLI opens a folder chooser. The default coordinate epoch is 2000.0; the default identification radius is 5 arcsec (allowed range greater than zero and at most 120 arcsec). The GUI provides progress, query logs and a reuse option for completed stellar-file queries.

## Input formats

IsoTool stellar TXT files are tab-separated records with group, parameter and value in the first three columns. The reader uses `DR3 / Source\_ID`, `DR3 / RA (deg)`, `DR3 / DEC (deg)`, `DR3 / pmRA`, `DR3 / pmDEC`, `DR3 / RUWE` and `SIMBAD / MAIN\_ID`. If Gaia coordinates are unavailable, it attempts `SIMBAD / RA` and `SIMBAD / DEC` in sexagesimal format. Gaia positions are treated as J2016.0 and SIMBAD fallback positions as J2000.0. Batch discovery is non-recursive and deduplicates by Gaia ID or, where no ID exists, identifier aliases.

BinaryTool pair reports use colon-separated fields: `WDS ID`, `Discoverer`, `Components`, `Gaia DR3 Source\_ID A`, `Gaia DR3 Source\_ID B`, `Epoch`, `PA (deg)`, `Separation (arcsec)`. Optional `PA error (deg)`, `Separation error (arcsec)` and `Delta mag` are retained in the search metadata. Exactly one component must have a valid Gaia ID; separation must be positive. Duplicate IDs must be resolved upstream rather than treated as a missing component.

## Catalogue services

General retrieval includes SIMBAD identifiers and parent/child/sibling relations, Sesame name resolution, Gaia DR3 FLAME/GSP-Phot and GSP-Spec, Hipparcos 1997/2007 and Input Catalogue, Tycho-2, TDSC, Pulkovo RV, UCAC4, PPMXL, APOGEE DR17, GALAH DR3, RAVE DR6, LAMOST DR7, TESS TIC (MAST), GCVS, ASAS-SN, AAVSO VSX (API and VizieR), SB9, MSC and StarHorse masses.

Identification searches additionally include Gaia DR3 (`I/355/gaiadr3`), Gaia DR2, 2MASS, Pan-STARRS DR1, GSC 2.3 and USNO-B1.0, as well as Hipparcos, Tycho-2, UCAC4, PPMXL, SIMBAD and TDSC.

TDSC sources: `I/276/catalog`, `I/276/supplem`, `I/276/notes`, `I/350/tyc2tdsc`. The merged table is not treated as independently verified component coordinates. TDSC records can include historical PA, separation, component designations, BT/VT photometry, uncertainties, proper motion and notes.

### Server configuration and reliability

* VizieR: `vizier.idia.ac.za`, then `vizier.cfa.harvard.edu` on failure.
* SIMBAD: `simbad.idia.ac.za`, then `simbad.cfa.harvard.edu` on failure.
* Gaia TAP: Heidelberg ARI, then AIP; direct ESA Gaia TAP is disabled (`ENABLE\_ESA\_GAIA=False`).
* NASA HEASARC provides alternative Hipparcos/Tycho retrieval.
* Remote calls run in isolated subprocesses with temporary JSON request/response files and a hard 20-second timeout per attempt; several underlying requests use 15-second timeouts.
* A successful empty response is distinct from a service failure. Audit statuses include `OK`, `NO DATA`, `NO MATCH`, `INCOMPLETE`, `RETRY`, `UNAVAILABLE`, `SKIPPED`.
* GUI reuse checks that the saved reference matches the current input and reuses completed responses; incomplete or unavailable queries are retried. Manual and identification searches do not use this cache option.

## Identification and astrometric methods

### Proper-motion propagation

For known proper motions in mas/yr, the approximate coordinate transformation from epoch t0 to t is:

```
RA(t)  = RA(t0)  + pmRA \* (t - t0) / (3600000 \* cos(Dec))
Dec(t) = Dec(t0) + pmDec \* (t - t0) / 3600000
```

Coordinates are in degrees and RA is wrapped to 0–360 degrees. Both proper-motion components and a known reference epoch are needed for meaningful propagation; the implementation avoids the near-pole singularity at absolute declination >= 89.9 degrees. This is a linear approximation, not a full space-motion model.

### Missing component search

The known Gaia source is retrieved by exact ID via VizieR and propagated from J2016.0 to the measurement epoch. The code requires its coordinates and both proper-motion components. It calculates the unknown position using the spherical directional offset with measured position angle theta and angular separation rho. If B is the known anchor, theta is reversed by 180 degrees.

For anchor longitude alpha and latitude delta, with theta and rho in radians:

```
delta2 = asin(sin(delta)\*cos(rho) + cos(delta)\*sin(rho)\*cos(theta))
alpha2 = alpha + atan2(sin(theta)\*sin(rho)\*cos(delta),
                      cos(rho)-sin(delta)\*sin(delta2))
```

The resulting coordinate is searched in the configured catalogues. The known Gaia anchor is flagged rather than presented as the missing component; possible anchor/blend candidates are also flagged. No approximate WDS coordinate is substituted if the Gaia anchor cannot be resolved. TDSC searches may additionally use the WDS ID and TDSC notes. Measurement uncertainties are retained but are not used to derive a formal search covariance or an adaptive radius.

### Manual catalogue identifier

Recognized native routes include TYC, TDSC with component, Gaia DR3/DR2, HIP, UCAC4, 2MASS, GSC and HD. TYC searches prioritize TDSC main/supplement before Tycho-2. The native record must be unique; TYC/TDSC requests without verified component coordinates stop rather than fall back to potentially unresolved system coordinates. Other names may use Sesame with assumed J2000 coordinates and unknown proper motion. SIMBAD supplies aliases and hierarchy context.

A native exact Gaia DR3 reference is accepted directly. Otherwise a dedicated Gaia DR3 cone search is performed in manual mode before FLAME retrieval. The cone radius is max(5 arcsec, separation of propagated J2016 and J2000 positions + 5 arcsec). Candidates are ranked by angular distance. Positional acceptance requires:

* A native reference with known epoch and both proper motions, away from the pole.
* Exactly one candidate within 1.5 arcsec.
* Candidate offset at J2016 <= 0.5 arcsec and back-propagated reference-epoch offset <= 0.5 arcsec.
* Consistency with any known Gaia DR3 alias; a known multiple-system parent additionally requires a matching alias.

Results are `MATCH`, `AMBIGUOUS`, `NO MATCH` or `UNAVAILABLE`. Candidate IDs and offsets are retained; ambiguous IDs are not adopted. If no unique ID remains, FLAME queries are skipped while other catalogue retrieval continues. Existing stellar-file modes use their supplied identity rather than this dedicated manual cone search.

TDSC native coordinates currently use the parsed EpRA/EpDE or EpRA1990/EpDE1990 fields as coordinate epochs and normalize separate epochs with proper motion. This interpretation must be verified against catalogue documentation before using it for high-precision component identification; observation epoch and coordinate reference epoch need not be equivalent.

## Stellar data and outputs

The retrieval engine retains source provenance, catalogue IDs, component/system scope, matching status, values, units, symmetric or asymmetric uncertainties, quality flags and references when available. FLAME GSP-Phot and GSP-Spec are kept separately, with published masses, radii, luminosities, ages, flags and available astrophysical parameters. Photometry, astrometry, RV, variability, published component masses and orbital/hierarchy records are grouped in the report. Values are not automatically averaged or selected for IsoTool.

Under the selected working folder:

```
StarDataTool/
  <sanitized stellar identifier>/
    Stellar\_report.txt
    Stellar\_data.csv
    Raw\_data.json
    Hierarchy.jpg          # when MSC hierarchy is available
    RV\_curve.jpg           # when suitable APOGEE visits are available
  Identification/
    <pair or coordinate identifier>/
      Search\_report.txt
      Candidates.csv
      Raw\_data.json
```

* `Stellar\_report.txt`: readable grouped report, manual Gaia ID/status and candidates where applicable, and unavailable-source summary.
* `Stellar\_data.csv`: normalized parameter rows, including `Data\_group`, `Component`, `Solution\_ID`, `Value\_numeric`, `star\_id`, `catalogue`, `table`, `catalogue\_id`, `scope`, `match`, `separation\_arcsec`, `coordinate\_epoch`, observation dates/IDs, `parameter`, `value`, errors, `unit`, `reference`, `quality`, `origin`, `status`, `detail` and original source-field information.
* `Raw\_data.json`: reference context, raw catalogue replies, audit and extracted records (or identification candidates and anchor metadata). Used by the stellar-file retry mechanism.
* `Candidates.csv`: catalogue, table, identifier, RA/Dec, epoch, target and anchor offsets, proper motion, parallax, magnitude, status and TDSC details.
* `Hierarchy.jpg`: catalogue MSC hierarchy, not independently verified.
* `RV\_curve.jpg` (or numbered files): APOGEE DR17 RV versus JD minus 2450000, at least three visits per catalogue ID; flagged or unknown RV quality uses open markers. Both plot types use 160 dpi.

Repeated runs to the same target path overwrite the main report files. Preserve previous outputs separately if required for reproducibility. Import Gaia IDs as text in spreadsheets to avoid precision loss.

## OCDSS integration and limitations

Use after IsoTool/BinaryTool for problematic or multiple stars, high RUWE, missing Gaia counterparts and independent published parameter checks. A verified manual Gaia ID may be transferred to the original measurement after review and the scientific analysis rerun. Use HisTool separately for historical dynamics. StarDataTool does not edit the original measurement workbook or automatically change IsoTool masses.

Catalogue adapters and external schemas may change; a missing result does not prove a star is absent. Cross-identifications and model parameters require human review, especially for unresolved systems. Position-only matches can be ambiguous, non-Gaia coordinate offsets may compare different epochs, and cone indexing may use J2000. Back-propagation is a consistency check, not independent evidence. Catalogue compilations may reuse measurements; colours are not dereddened. A model mass for an unresolved target is not necessarily a component or subsystem mass. No orbital fit or binding calculation is performed.

## Windows executable build (optional)

Example using PyInstaller, with the GUI entry point:

```bash
python -m pip install pyinstaller
pyinstaller --clean --noconfirm --onefile --windowed --name StarDataTool --collect-all astroquery --collect-all astropy --collect-all pyvo StarDataTool\_GUI.py
```

The executable is created in `dist/`. The source and executable are intended to use the same file-based worker protocol. The build command is an example, not a validation of the executable in a new environment.

