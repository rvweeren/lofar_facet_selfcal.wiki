## Processing (E)VLA data with facetselfcal

This page describes a typical workflow for (E)VLA data. The example given is for an L-band A-configuration observation. For the shared facetselfcal concepts and options, see [FACETSELFCAL-OVERVIEW](FACETSELFCAL-OVERVIEW).

> [!WARNING]
> Only EVLA L-band data have been tested with this workflow so far. Processing other (E)VLA data, including other frequency bands, should therefore be considered experimental.

In many cases, CASA self-calibration is sufficient for VLA data, especially at the higher-frequency bands. We expect facetselfcal to become progressively more useful from C-band toward lower frequencies, where direction-dependent effects generally become more important. It is particularly useful when a bright source lies near the half-power beam width (HPBW), when several very bright sources are distributed across the field of view, or when a deep, high-dynamic-range image is required. In these more challenging cases, facetselfcal provides additional direction-dependent calibration and other options beyond the standard CASA workflow.

### Import facetselfcal

If facetselfcal is installed in your Python path, import the required functions with:

```python
from facetselfcal.main import *
```

To use the latest version from GitHub, clone or update the repository and add its location to the Python path:

```bash
git clone https://github.com/rvweeren/lofar_facet_selfcal.git /<path>/lofar_facet_selfcal
```

If the repository has already been cloned, update it with `git pull` instead. Then use the local checkout in Python:

```python
import sys

sys.path.insert(1, "/<path>/lofar_facet_selfcal/")
from facetselfcal.main import *
```

### Input data requirements

The input Measurement Set must contain all four correlation products: `XX, XY, YX, YY` or `RR, RL, LR, LL`. Complete all instrumental calibration before running facetselfcal. For example, the data can be calibrated with the [VLA CASA calibration pipeline](https://science.nrao.edu/facilities/vla/data-processing/pipeline). Inspect the pipeline weblog and calibrated products before continuing.

### Split the target field

First split the calibrated MS to retain only the target field. Use CASA's `split()` task and keep completely flagged rows by setting `keepflags=True`:

```python
split(
    vis='VLAobservation.ms',
    outputvis='target.ms',
    field='TARGET',
    keepflags=True,
)
```

The `field` value can be a field name or a field ID.

### Split by spectral window

Next, split the target MS into one MS per spectral window using `split_ms_spws`:

```python
import glob
from facetselfcal.main import split_ms_spws

split_ms_spws('target.ms')
mslist = sorted(glob.glob('target_spw*.ms'))
```

For an input named `target.ms`, the function writes `target_spw000.ms`, `target_spw001.ms`, `target_spw002.ms`, and so on. Run it from the directory where the output MSs should be stored.

### Concatenate the spectral windows

Combine the spectral-window MSs into a wideband MS with `concat_ms_from_same_obs`. The function groups the inputs by observation (in case there are multiple observations of the same target) and appends an observation number to the output name:

```python
from facetselfcal.main import concat_ms_from_same_obs

concat_ms_from_same_obs(mslist, 'wide_Lband')
```

For one observation this produces `wide_Lband_0.ms`. If multiple observations are present, separate outputs such as `wide_Lband_0.ms` and `wide_Lband_1.ms` are written. The input MSs should belong to the same observation when they are intended to form one wideband dataset.

### Direction-independent self-calibration

For example, a direction-independent self-calibration run on the concatenated L-band MS is:

```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py \
    -i im_VLA \
    --fitspectralpol=5 \
    --channelsout=8 \
    --niter=35000 \
    --multiscale \
    --imsize=6800 \
    --soltype-list="['scalarphase','scalarcomplexgain']" \
    --solint-list="['64s','30min']" \
    --nchan-list=[1,1] \
    --soltypecycles-list=[0,2] \
    --smoothnessconstraint-list="[100,100]" \
    --clipsolutions \
    --doflagging=False \
    --avgfreqstep=2 \
    --start=0 \
    --stop=6 \
    wide_Lband_0.ms
```

In this example, `--clipsolutions` flags solutions with scalar amplitudes below `0.667` or above `1.5`, and the corresponding visibilities are then flagged. These are the default clipping limits in facetselfcal. To override them, add `--clipsolhigh` and/or `--clipsollow` to the command. For example:

```bash
--clipsolutions \
--clipsolhigh=2.0 \
--clipsollow=0.5
```

The values are solution-amplitude limits, not RMS thresholds. Choose them after inspecting the amplitude-solution plots. The options apply only when `--clipsolutions` is enabled. This clipping mechanism is separate from the losoto-based solution flagging controlled by `--doflagging`.

`--doflagging=False` disables the additional losoto-based solution flagging step, which uses RMS outlier detection (see [Solution-based flagging (`--doflagging`)](FACETSELFCAL-OVERVIEW#solution-based-flagging---doflagging)). It is disabled here because the nonzero values in `--smoothnessconstraint-list` correlate neighboring frequency solutions, making the RMS outlier statistics less reliable for this setup.
With `--doflagging=True`, facetselfcal can flag anomalous amplitude and phase solutions using smoothness and RMS criteria. Inspect the amplitude and phase solution plots carefully when enabling it, because it can lead to overflagging. This step is intended for solution tables with multiple time and frequency samples; use it only when the data provide enough samples along both axes for meaningful statistics.

The image name `im_VLA` is a basename; facetselfcal will append the self-calibration cycle and image-product suffixes. Adjust the image size, averaging, solution intervals, and number of cycles for the observation and available computing resources.

### Direction-independent self-calibration without concatenating SPWs

It is also possible to provide the separate SPW MSs directly to facetselfcal. In this mode, the SPWs are jointly imaged to produce a wideband image, as they would be after concatenation, but the calibration solutions are determined independently for each SPW. For example:

```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py \
    -i im_VLA_separate_spws \
    --fitspectralpol=5 \
    --channelsout=8 \
    --niter=35000 \
    --multiscale \
    --imsize=6800 \
    --soltype-list="['scalarphase','scalarcomplexgain']" \
    --solint-list="['64s','30min']" \
    --nchan-list=[1,1] \
    --soltypecycles-list=[0,2] \
    --smoothnessconstraint-list="[100,100]" \
    --clipsolutions \
    --doflagging=False \
    --avgfreqstep=2 \
    --start=0 \
    --stop=6 \
    target_spw*.ms
```

This approach works only when the signal-to-noise ratio within each individual SPW is sufficient for the selected self-calibration settings. At frequencies higher than L-band, and in the more extended VLA configurations, the per-SPW signal-to-noise ratio may be too low. In those cases, concatenate the SPWs before self-calibration so that the calibration solutions benefit from the combined bandwidth.

For extraction options, see [Extraction options in facetselfcal](FACETSELFCAL-OVERVIEW#extraction-options-in-facetselfcal). For direction-dependent calibration and the directions file format, see the [direction-dependent section of the MeerKAT page](MeerKAT-processing#direction-dependent-self-calibration). Note that antenna-constraint selectors (`--antennaconstraint-list`) are not defined for the VLA.

## Calibrating historical VLA data (`--vlacal`)

For historical VLA data (before the EVLA upgrade, antennas `VA01`–`VA28`), facetselfcal can do the calibrator-based calibration itself, without CASA. The only CASA step is importing the archive files (`.exp` or `.xp1`/`.xp2`, as downloaded from the NRAO archive) into a Measurement Set with `importvla`:

```python
importvla(
    archivefiles=['AC742_1_53286.06707_53286.39693.exp'],
    vis='AC742.ms',
)
```

An observing run can be split over several archive files (for example one per day). Import them together into one MS: `--vlacal` calibrates them in one go, and the targets come out with all days in one MS per spectral window.

```python
importvla(
    archivefiles=['AM599_1_51002.00624_51002.48332.exp', 'AM599_1_51004.00300_51004.41538.exp'],
    vis='AM599.ms',
)
```

The MS contains all fields and spectral windows. Then run facetselfcal with `--vlacal` on it, in a new, empty run directory:

```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py --vlacal AC742.ms
```

If the observation switched between bands (spectral windows in more than one band), select the band with `--vlacal-band` (`L`, `C` or `X`) and calibrate each band in its own run directory.

> [!WARNING]
> `--vlacal` is new. It has been tested on L-band data only: continuum (2 spectral windows of 1 channel, with full polarisation calibration) and pseudo-continuum (2 spectral windows of 7 channels, RR and LL only, two days in one MS). The C and X bands, EVLA-transition data, Doppler-tracked spectral-line data and data with 8 or more channels per spectral window have not been tested yet. Inspect the plots in `plots/` and the HTML report before continuing.

The calibration runs in stages. A finished stage is skipped when the run is restarted in the same directory, and `--vlacal-stopafter=<stage>` stops after a stage. The stages are:

1. **discover**: finds the band and spectral windows and assigns the field roles. The flux density calibrator is matched by position (3C48, 3C138, 3C147 or 3C286). Other fields with a VLA calibrator code (the `CODE` column of the `FIELD` table, for example `A` or `B`) are phase calibrators. Fields with a blank code are targets. Each target gets the phase calibrator nearest on the sky. Override the roles with `--vlacal-fluxcal`, `--vlacal-phasecal`, `--vlacal-targets`, `--vlacal-polcal` and `--vlacal-leakcal`, for example `--vlacal-phasecal="['2246-121']"`. A field that has no data in the selected band is left out with a warning. To calibrate only some of the targets (for example a few pointings of a large mosaic), list them with `--vlacal-targets`. A restart in the same run directory may change the targets; to change the calibrators, start in a new run directory.
2. **prepare**: splits the calibrator scans per spectral window, quacks the start of each scan (`--vlacal-quack`, default 10 s), flags zeros and shadowing, and applies the VLA antenna gain curves (the elevation dependence of the gain, the same curves CASA uses; switch off with `--no-vlacal-gaincurve`). In EVLA-transition data (2006–2010, a mix of `VA` and `EA` antennas) the VLA–EVLA baselines are flagged (`--no-vlacal-flag-mixed-baselines` keeps them).
3. **fluxcal**: predicts the Perley-Butler 2017 model of the flux density calibrator and solves the gains. One complex gain per channel and scan gives the bandpass; with one channel per spectral window (continuum mode) it gives the gain amplitudes that set the flux scale.
4. **phasecal**: makes a model of each phase calibrator with a short facetselfcal run (`--no-vlacal-phasecal-selfcal` uses a point source instead) and solves the phase and amplitude per scan. The amplitudes are normalised, so the flux scale comes from the flux density calibrator. The bootstrapped flux density of each phase calibrator is printed and stored in `misc/vlacal_report.json`.
5. **leakage** and **polangle** (optional, see below).
6. **targets**: applies the solutions to every target scan, corrects the parallactic angle (the output is in the sky frame), flags outliers in Stokes V and the cross-hands, and writes one MS per target and spectral window to `targets/`, for example `targets/A2597_spw0.ms` and `targets/A2597_spw1.ms`.

The calibrated target MSs are not Dysco compressed. Give all spectral-window MSs of a target to the facetselfcal self-calibration run, as described in [Direction-independent self-calibration without concatenating SPWs](#direction-independent-self-calibration-without-concatenating-spws). With band switching, the two spectral windows can have the same frequency. WSClean then sees only one unique channel, so use `--channelsout=1`.

Data with only the RR and LL correlations (for example spectral-line mode) are calibrated as well. DP3 needs four correlations, so `--vlacal` adds cross-hands RL = LR = RR − LL to its copies of the data (the input MS is not changed). Only Stokes V is used for flagging, and the polarisation is not calibrated. The target MSs carry the `FAKE_RLLR` keyword on their `DATA` column; do not use their cross-hands.

### Polarisation calibration (`--vlacal-level`)

By default (`--vlacal-level=none`) the polarisation is not calibrated, even if suitable calibrators were observed. To calibrate it, set:

- `--vlacal-level=leakage` to also solve the instrumental leakage (D-terms). The leakage is solved together with the polarisation of the calibrator (as CASA `polcal` with `Df+QU`), on a calibrator observed over at least `--vlacal-min-parang` degrees of parallactic angle (default 60), normally the phase calibrator. An unpolarised calibrator (3C84, OQ208, or 3C147 at L-band) is used with its polarisation fixed at zero.
- `--vlacal-level=full` to also calibrate the polarisation angle (the R–L phase) on 3C286 (or 3C138 at L-band), followed by a check that images the polarisation calibrator and compares it with its model.
- `--vlacal-level=auto` for the highest level the observed calibrators allow.

The levels `leakage` and `full` need all four correlations (RR, RL, LR, LL).

The ionospheric Faraday rotation is not corrected.
