## Processing MeerKAT Data with facetselfcal

For MeerKAT data reduction, the starting point is the SDP-calibrated products. As a first step, you need to split off the target field data. This can be done with the CASA `split()` task or using the facetselfcal function:

```python
from facetselfcal.main import *
split_multidir_ms('yourSDPcalibrated.ms')
```

If you downloaded facetselfcal to a specific location (e.g., from GitHub):

```python
import sys
# Update the path to your local directory
sys.path.insert(1, "/<path>/lofar_facet_selfcal/")
from facetselfcal.main import *
split_multidir_ms('yourSDPcalibrated.ms')
```

This produces a Measurement Set for each field in the multi-source MS. The target field MS can then be self-calibrated with facetselfcal. The self-calibration usually consists of two main steps: direction-independent (DI) self-calibration and direction-dependent (DD) self-calibration. It is often beneficial to use the extract option after the DI self-calibration to reduce the field of view for DD self-calibration in order to speed up the processing. The extent to which the field of view can be reduced can differ significantly between fields and the observed frequency band.

**Input MS requirements:** facetselfcal can only work with Measurement Sets that contain all four correlations/polarizations: `XX, XY, YX, YY` or `RR, RL, LR, LL`. If the data contain only two polarizations (`XX, YY` or `RR, LL`), it might be possible to convert them back to a four-polarization set using [`fix_twopol_ms.py`](https://github.com/rvweeren/lofar_facet_selfcal/blob/main/submods/fix_twopol_ms.py). Measurement Sets averaged with CASA have also been known to cause issues, so avoid CASA averaging where possible. Similarly, using CASA `split()` with `keepflags=False` will likely result in a non-regular baseline-time grid, so this should also be avoided.

For telescope-specific defaults and automatic behavior, see [Defaults and automatic behavior (MeerKAT)](#defaults-and-automatic-behavior-meerkat). For generic extraction behavior and list-based calibration controls, see [FACETSELFCAL-OVERVIEW](FACETSELFCAL-OVERVIEW).

### Direction-independent self-calibration
For the UHF and L bands, automated processing is available (for S-band, see the manual example further below):

```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py -i <imageDI_yourtargetname> --auto <yourtarget.ms>
```

You can pass more than one target-field MS, provided that the pointing/phase centers are identical. You can combine the above with the extract option if you already know the required box size (see the [extraction section](FACETSELFCAL-OVERVIEW#extraction-options-in-facetselfcal)). For example:

```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py -i <imageDI_yourtargetname> --auto --remove-outside-center --remove-outside-center-box=2.5 <yourtarget.ms>
```

If you don't know the extraction box size beforehand, you can determine it visually from the last image produced by the self-calibration (e.g. `fits_images/imageDI_yourtargetname_003-MFS-image.fits`; with `--auto` the DI run stops after cycle 3 by default). Then restart as:

```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py -i <imageDI_yourtargetname> --auto --remove-outside-center --remove-outside-center-box=<value in degrees> --start=3 --stop=3 <yourtarget.ms>
```

Other options, like using a DS9 region file or the `keepall` option, are also possible (see the [extraction section](FACETSELFCAL-OVERVIEW#extraction-options-in-facetselfcal)). The `keepall` option is relevant if you want to carry out DD self-calibration on the full field of view. You can also add more self-calibration cycles, for example with `--start=3 --stop=5`.

**Manual direction-independent self-calibration example:**

A manual DI self-calibration for a 4K SDP-processed Measurement Set might look like:

```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py -i <imageDI_yourtargetname> --forwidefield --noarchive \
   --fitspectralpol=9 --solint-list="['1min']" --soltype-list="['scalarphase']" \
   --soltypecycles-list=[0] --smoothnessconstraint-list=[100.] --imsize=12000 --channelsout=12 \
   --niter=45000 --stop=3 --multiscale --aoflagger --mask-extended \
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
For the UHF and L bands, experimental automated direction-dependent processing is available (`--imsize` must be set; the image size of the extracted region is printed in the terminal after extraction):

```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py -i <imageDD_yourtargetname> --auto --DDE --imsize=<imsize relevant to the DI extraction> <yourtarget.ms>.copy.extracted
```

#### How automatic DD direction selection works with `--auto --DDE` (MeerKAT)

If you run DD with `--auto --DDE` and do not provide a direction file, facetselfcal selects directions automatically each self-calibration cycle.

In short, it does this per cycle:

1. Uses the current DD image (`fits_images/<imagename>_XXX-MFS-image.fits`) as input.
2. Builds three calibration-error maps (small/medium/large scales).
3. Detects candidate artifact regions on each map and merges those catalogs.
4. Removes nearby duplicates, keeps the brightest candidates, and limits the total number of directions.
5. Applies a MeerKAT flux-based filter (band/cycle dependent) so very faint candidates are dropped.
6. Writes a directions file used for that cycle.

Current MeerKAT cycle behavior in auto-DD is progressively more permissive (more directions and smaller separation), e.g.:
- cycle 0: up to 3 directions
- cycle 1: up to 6 directions
- cycle 2: up to 10 directions
- cycle >=3: up to 15 directions

The minimum peak-flux filtering is frequency dependent and stricter/looser by band (S, L, UHF) and cycle.

Output products from this automatic direction finder are written to:
- `directions/directions_XXX.txt` (facetselfcal directions file)
- `facet_regions/directions_XXX.reg` (DS9 region visualization)
- `errormaps_dd/` and `plots/` (diagnostic maps and plots)

If too few valid directions remain after filtering, facetselfcal cannot continue DD auto-direction solving and you should provide a manual directions file via `--facetdirections`.

Note that the default pixel sizes are 1.8, 1.0, and 0.5 arcseconds for UHF-, L-, and S-bands, respectively. These can be overridden using `--pixelscale=<value in arcsec>`.

**Manual direction-dependent self-calibration example:**
```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py -i <imageDD_yourtargetname> --DDE \
   --imsize=<imsize relevant to the DI extraction> --avgfreqstep=2 --avgtimestep=2 \
   --forwidefield --noarchive --fitspectralpol=9 --solint-list="['1min','30min']" \
   --soltype-list="['scalarphase','scalarcomplexgain']" --soltypecycles-list=[0,1] \
   --smoothnessconstraint-list=[100.,100.] --channelsout=12 --niter=45000 --multiscale \
   --multiscale-start=0 --parallelgridding=4 --facetdirections=<directionstextfile> \
   --mask-extended <yourtarget.ms>.copy.extracted
```

The averaging parameters `--avgfreqstep=2 --avgtimestep=2` depend on your bandwidth and time smearing, and may need to be adjusted or removed.

Here `<yourtarget.ms>.copy.extracted` stands for the extracted Measurement Set produced by the DI step; its exact name is written to `misc/extracted_ms.txt` (see the [extraction section](FACETSELFCAL-OVERVIEW#extraction-options-in-facetselfcal)).

**Example of a basic directions file (plain text):**

```
#RA DEC
106.9000292 50.0187607
107.3961523 50.1839203
108.0389647 50.1202813
```

The first line (header) is required and must match the number of columns. The columns are:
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

This includes the direction in the `scalarphase` solve but excludes it from the `scalarcomplexgain` solve. When excluded, the direction is temporarily merged with the closest other direction within facetselfcal. If the `soltypelist_includedir` column is not present in the directions file, all directions are always included.

**Note:** Setting all values to `False` for a given solution type is not allowed, as there would be nothing to solve.

### Old MeerKAT L-band observations
For older MeerKAT observations, the SDP products might not be fully calibrated; [for more information see here](https://skaafrica.atlassian.net/wiki/spaces/ESDKB/pages/338723406/SDP+pipelines+overview#History-and-Notes). This is relevant for observations before February 2020. These data can also be processed with facetselfcal, but this requires some additional steps involving a bandpass calibration and a flux-scale correction. These bandpass corrections should only be needed for old L-band observations, as UHF and S-band were not available before February 2020.

How to obtain a bandpass and flux-scale correction:
```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py -i imageDI_bandpass --bandpass --auto <yourbandpasscalibrator.ms>
```

This works automatically for the primary calibrators J1939-6342 and J0408-6545. The models for these calibrators will be set for L-band based on models provided [here](https://github.com/ska-sa/katsdpcal/tree/master/katsdpcal/conf/sky_models). The above step will produce one or more bandpass H5 correction/solution files named `bandpass_skyselfcalcycle000_<yourbandpasscalibrator.ms>.copy.avg.h5` or similar. This file will also contain the flux-scale correction. Multiple H5 files are produced in case the MS is time split (which happens if a non-regular time axis is present in the MS and the bandpass calibrator was observed multiple times). The one or more bandpass H5 files are input for the DI self-calibration step. To avoid clutter, copy the bandpass H5 files to a separate directory, e.g. `/<path>/bandpass_h5/`.

### Combining multiple bandpass solutions (optional)
If multiple bandpass H5 solution files were produced (e.g. because the bandpass calibrator was observed multiple times), you can optionally merge them into a single solution file with the `merge_bandpass.py` helper script before using it in the DI step:

```bash
python /<path>/lofar_facet_selfcal/submods/merge_bandpass.py merged_output.h5 bandpass_solution1.h5 bandpass_solution2.h5 ... bandpass_solutionN.h5 --phase-from-first
```

This averages the amplitudes of all the input solutions in the output, while `--phase-from-first` copies the phase solutions from the first input file and only merges phases for antennas that are missing there (useful because phases can be less stable to average across observations, while amplitudes/bandpass shapes tend to be more repeatable). The merged file can then be placed in `/<path>/bandpass_h5/` and referenced with `--preapplybandpassH5-list` (pointing directly to the file rather than using a wildcard).

The script combines the `phase000` and `amplitude000` soltabs over the union of antennas from all inputs, keeping polarizations independent, and weights each input by its number of time slots. Phases are referenced to a common antenna, amplitudes are combined independently, and flags are handled per antenna/frequency/polarization. The output contains two time slots at the global minimum and maximum of the input times.

For the full list of options (e.g. `--method {average,median}`, `--reference-antenna`, `--flag-policy {any,all}`, `--amplitude-from-first`), see:
```bash
python /<path>/lofar_facet_selfcal/submods/merge_bandpass.py -h
```

Then you can proceed as follows with the DI self-calibration:
```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py -i <imageDI_yourtargetname> --auto \
   --preapplybandpassH5-list="['/<path>/bandpass_h5/bandpass*.h5']" <yourtarget.ms>
```
`--preapplybandpassH5-list` selects the bandpass correction H5 solution files. When a wildcard pattern is given, multiple H5 files can be present and, for each MS, the one closest in time is used. This is convenient if you have multiple MSs of your target field: put all the bandpass H5 solutions in one location. Likewise, if the bandpass calibrator was observed multiple times within an observing run, facetselfcal produces multiple bandpass solutions and picks the best-matching one in time for you. You can also provide a list of individual H5 files, or a single one, to force the use of specific bandpass solution file(s). This is particularly relevant if you produced a merged bandpass file; in that case, point directly to that merged file (e.g., `--preapplybandpassH5-list="['/<path>/bandpass_h5/merged_output.h5']"`) and do not use a wildcard.

---

## Defaults and automatic behavior (MeerKAT)

If options are not explicitly set, facetselfcal applies MeerKAT-related defaults:

- `--pixelscale` (if omitted):
  - UHF (`< 1.0 GHz`): `1.8` arcsec
  - L-band (`1.0-2.0 GHz`): `1.0` arcsec
  - S-band (`2.0-4.0 GHz`): `0.5` arcsec
- `--channelsout=auto`:
  - S-band (`>= 1.7 GHz`): `8`
  - otherwise: `12`
- `--fitspectralpol=auto`: derived from `channelsout`
  - `channelsout=12` -> `fitspectralpol=9`
  - `channelsout=8` -> `fitspectralpol=5`
- `--robust` (if omitted):
  - S-band (`> 1.7 GHz`): `0.0`
  - otherwise: `-0.5`
- `--uvminim` (if omitted): defaults to `10` for non-LOFAR telescopes.

When using `--auto` on MeerKAT, additional settings are applied:

- enables `--forwidefield`
- keeps `--update-uvmin` disabled
- keeps `--usemodeldataforsolints` disabled
- sets `--multiscale-start=0`
- enables `--noarchive`
- enables `--auto-flag-antennas` (if not set by user)
- for non-bandpass runs, it can also enable `--autofrequencyaverage`, `--multiscale`, and `--mask-extended` when not explicitly set by the user.
- if `--imsize` is not set and `--auto` is used in DI (non-DDE) mode, `--imsize` defaults to `12000`.
- if `--start=0` and `--stop` is not set, `--stop` defaults to `3` in DI mode (`4` when `--preapplybandpassH5-list` is used, and up to `6` when very high dynamic-range data are detected) and to `5` in DD mode.

Notes:

- `--forwidefield` sets `--doflagging=False` and disables `--clipsolutions` (see [Solution-based flagging (`--doflagging`)](FACETSELFCAL-OVERVIEW#solution-based-flagging---doflagging)).
- If `--parallelgridding=0` or `--paralleldeconvolution=0`, these are auto-tuned from image size (for MeerKAT, `paralleldeconvolution` is set to `1200` for sufficiently large images).
- If extraction uses `--remove-outside-center-box=auto`, the minimum extraction size for MeerKAT uses primary-beam scaling.