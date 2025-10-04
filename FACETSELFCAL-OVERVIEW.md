***

## Using the facetselfcal Python functions

If facetselfcal is already installed in the Python path:
```
from facetselfcal.main import *
```
For facetselfcal downloaded/copied to a specific location `/<path>/lofar_facet_selfcal/`: 

(for example if you pulled the latest version from GitHub)
```
import sys
sys.path.insert(1, "/<path>/lofar_facet_selfcal/")
from facetselfcal.main import *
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

The extract step produces a new `<MS basename>.subtracted` Measurement Set. Sources outside the relevant area are removed from the visibilities, except from **option 3**. For **option 2**, the data are also phase-shifted to the center of the specified box. In DD mode (options 1 or 2), the nearest direction-dependent calibration solution is applied to the extracted region.

In practice, **option 2** is most often used — simply place a DS9 box around your science target.

### When Does Extraction Happen?

Extraction always occurs **after** the self-calibration `--stop=<number>` cycle and if `--remove-outside-center --remove-outside-center-box=<option>` is included.  
For example, if you run with `--stop=3`, the extract will happen after cycle 3.

### Examples of How to Use Each Option

1. **Square center box**:
```
--remove-outside-center --remove-outside-center-box=0.5
```
Extracts a `0.5° × 0.5°` box centered on the FoV.

2. **Custom DS9 region**:
```
--remove-outside-center --remove-outside-center-box=yoursquareboxds9.reg
```
Where `yoursquareboxds9.reg` is a DS9 region file in WCS coordinates defining a rectangular region.

3. **Keep all (DI only)**:
```
--remove-outside-center --remove-outside-center-box="keepall"
```
No sources are removed; this simply splits off the `CORRECTED_DATA` column.

### What Can You Do with the `<MS basename>.subtracted` MS?

Once you've created the `<MS basename>.subtracted` Measurement Set, you can:
- Run another DI or DD `facetselfcal` cycle,
- Or directly image it with tools like `WSClean` or `DDFacet`.

### Examples

If you are happy with the self-calibration after 3 cycles, you can extract a region like this:
```
--remove-outside-center --remove-outside-center-box=yourbox.reg --start=3 --stop=3
```
This restarts from cycle 3 and immediately extracts using your specified region. Do **not** delete any previous self-cal products.

Alternatively, you can continue selfcal for more cycles before extracting:
```
--remove-outside-center --remove-outside-center-box=0.5 --start=3 --stop=5
```

Or extract from the beginning:
```
--remove-outside-center --remove-outside-center-box=0.5 --start=0 --stop=3
```
This is useful if you already know your intended extraction region in advance (in this case, `--start=0` could be left out as it is the default).

