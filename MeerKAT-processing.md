## Processing MeerKAT Data with facetselfcal

There are two starting points for MeerKAT data reduction with facetselfcal:

1. **The SDP-calibrated products** (calibrated by the MeerKAT SDP pipeline). Split off the target field, as described below, and continue with the self-calibration.
2. **The raw archive data** (all fields in one Measurement Set). facetselfcal calibrates them on the calibrators itself, without CASA, with `--meerkatcal`, including the leakage and polarisation angle calibration. See [Calibrating MeerKAT archive data (`--meerkatcal`)](#calibrating-meerkat-archive-data---meerkatcal). The calibrated target MS (one per target) then goes into the self-calibration below; no splitting is needed.

To start from the SDP-calibrated products, you first need to split off the target field data. This can be done with the CASA `split()` task or using the facetselfcal function:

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

You can pass more than one target-field MS, provided that the pointing/phase centers are identical. For target MSs calibrated with `--meerkatcal`, including the polarisation angle, `--auto` also aligns the polarisation angles within and between observations (see [Polarisation-angle alignment in `--auto`](#polarisation-angle-alignment-in---auto)). You can combine the above with the extract option if you already know the required box size (see the [extraction section](FACETSELFCAL-OVERVIEW#extraction-options-in-facetselfcal)). For example:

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
For older MeerKAT observations, the SDP products might not be fully calibrated; [for more information see here](https://skaafrica.atlassian.net/wiki/spaces/ESDKB/pages/338723406/SDP+pipelines+overview#History-and-Notes). This is relevant for observations before February 2020. These data can also be processed with facetselfcal, but this requires some additional steps involving a bandpass calibration and a flux-scale correction. These bandpass corrections should only be needed for old L-band observations, as UHF and S-band were not available before February 2020. Alternatively, calibrate the raw archive data of such an observation with [`--meerkatcal`](#calibrating-meerkat-archive-data---meerkatcal), which needs no SDP calibration.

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

### Calibrating MeerKAT archive data (`--meerkatcal`)

`--meerkatcal` does the calibrator-based calibration (1GC) of MeerKAT data with DP3, without CASA. It takes the archive Measurement Set with all fields and:

- swaps the feeds to the IAU convention;
- flags RFI;
- solves the delays, bandpass, gains and, if the observed calibrators allow it, the instrumental leakage and the polarisation angle (cross-hand phase);
- transfers the solutions to the target(s) and corrects the parallactic angle.

The output is one calibrated MS per target, `targets/<target>.cal.ms`, in the sky frame, ready for the facetselfcal self-calibration. It works for the UHF, L and S bands.

**Input MS requirements:**

- One MS with all fields of the observation: calibrators and target(s), as exported from the SARAO archive with katdal (`mvftoms`). Already split MSs can be used as well, see [Already split MSs](#already-split-mss).
- All four correlations (`XX, XY, YX, YY`).
- The katdal weights (`WEIGHT_SPECTRUM`) and the scan intents of the archive (`STATE` table). The field roles are taken from the intents.
- A bandpass calibrator: J1939-6342 or J0408-6545.
- For the polarisation angle calibration, either a scan of 3C286 or 3C138, or autocorrelations with noise diode firings (see [Calibration levels and polarisation](#calibration-levels-and-polarisation)).
- The channel resolution can be native or averaged by katdal, and the archive may have trimmed the band edges.

Run facetselfcal with `--meerkatcal` on the archive MS, in a new, empty run directory:

```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py --meerkatcal <yourarchive.ms>
```

#### Already split MSs

If the archive data were already split (for example per field with CASA `split()`, or per scan), give the calibrator MSs by role and the target MSs as input:

```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py --meerkatcal \
   --meerkatcal-bpcal-ms="['J1939-6342.ms']" \
   --meerkatcal-phasecal-ms="['J0825-5010.ms']" \
   --meerkatcal-polcal-ms="['3C286.ms']" \
   <yourtarget.ms>
```

You are responsible for the roles:
- Every field in an MS gets the role of the option that MS is given with. The scan intents and the field-name options (`--meerkatcal-bpcal` etc.) are not used and cannot be combined with these options.
- `--meerkatcal-bpcal-ms` is required. The phase and polarisation calibrators are optional, and the calibration level follows from what is given, as for the archive MS.
- The bandpass calibrator must be J1939-6342 or J0408-6545, and the polarisation calibrator 3C286 or 3C138; both are recognised by position.

A field may be spread over several MSs (for example one MS per scan), and an MS may contain several fields of the same role.

All MSs must be raw data of one observation. That means the same channel frequencies and antennas, all four correlations, and feeds not yet swapped (as in the archive MS). facetselfcal stops with an error otherwise.
- Do not average or calibrate the data before splitting.
- Keep the flags (`keepflags=True` in CASA `split()`).
- Without `WEIGHT_SPECTRUM` the `WEIGHT` column is used, with a warning.

By default the calibrator scans are averaged to at most 4096 channels after flagging at the native resolution (`--meerkatcal-calnchan`). The target MSs are written with at most 2048 channels (`--meerkatcal-nchan`) and 8 s integrations (`--meerkatcal-timeres`). To save processing time, for example for S-band continuum work, use fewer channels:

```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py --meerkatcal --meerkatcal-calnchan=1024 --meerkatcal-nchan=1024 <yourarchive.ms>
```

Keep in mind the bandwidth smearing over the field of view when you lower `--meerkatcal-nchan` (see [Direction-independent self-calibration](#direction-independent-self-calibration)).

> [!WARNING]
> `--meerkatcal` is new. It has been tested at the `full` level with celestial polarisation angle calibration in all three bands: on UHF and L-band data with 3C286 and on S-band data with 3C138. The noise diode (`--meerkatcal-angle=diode`) and `nullv` polarisation angle calibrations have only been tested on simulated data. Inspect the plots in `plots/` and the HTML report before continuing.

The calibration runs in stages. A finished stage is skipped when the run is restarted in the same directory, and `--meerkatcal-stopafter=<stage>` stops after a stage. The stages are:

1. **discover**: finds the band, the fields and their roles.
   - The roles come from the scan intents, with a position match to the known calibrators as a fallback (a polarisation calibrator often has no intent). Override them with `--meerkatcal-bpcal`, `--meerkatcal-phasecal`, `--meerkatcal-polcal` and `--meerkatcal-targets`, for example `--meerkatcal-phasecal="['J0825-5010']"`.
   - Chooses the calibration level, see [Calibration levels and polarisation](#calibration-levels-and-polarisation).
   - For a polarisation calibrator, checks the elevation and the parallactic angle coverage of each scan.
2. **prepare**: splits the calibrator scans and swaps the feeds. It then flags:
   - zeros and the band edges (`--meerkatcal-edgefraction`, default 5% at each edge);
   - known RFI ranges of each band, on all baselines;
   - a static RFI mask on the baselines shorter than 1 km (`--meerkatcal-rfimask`, see the options below);
   - RFI found by AOFlagger.

   It then averages the calibrator scans in frequency.
3. **bandpass**: predicts the model of the bandpass calibrator and solves on it, in order:
   - the delays (treeMF);
   - the phases;
   - the bandpass (`complexgain`);
   - amplitudes per integration.

   The solve and flag cycle is repeated `--meerkatcal-flagcycles` times (default 2), with AOFlagger on the calibrated data and the residuals in between. The absolute flux scale comes from this calibrator.
4. **leakage** (levels `leakage` and `full`): solves the instrumental leakage (D-terms) on the bandpass calibrator.
5. **phasecal**: makes a model of each phase calibrator with a short facetselfcal run (`--no-meerkatcal-phasecal-selfcal` uses a point source instead). It then solves per scan the delays, the phases and normalised amplitudes, so the flux scale still comes from the bandpass calibrator. Without a phase calibrator only the bandpass calibration is transferred, and the time-variable gains are left to the self-calibration.
6. **polangle** (level `full`): solves the polarisation angle (the cross-hand phase between X and Y) on 3C286 or 3C138, or from the noise diode, see below.
7. **polcheck** (level `full`, celestial calibrator): images the calibrated polarisation calibrator in Stokes I, Q, U and V in frequency chunks. It compares the polarisation fraction and angle with the model, and warns when:
   - the angle differs by more than 3° (5° at UHF);
   - |V/I| exceeds 1%;
   - the polarisation fraction differs by more than 20%.
8. **targets**: applies all solutions to every target scan and corrects the parallactic angle (and the ionospheric Faraday rotation, if enabled). It then flags with AOFlagger and averages each scan, and concatenates the scans of each target in time into one MS, `targets/<target>.cal.ms`.

The solutions go through an automatic quality check (low S/N, outliers in frequency or time, bad antennas). Data with flagged solutions are flagged. The solution plots are written to `plots/`, and the HTML report (`html_overview/`) gets a Bandpass page with all antennas overlaid and, for the levels `leakage` and `full`, a Polarisation page with the leakage, the cross-hand phase and the polarisation calibrator check. The numbers are also in `misc/meerkatcal_report.json` and `misc/meerkatcal_polcheck.json`.

#### Calibration levels and polarisation

`--meerkatcal-level` sets what is calibrated:

- `standard`: delays, bandpass and gains only.
- `leakage`: also the instrumental leakage, solved on the bandpass calibrator. J1939-6342 is unpolarised and preferred. J0408-6545 is polarised at the percent level; it is used (with a warning) when it is the only bandpass calibrator. With an unpolarised calibrator the leakage is known only up to an offset common to all antennas.
- `full`: also the polarisation angle.
- `auto` (default): `full` if a polarisation calibrator was observed or the MS has autocorrelations (noise diode), otherwise `leakage`.

The source of the polarisation angle calibration is set with `--meerkatcal-angle`:

- `celestial` uses 3C286 or 3C138. The polarisation angle models of both are from Perley et al. (2026, ApJS 283, 82).
  - The polarisation fraction of 3C138 is a polynomial fit to the VLA and MeerKAT measurements in Perley et al. (2026), digitised from their figure 13 (0.56–3.95 GHz).
  - The polarisation fraction of 3C286 is from Hugo & Perley (2024).
  - The cross-hand phase is solved per 10 MHz (`--meerkatcal-xf-bandwidth`) and interpolated in frequency.
  - Channels where the calibrator has too little polarised signal in the cross-hands at the observed parallactic angles are not constrained by the model. Those solutions are interpolated from the neighbouring channels (`--meerkatcal-xf-minfrac`, `--meerkatcal-xf-interpolate`).
- `diode` uses the noise diode signal in the autocorrelations, with the diode-to-sky correction of the MeerKAT SDP calibration pipeline (`--meerkatcal-diode-skyspline`). The MS must contain autocorrelations from times when the diode fired during calibrator scans. These times are found automatically, or can be given with `--meerkatcal-diode-times`.
- `nullv` assumes Stokes V = 0 on a polarised field.
- `auto` (default) is `celestial` if a polarisation calibrator was observed, otherwise `diode`.

The ionospheric Faraday rotation is not corrected by default. `--meerkatcal-ionorm` corrects it with spinifex (from IONEX maps), and `--meerkatcal-rmfile=<file>` uses your own rotation measures instead, for example from ALBUS; giving the file switches the correction on.
- The file is plain text with the columns time (MJD seconds), RM (rad/m²) and, optionally, the field name.
- On the test data, the variation of the spinifex RM over a night was not supported by the data and made the polarisation angles worse. That is why the correction is off by default.

#### Output and self-calibration

The target MSs in `targets/` (one per target, `targets/<target>.cal.ms`) are calibrated and in the sky frame: the parallactic angle is corrected, and the ionospheric Faraday rotation too if it was enabled. They contain the calibrated data in the `DATA` column and are Dysco compressed.
- Each MS holds all scans of its target, with time gaps where other fields were observed. facetselfcal splits it at those gaps by itself (see `--timesplitbefore`).
- To get one MS per target scan instead (`targets/<target>.scanNNN.cal.ms`), use `--no-meerkatcal-target-concat`.
- Dysco stores one weight for all correlations. To keep the weights exact and separate per correlation, at about twice the disk space, use `--meerkatcal-target-exactweights`.
- The weights follow the katdal convention (1/σ² of the complex visibility), which is a factor 2 smaller than the CASA (`statwt`) convention. For imaging only relative weights matter. When combining with data from other telescopes, rescale them.

Then self-calibrate the target:

```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py -i <imageDI_yourtargetname> --auto targets/<target>.cal.ms
```

and continue as described in [Direction-independent self-calibration](#direction-independent-self-calibration). For polarisation work, keep to the scalar solution types of `--auto` (`scalarphase`, `scalarcomplexgain`). In the sky frame, diagonal or full-Jones solves of linear feeds no longer correspond to the feed gains, because the parallactic angle rotation does not commute with them.

#### Polarisation-angle alignment in `--auto`

The polarisation angle calibrated by `--meerkatcal` still changes during an observation with the ionospheric Faraday rotation, and differs between observations. On targets calibrated with a polarisation angle, the direction-independent `--auto` run therefore adds the solution type `polalign` in its last two cycles.
- Per MS it solves a rotation of the polarisation angle, ψ0 + RM(t) λ², common to all antennas. The solve is against a Stokes Q/U model of the inner part of the field (within 0.3 HPBW).
- This removes the change of the RM during each observation, and aligns the angles of several observations (target MSs of different nights) with each other.
- Stokes I is not affected.

See the [polalign documentation](https://github.com/rvweeren/lofar_facet_selfcal/blob/main/submods/documentation/polalign.md) for the details.

`polalign` is added when:
- every input MS is a `--meerkatcal` target MS with a calibrated polarisation angle: level `full`, from a polarisation calibrator, the noise diode or `nullv`. facetselfcal reads this from the MS keywords, so data calibrated otherwise (SDP products, CASA) do not get it;
- the run is direction independent, without `--bandpass`, `--stack`, `--docircular` or `--dolinear`;
- the data do not contain a polalign correction yet (see below);
- the image (`--imsize` × `--pixelscale`) covers the model radius. A small image, for example `--imsize=512` on a compact target, would cut off the model;
- at S-band: there is more than one observation.

The terminal and the log say whether `polalign` was added, and if not, why.

Settings per band (all other `polalign` options keep their defaults, with one ψ0 per observation):

| Band | RM solution interval |
| --- | --- |
| UHF (below 1 GHz) | 10 min |
| L (1–1.7 GHz) | 20 min |
| S (1.7 GHz and above) | one RM per MS |

At S-band the ionospheric Faraday rotation changes the angle by less than about a degree during an observation, so `polalign` only aligns observations with each other there; with a single S-band observation it is not added.

Cycles:
- With the default `--stop=3`, `polalign` is solved in cycles 1 and 2.
- With high dynamic range data, where `--stop` is raised to 6, it is solved in cycles 4 and 5.
- Until it has been solved once, its first cycle follows changes of `--stop` during the run, including `misc/stop` requests.

The Q/U model image is sized from the model radius instead of `--imsize`: about 2600–3200 pixels at the default pixel scales instead of 12000. `--polalign-imsize` sets it.

The alignment is done once per data set:
- MSs extracted with `--remove-outside-center` after a run with `polalign`, and MSs to which `--preapplyH5-list` applied `polalign` solutions, carry the MS keyword `POLALIGN_APPLIED`.
- A later `--auto` run on them does not add `polalign` again. An example is a DI `--auto` run on the extracted MS after the DD self-calibration, whose field is also much smaller.
- `--auto --DDE` never adds `polalign`.

Switches:
- `--no-auto-polalign` switches it off.
- `--auto-polalign` adds it also on data with `POLALIGN_APPLIED` or with a small image. It does not add it on data without a calibrated polarisation angle.

#### Options

Field roles:
- Archive MS: `--meerkatcal-bpcal`, `--meerkatcal-phasecal`, `--meerkatcal-polcal`, `--meerkatcal-targets` (lists of field names).
- Already split MSs: `--meerkatcal-bpcal-ms`, `--meerkatcal-phasecal-ms`, `--meerkatcal-polcal-ms` (lists of MSs; the target MSs are the input).

Calibration:
- `--meerkatcal-level` (`auto`, `standard`, `leakage`, `full`) and `--meerkatcal-angle` (`auto`, `celestial`, `diode`, `nullv`), see above.
- `--meerkatcal-flagcycles` (default 2): solve and flag cycles on the calibrators.
- `--meerkatcal-leakage-bandwidth` (MHz, default 0 = one solution per channel) and `--meerkatcal-xf-bandwidth` (MHz, default 10): bandwidth per leakage and per cross-hand phase solution.
- `--meerkatcal-xf-minfrac`: minimum fraction of the polarised signal of the polarisation calibrator in the feed-frame cross-hands for a cross-hand phase solution. Below it, a small error in the model angle or the ionospheric RM can flip the solution by 180°. The default depends on frequency.
- `--[no-]meerkatcal-xf-interpolate` (default on): interpolate flagged cross-hand phase solutions in frequency instead of flagging the data.
- `--[no-]meerkatcal-phasecal-selfcal` (default on): model the phase calibrator with a short facetselfcal run. `--meerkatcal-phasecal-nchan` (default 1024) sets the channel resolution of that run.

Noise diode: `--meerkatcal-diode-times` (diode-on time ranges, otherwise found automatically), `--meerkatcal-diode-minjump` (detection threshold), `--[no-]meerkatcal-diode-skyspline`.

Ionosphere: `--meerkatcal-ionorm`, `--meerkatcal-rmfile`, see above.

Flagging:
- `--meerkatcal-edgefraction` (default 0.05).
- `--meerkatcal-rfimask`: the static RFI mask flagged on the baselines shorter than 1 km.
  - `sdp` (default): the MeerKAT SDP pipeline mask (GSM 935–960 MHz, GNSS 1146–1301 MHz and 1519–1608 MHz).
  - `caracal`: the more aggressive caracal L-band mask, about 40% of L-band on those baselines.
  - `none`.

  The band edges and the band-specific RFI ranges are flagged on all baselines regardless.

Resolution: `--meerkatcal-calnchan` (default 4096), `--meerkatcal-nchan` (default 2048), `--meerkatcal-timeres` (s, default 8), `--meerkatcal-target-exactweights`. A value of 0 keeps the native resolution.

Target output: `--[no-]meerkatcal-target-concat` (default on): one MS per target with its scans concatenated in time, or one MS per target scan. A restart of a finished run in the same directory concatenates the per-scan MSs it wrote.

Restarting: `--meerkatcal-stopafter` (`discover`, `prepare`, `bandpass`, `leakage`, `phasecal`, `polangle`, `polcheck` or `targets`).

`--meerkatcal-weightgain` (normally not to be used) is only for data with a known array-wide gain problem: target amplitudes that jump or ramp by the same factor on all baselines, within and between scans.
- It divides out a time-variable gain, common to all antennas, channels and polarisations, that is measured per integration from the archive weights. The weights follow the raw system gain.
- The absolute flux scale still comes from the bandpass calibrator. Because the weights also follow the system temperature (elevation, a bright source in the beam), the correction adds gain errors of typically 1–2%.
- It must be given from the start of a run.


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
- in DI mode on `--meerkatcal` targets with a calibrated polarisation angle, adds the solution type `polalign` in the last two cycles (see [Polarisation-angle alignment in `--auto`](#polarisation-angle-alignment-in---auto)); `--no-auto-polalign` switches it off.
- if `--start=0` and `--stop` is not set, `--stop` defaults to `3` in DI mode (`4` when `--preapplybandpassH5-list` is used, and up to `6` when very high dynamic-range data are detected) and to `5` in DD mode.

With `--meerkatcal` (see [Calibrating MeerKAT archive data](#calibrating-meerkat-archive-data---meerkatcal)), the defaults are:

- `--meerkatcal-level=auto` and `--meerkatcal-angle=auto`: the highest calibration level the observed calibrators allow.
- Calibrator scans averaged to at most 4096 channels; target MSs written with at most 2048 channels and 8 s integrations, Dysco compressed, one MS per target (scans concatenated in time).
- 5% of the band flagged at each edge, the `sdp` static RFI mask on baselines shorter than 1 km, and 2 solve and flag cycles on the calibrators.
- Leakage solved per channel; cross-hand phase solved per 10 MHz and interpolated.
- Phase calibrator model from a short facetselfcal run at 1024 channels.
- No ionospheric Faraday rotation correction.

Notes:

- `--forwidefield` sets `--doflagging=False` and disables `--clipsolutions` (see [Solution-based flagging (`--doflagging`)](FACETSELFCAL-OVERVIEW#solution-based-flagging---doflagging)).
- If `--parallelgridding=0` or `--paralleldeconvolution=0`, these are auto-tuned from image size (for MeerKAT, `paralleldeconvolution` is set to `1200` for sufficiently large images).
- If extraction uses `--remove-outside-center-box=auto`, the minimum extraction size for MeerKAT uses primary-beam scaling.