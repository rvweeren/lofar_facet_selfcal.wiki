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
