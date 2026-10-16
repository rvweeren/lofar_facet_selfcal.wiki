This page describes the concepts and options shared by all telescopes. For telescope-specific workflows, see the processing guides linked from [Home](Home).

***

## Using the facetselfcal Python functions

If facetselfcal is already installed in the Python path:
```python
from facetselfcal.main import *
```
If facetselfcal was downloaded or copied to a specific location `/<path>/lofar_facet_selfcal/` (for example, if you pulled the latest version from GitHub):
```python
import sys
sys.path.insert(1, "/<path>/lofar_facet_selfcal/")
from facetselfcal.main import *
```

***

## Basic direction-independent self-calibration settings

facetselfcal performs iterative self-calibration cycles. In each cycle, the following steps are executed:

1. Start from the original `DATA` column (this remains unchanged across all cycles).
2. Solve for the requested calibration effects against the current sky model (`MODEL_DATA`).
3. Solve the solution types in the order given in `--soltype-list`; each solution is pre-applied before the next one is solved (so later solves act as perturbations on top of earlier ones).
4. Apply all solutions to produce an updated `CORRECTED_DATA` column, and image it to obtain an improved sky model for the next cycle.

With each cycle the quality of `MODEL_DATA` improves, while `DATA` always remains the original data.

### Key control parameters

All parameter lists must have matching lengths, as entries are applied in order.

- `--soltype-list`  
  Ordered list of solution types to be solved for.  
  Example:
  `--soltype-list="['scalarphase','scalarcomplexgain']"`

- `--solint-list`
  Solution interval corresponding to each solution type.  
  Example:
  `--solint-list="['1min','30min']"`  
  Units can be `s`/`sec`, `min`, or `hr` (e.g. `'64s'`, `'20min'`, `'1hr'`). Alternatively, give a list of integers specifying the number of integrations (timesteps). Do not mix strings with units and integers in one list.

- `--smoothnessconstraint-list`  
  Frequency smoothness constraint (in MHz) for each solution type.  
  Example:
  `--smoothnessconstraint-list=[100.,150.]`  
  Solutions are computed per channel but constrained to vary smoothly over the specified frequency scale.

- `--nchan-list`  
  Number of channels per solution for each solution type (the frequency solution interval; default `1`, i.e. one solution per channel).  
  Example:
  `--nchan-list=[1,1]`

- `--soltypecycles-list`  
  Specifies the first self-calibration cycle (0-based) in which each solution type is enabled.  
  Example:
  `--soltypecycles-list=[0,2]`  
  This corresponds to:
  - Cycles 0–1: scalarphase  
  - Cycles ≥2: scalarphase followed by scalarcomplexgain  
    (with the scalarphase solution pre-applied)

### Antenna and direction reset controls

These are list-based controls with one entry per solution type, matched to the `--soltype-list` order.

- `--antennaconstraint-list`  
  Restricts which antennas are used in each solve step.  
  Use one entry per solve type, for example:
  `--antennaconstraint-list="['core',None,None]"`  
  Supported selector strings for LOFAR are:
  `superterp`, `core`, `corebutsuperterp`, `coreandfirstremotes`, `remote`, `closeremote`, `mediumremote`, `distantremote`, `all`, `international`, `closeinternational`, `distantinternational`, `alldutch`, `core-remote`, `coreandallbutmostdistantremotes`, `alldutchandclosegerman`, `alldutchbutnoST001`, `superstation`.  
  For MeerKAT, uGMRT, and ASKAP only `core`, `remote`, and `all` are available. No selectors are defined for the VLA.  
  Use `None` for solve steps where no antenna constraint is needed.

- `--resetsols-list`  
  Resets solved values for selected stations after a solve step:
  - phase-like terms are reset to `0.0`
  - amplitude-like terms are reset to `1.0`  
  The station selectors use the same strings as `--antennaconstraint-list`.  
  Example:
  `--resetsols-list="[None,'alldutch',None]"`

- `--resetdir-list`  
  Resets solved values for selected **directions** (for DDE solves):
  - phase-like terms are reset to `0.0`
  - amplitude-like terms are reset to `1.0`  
  This requires a user-defined `--facetdirections` file so direction indices are known.  
  Direction indices are zero-based.  
  Example:
  `--resetdir-list="[None,[1,4],None]"`  
  In this example, directions 1 and 4 are reset in the second solve step.

### Solution-based flagging (`--doflagging`)

`--doflagging=True` enables solution-based outlier flagging with **losoto** for gain-type solution tables.

What it does:

- Runs losoto `FLAG` operations on `amplitude000` (and optionally `phase000`) using smooth-RMS outlier detection.
- Uses:
  - `--flagslowamprms` for amplitude RMS threshold (default `7.0`)
  - `--flagslowphaserms` for phase RMS threshold (default `7.0`)
  - `--doflagslowphases` to include/exclude phase flagging.
- facetselfcal makes a backup of the H5 file before running the losoto flagging.

When it is applied:

- Intended for gain-like solves (for example `scalarcomplexgain`, `complexgain`, `amplitudeonly`, `scalaramplitude` and related diagonal/scalar combinations).
- Requires enough solution sampling (not a single-channel + single-time solution table), otherwise only plotting is done.

Important interactions:

- `--forwidefield` forces `--doflagging=False` and disables `--clipsolutions`.
- `--doflagging=True` is not supported for `fulljones`, `leakage`, or `leakageamplitude` solves.
- `--clipsolutions` is a separate amplitude-clipping mechanism (`--clipsolhigh`, `--clipsollow`) and is also disabled by `--forwidefield`.
- If `--restoreflags` is used, facetselfcal restores `FLAG` from `FLAG_BACKUP` before each solve cycle.

> [!WARNING]
> Solution-based flagging can create a feedback loop across self-calibration cycles: flagged visibilities reduce the data available for the next solve, which can make some solutions noisier or less stable, causing additional flagging in later cycles.  
> Monitor flagged fractions and solution plots per cycle, and consider relaxing or disabling `--doflagging` if you see progressive over-flagging.

### Cycle control

- `--start`  
  Index of the first self-calibration cycle. Use `0` (the default) for a fresh run.

- `--stop`  
  Index of the final self-calibration cycle. If not set (and `--start=0`), it defaults to `10`, unless a telescope-specific `--auto` mode sets a different value.  
  When restarting, set:
  `--start=<previous stop>`

### Common solution types

- `scalarphase`  
  Phase-only solution combining both polarizations  
  (XX & YY or RR & LL → single Stokes I correction).

- `scalarcomplexgain`  
  Combined amplitude and phase solution in Stokes I.

- `phaseonly`  
  Phase-only solution solved separately per polarization  
  (XX vs YY or RR vs LL).

- `complexgain`  
  Separate amplitude and phase solutions per polarization.

Recommendation:  
Prefer scalar solution types when the instrumental calibration is already adequate.  
Use per-polarization solutions only when necessary, for example, in case of:
- Differential Faraday rotation
- Missing or imperfect instrumental polarization terms

### Example configuration
```bash
--soltype-list="['scalarphase','scalarcomplexgain']" \
--solint-list="['1min','30min']" \
--smoothnessconstraint-list=[100.,150.] \
--soltypecycles-list=[0,2] \
--start=0 \
--stop=3
```
***

## Extraction of region of interest or splitting corrected data

### Extraction options in facetselfcal

There are **three options** for data extraction using `facetselfcal`:

1. **Square box centered on the FoV** (applies to both DI and DD):  
   Extracts a square box centered on the Field of View (phase center).

2. **Custom DS9 region** (applies to both DI and DD):  
   Extracts a region defined in a DS9 `.reg` file, which can be located anywhere in the FoV.

3. **Keep all data (DI only)**:  
   Keeps the full FoV but extracts the `CORRECTED_DATA` column. This is not available in DD mode.

The extract step produces a new Measurement Set. Because facetselfcal works on a copy of the input data by default, it is named `<yourtarget.ms>.copy.extracted` (or `<yourtarget.ms>.extracted` when `--skipbackup` is used). Sources outside the relevant area are subtracted from the visibilities, except for **option 3**. For **option 2**, the data are also phase-shifted to the center of the specified box.

In DD mode (options 1 or 2), the direction-dependent solution closest to the box center is applied to the extracted data, and the output is named `<yourtarget.ms>.copy.extracted_ddcor` instead. Use `--remove-outside-center-noddcor` if you do not want this solution applied. The name of the extracted Measurement Set is also written to `misc/extracted_ms.txt`, and the image size corresponding to the extracted region is printed in the terminal.

In practice, **option 2** is used most often: simply place a DS9 box around your science target.

### When does extraction happen?

Extraction is enabled with `--remove-outside-center --remove-outside-center-box=<option>` and always occurs **after** the final self-calibration cycle (`--stop=<number>`).  
For example, if you run with `--stop=3`, the extraction happens after cycle 3.

### Examples of how to use each option

1. **Square center box**:
```bash
--remove-outside-center --remove-outside-center-box=0.5
```
Extracts a `0.5° × 0.5°` box centered on the FoV.

2. **Custom DS9 region**:
```bash
--remove-outside-center --remove-outside-center-box=yoursquareboxds9.reg
```
Where `yoursquareboxds9.reg` is a DS9 region file in WCS coordinates defining a rectangular region.

3. **Keep all (DI only)**:
```bash
--remove-outside-center --remove-outside-center-box="keepall"
```
No sources are removed; this simply splits off the `CORRECTED_DATA` column.

### What can you do with the extracted MS?

Once you have created the extracted Measurement Set, you can:
- Perform another DI or DD `facetselfcal` cycle, or
- Directly image it with tools like WSClean or DDFacet.

### Examples

If you are happy with the self-calibration after 3 cycles, you can extract a region like this:
```bash
--remove-outside-center --remove-outside-center-box=yourbox.reg --start=3 --stop=3
```
This restarts from cycle 3 and immediately extracts using your specified region. Do **not** delete any previous self-calibration products, as they are needed for the restart.

Alternatively, you can continue self-calibration for more cycles before extracting:
```bash
--remove-outside-center --remove-outside-center-box=0.5 --start=3 --stop=5
```

Or extract from the beginning:
```bash
--remove-outside-center --remove-outside-center-box=0.5 --start=0 --stop=3
```
This is useful if you already know your intended extraction region in advance (in this case, `--start=0` can be omitted as it is the default).

***