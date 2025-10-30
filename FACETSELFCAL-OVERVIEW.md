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

## Extraction of region of interest or splitting corrected data

### Extraction options in facetselfcal

There are **three options** for data extraction using `facetselfcal`:

1. **Square box centered on the FoV** (applies to both DI and DD):  
   Extracts a square box centered on the Field of View (phase center).

2. **Custom DS9 region** (applies to both DI and DD):  
   Extracts a region defined in a DS9 `.reg` file, which can be located anywhere in the FoV.

3. **Keep all data (DI only)**:  
   Keeps the full FoV but extracts the `CORRECTED_DATA` column. This is not available in DD mode.

The extract step produces a new `<MS basename>.subtracted` Measurement Set. Sources outside the relevant area are removed from the visibilities, except for **option 3**. For **option 2**, the data are also phase-shifted to the center of the specified box. In DD mode (options 1 or 2), the nearest direction-dependent calibration solution is applied to the extracted region.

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

### What can you do with the `<MS basename>.subtracted` MS?

Once you've created the `<MS basename>.subtracted` Measurement Set, you can:
- Run another DI or DD `facetselfcal` cycle, or
- Directly image it with tools like `WSClean` or `DDFacet`.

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

## MeerKAT data reduction

For MeerKAT data reduction, the starting point is the SDP calibrated products. As a first step, you need to split off the target field data. This can be done with the CASA `split()` task or using the facetselfcal function:

```python
from facetselfcal.main import *
split_multidir_ms('yourSPDcalibrated.ms')
```
This will produce measurement sets for all fields contained in the multi-source MS. The target field MS can then be self-calibrated with facetselfcal. The self-calibration usually consists of two main steps: direction-independent (DI) self-calibration and direction-dependent (DD) self-calibration. It is often beneficial to use the extract option after the DI self-calibration to reduce the field of view for DD self-calibration in order to speed up the processing. The extent to which the field of view can be reduced can differ significantly between fields and the observed frequency band.

### Direction-independent self-calibration
For the UHF and L bands, automated processing is available (for S-band see the manual example further below)

```python
python /<path>/lofar_facet_selfcal/facetselfcal.py -i <imageDI_yourtargetname> --auto <yourtarget.ms>
```

You can pass more than one target-field MS, provided that the pointing/phase centers are identical. You can combine the above with the extract option if you already know the required box size (see the [extraction section](#extraction-options-in-facetselfcal)). For example:

```python
python /<path>/lofar_facet_selfcal/facetselfcal.py -i <imageDI_yourtargetname> --auto --remove-outside-center --remove-outside-center-box=2.5 <yourtarget.ms>
```

If you don't know the extraction box size beforehand, you can visually determine it from the last image produced by the self-calibration (i.e. `imageDI_yourtargetname-003-MFS-image.fits`). Then restart as:

```python
python /<path>/lofar_facet_selfcal/facetselfcal.py -i <imageDI_yourtargetname> --auto --remove-outside-center --remove-outside-center-box=<value in degrees> --start=3 --stop=3 <yourtarget.ms>
```

Other options like using a DS9 region file or the `keepall` option are also possible (see the [extraction section](#extraction-options-in-facetselfcal)). The `keepall` option is relevant if you want to carry out DD self-calibration on the full field of view. You can also add more selfcal cycles for example by putting `--start=3 --stop=5`.

**Manual direction-independent self-calibration example:**

A manual DI self-calibration for a 4K SDP-processed Measurement Set might look like:

```python
python /<path>/lofar_facet_selfcal/facetselfcal.py -i <imageDI_yourtargetname> --forwidefield --noarchive \
   --fitspectralpol=9 --solint-list="['1min']" --soltype-list="['scalarphase']" \
   --soltypecycles-list=[0] --smoothnessconstraint-list=[100.] --imsize=12000 --channelsout=12 \
   --niter=45000 --stop=3 --multiscale --useaoflagger --aoflagger-strategy=defaultMeerKAT_StokesQUV.lua \
   --multiscale-start=0 --parallelgridding=2 --msinnchan=3576 --msinstartchan=80 \
   --avgfreqstep=2 <yourtarget.ms>
```

This is similar to what `--auto` does, but you may need to adjust the following parameters based on your Measurement Set and frequency band:

- `--msinnchan=3576`: Number of channels to keep (after removing edge channels and before any averaging).
- `--msinstartchan=80`: Number of channels to skip at the start (removes first 80 channels).
- `--avgfreqstep=2`: Frequency averaging factor (e.g., 2 means every two channels are averaged).

Choose these values depending on whether your data is already averaged, which edge channels were removed, and the observed frequency band. For full field-of-view DI self-calibration, keeping the data at 2K channel resolution is recommended. 4K is also fine but will require more processing time and disk space. Using only 1K channels may introduce bandwidth smearing for wide-field processing. If these parameters are not set, no averaging or channel removal is applied by default.

**Band-specific suggestions:**

- S + L-band: `--smoothnessconstraint-list=[100.]`
- UHF-band: `--smoothnessconstraint-list=[50.]`
- UHF + L-band: `--channelsout=12`
- S-band: `--channelsout=8`

The pixel scale is determined automatically, but you can set it manually with `--pixelscale=<value in arcsec>` if needed.

### Direction-dependent self-calibration
For the UHF and L bands, experimental automated processing is available.

```python
python /<path>/lofar_facet_selfcal/facetselfcal.py -i <imageDD_yourtargetname> --auto --DDE --imsize=<imsize relevant to the DI extraction> <yourtarget_extracted.ms>
```
