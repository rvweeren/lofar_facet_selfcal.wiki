***

## Using the facetselfcal Python functions

If facetselfcal is already installed in the Python path:
```python
from facetselfcal.main import *
```
For facetselfcal downloaded/copied to a specific location `/<path>/lofar_facet_selfcal/` (for example, if you pulled the latest version from GitHub):
```python
import sys
sys.path.insert(1, "/<path>/lofar_facet_selfcal/")
from facetselfcal.main import *
```

***

## Basic direction-independent self-calibration settings

facetselfcal performs iterative self-calibration cycles. In each cycle, the following steps are executed:

1. Start from the original DATA (this remains unchanged across all cycles).
2. Apply the current sky model (MODEL_DATA) and solve for the requested calibration effects.
3. Pre-apply each solution in sequence, progressively perturbing the model.
4. Produce an updated CORRECTED_DATA at the end of the cycle.

With each cycle, the quality of MODEL_DATA improves, while DATA always remains the original measurement set.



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
  Units can be sec, min, hr, or an integer specifying the number of integrations.

- `--smoothnessconstraint-list`  
  Frequency smoothness constraint (in MHz) for each solution type.  
  Example:
  `--smoothnessconstraint-list=[100.,150.]`  
  Solutions are computed per channel but constrained to vary smoothly over the specified frequency scale.

- `--soltypecycles-list`  
  Specifies the first self-calibration cycle (0-based) in which each solution type is enabled.  
  Example:
  `--soltypecycles-list=[0,2]`  
  This corresponds to:
  - Cycles 0–1: scalarphase  
  - Cycles ≥2: scalarphase followed by scalarcomplexgain  
    (with the scalarphase solution pre-applied)



### Cycle control

- `--start`  
  Index of the first self-calibration cycle. Use 0 for a fresh run.

- `--stop`  
  Index of the final self-calibration cycle.  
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
Prefer scalar solution types when instrumental calibration is already adequate.  
Use per-polarization solutions only when necessary, for example:
- Differential Faraday rotation
- Missing or imperfect instrumental polarization terms

### Example configuration
```python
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

The extract step produces a new `<MS basename>.extracted` Measurement Set. Sources outside the relevant area are removed from the visibilities, except for **option 3**. For **option 2**, the data are also phase-shifted to the center of the specified box. In DD mode (options 1 or 2), the nearest direction-dependent calibration solution is applied to the extracted region.

In practice, **option 2** is most often used — simply place a DS9 box around your science target.

### When does extraction happen?

Extraction always occurs **after** the self-calibration `--stop=<number>` cycle and if `--remove-outside-center --remove-outside-center-box=<option>` is included.  
For example, if you run with `--stop=3`, the extract will happen after cycle 3.

### Examples of how to use each option

1. **Square center box**:
```python
--remove-outside-center --remove-outside-center-box=0.5
```
Extracts a `0.5° × 0.5°` box centered on the FoV.

2. **Custom DS9 region**:
```python
--remove-outside-center --remove-outside-center-box=yoursquareboxds9.reg
```
Where `yoursquareboxds9.reg` is a DS9 region file in WCS coordinates defining a rectangular region.

3. **Keep all (DI only)**:
```python
--remove-outside-center --remove-outside-center-box="keepall"
```
No sources are removed; this simply splits off the `CORRECTED_DATA` column.

### What can you do with the `<MS basename>.extracted` MS?

Once you've created the `<MS basename>.extracted` Measurement Set, you can:
- Perform another DI or DD `facetselfcal` cycle, or
- Directly image it with tools like WSClean or DDFacet.

### Examples

If you are happy with the self-calibration after 3 cycles, you can extract a region like this:
```python
--remove-outside-center --remove-outside-center-box=yourbox.reg --start=3 --stop=3
```
This restarts from cycle 3 and immediately extracts using your specified region. Do **not** delete any previous self-cal products.

Alternatively, you can continue self-calibration for more cycles before extracting:
```python
--remove-outside-center --remove-outside-center-box=0.5 --start=3 --stop=5
```

Or extract from the beginning:
```python
--remove-outside-center --remove-outside-center-box=0.5 --start=0 --stop=3
```
This is useful if you already know your intended extraction region in advance (in this case, `--start=0` can be omitted as it is the default).

***