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
   --niter=45000 --stop=3 --multiscale --useaoflagger --mask_extended \
   --aoflagger-strategy=defaultMeerKAT_StokesQUV.lua \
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
For the UHF and L bands, experimental automated direction-dependent processing is available:

```python
python /<path>/lofar_facet_selfcal/facetselfcal.py -i <imageDD_yourtargetname> --auto --DDE --imsize=<imsize relevant to the DI extraction> <yourtarget_extracted.ms>
```

Note that the default pixel sizes are 1.8, 1.0, and 0.5 arcseconds for UHF-, L-, and S-bands, respectively. These can be overridden using `--pixelscale=<value in arcsec>`.

**Manual direction-dependent self-calibration example:**
```python
python /<path>/lofar_facet_selfcal/facetselfcal.py -i <imageDD_yourtargetname> --DDE \
   --imsize=<imsize relevant to the DI extraction> --avgfreqstep=2 --avgtimestep=2 \
   --forwidefield --noarchive --fitspectralpol=9 --solint-list="['1min','30min']" \
   --soltype-list="['scalarphase','scalarcomplexgain']" --soltypecycles-list=[0,1] \
   --smoothnessconstraint-list=[100.,100.] --channelsout=12 --niter=45000 --multiscale \
   --multiscale-start=0 --parallelgridding=4 --facetdirection=<directionstextfile> \
   --mask_extended <yourtarget_extracted.ms>
```

The averaging parameters `--avgfreqstep=2 --avgtimestep=2` depend on your bandwidth and time smearing, and may need to be adjusted or removed.

**Example of a basic directions file (plain text):**

```
#RA DEC 
106.9000292 50.0187607
107.3961523 50.1839203
108.0389647 50.1202813
```

The first line (header) is important and must match the number of columns. The columns are:
- **RA**: Right Ascension of the direction
- **DEC**: Declination of the direction

Optional columns are:
- **start**: Self-calibration cycle from which to include this direction (usually kept at `0`)
- **solints**: list of solution intervals
- **smoothness**: list of smoothness values
- **soltypelist_includedir**: boolean list that controls whether a direction is included in the solve

**Note:** At least two directions must be specified.

Example of an advanced directions file with per-direction control:

```
#RA DEC start solints smoothness soltypelist_includedir
106.9000292 50.0187607 0 ['1min','30min'] [100,100] [True,True]
107.3961523 50.1839203 0 ['1min','60min'] [100,150] [True,True]
108.0389647 50.1202813 0 ['2min','60min'] [100,100] [True,True]
```

When using this format:
- The command-line arguments `--solint-list` and `--smoothnessconstraint-list` are ignored in favor of the per-direction values specified in the file.
- The columns `solints`, `smoothness`, and `soltypelist_includedir` must have the same number of entries as `--soltype-list`.

**Controlling direction inclusion per solution type:**

The `soltypelist_includedir` column controls whether a direction is included in each solution type. For example:

```
107.3961523 50.1839203 0 ['1min','60min'] [100,150] [True,False]
```

This includes the direction in the `scalarphase` solve but excludes it from the `scalarcomplexgain` solve. When excluded, the direction is temporarily merged with the closest other direction within facetselfcal. If the soltypelist_includedir columns is not included in the directions file directions are always included.

**Note:** Setting all values to `False` for a given solution type is not allowed, as there would be nothing to solve.

### Old MeerKAT L-band observations
For older MeerKAT observations, if you download the SDP products, the data might not be fully calibrated; [for more information see here](https://skaafrica.atlassian.net/wiki/spaces/ESDKB/pages/338723406/SDP+pipelines+overview#History-and-Notes) for more information. This is relevant for observations before February 2020. These data can also be processed with facetselfcal, but this requires some additional steps involving a bandpass calibration and a flux-scale correction. These bandpass corrections should only be needed for old L-band observations, as UHF and S-band were not available before February 2020.

How to obtain a bandpass and flux-scale correction:
```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py -i imageDI_bandpass --bandpass --auto <yourbandpasscalibrator.ms>
```

This works automatically for the primary calibrators J1939-6342 and J0408-6545. The models for these calibrators will be set for L-band based on models provided [here](https://github.com/ska-sa/katsdpcal/tree/master/katsdpcal/conf/sky_models). The above step will produce one or more bandpass H5 correction/solution files named `bandpass_skyselfcalcycle000_<yourbandpasscalibrator.ms>.copy.avg.h5` or similar. This file will also contain the flux-scale correction. Multiple H5 files are produced in case the MS is time split (which happens if a non-regular time axis is present in the MS and the bandpass calibrator was observed multiple times). The one or more bandpass H5 files are input for the DI self-calibration step. To avoid clutter, it is easy to copy the bandpass H5 files to a separate directory, `/<path>/bandpass_h5/`.

Then you can proceed as follows with the DI self-calibration:
```python
python /<path>/lofar_facet_selfcal/facetselfcal.py -i <imageDI_yourtargetname> --auto \
   --preapplybandpassH5-list="['/<path>/bandpass_h5/*.h5']" <yourtarget.ms>
```
`--preapplybandpassH5-list` selects the bandpass correction H5 solution files. Multiple H5 files can be present, and the closest matching in time to the MS will be used with the wildcard pattern. This makes it easy if you have multiple MSs of your target field, where you can put all the bandpass H5 solutions in a specific location. It is also useful because if a bandpass calibrator was observed multiple times within an observing run, facetselfcal will produce multiple bandpass solutions and, by placing them all in a single location, it will pick the best matching one in time for you. You can also provide a list of individual H5 files or a single one if you want to force it to use a specific h5 bandpass solution file(s).