
## Processing uGMRT Data with facetselfcal

***
> [!WARNING]
> uGMRT data processing with facetselfcal is still experimental (code below requires facetselfcal version 17.8.0 or higher)


---

## 1. Import facetselfcal Functions

First, import the necessary functions into your Python environment.

**If facetselfcal is installed in your Python path:**
```python
from facetselfcal.main import *

```

**If you downloaded the facetselfcal to a specific location (e.g., from GitHub):**

```python
import sys
# Update the path to your local directory
sys.path.insert(1, "/<path>/lofar_facet_selfcal/")
from facetselfcal.main import *

```

---

## 2. Format Conversion (Optional)

### Convert LTA to UVFITS

If your uGMRT data is in `.lta` format, convert it to `UVFITS` first:

```python
convert_lta_to_uvfits('</path/to/ugmrtfile.lta>')

```
This conversion process utilizes a modified version of the functionality provided by **[SPAM](https://www.intema.nl/doku.php?id=huibintema:spam:start)**, developed by Huib Intema.

### Convert UVFITS to MeasurementSet (MS)

To convert the `UVFITS` file to a CASA MeasurementSet:

```python
gmrt_uvfits2ms('<your.UVFITS>', '<your.ms>')

```

> [!NOTE]
> This step requires a Singularity container with CASA installed. Alternatively, you can perform this conversion directly within CASA using the `importgmrt()` task.

---

## 3. Split Sources

uGMRT observations often contain multiple sources (e.g., calibrators and targets). Use the following to split the multi-source MS into individual MS:

```python
split_multidir_ms('<your.ms>')

```

This will generate separate MS named `<your.ms>.<SOURCENAME>`.

---

## 4. Fix MeasurementSet Metadata

Before further facetselfcal processing, you must fix several GMRT-specific issues. This step performs the following:

1. Sorts data by increasing frequency (specifically for Band 3).
2. Adds missing **RL** and **LR** polarization products if only **RR** and **LL** were recorded.
3. Regularizes the time axis to be contiguous.
4. Corrects various metadata inconsistencies.

> [!CAUTION]
> This script will **overwrite** your input MeasurementSet. Run this for both your **target field** and your **bandpass/primary calibrator(s)**.

```bash
python "/<path>/lofar_facet_selfcal/submods/fixuGMRT_revised.py" <your.ms.SOURCENAME>
```

***
> [!NOTE]
> The example below is for a band4 observations. Other bands require adjusted setting.

##  Bandpass and flux-scale calibration 

An example for a 4096 channel 3C147 observation:

```bash
python  /<path>/lofar_facet_selfcal/facetselfcal.py -i 3C147_bandpass --uvmin=500 --uvminim=10 \
    --niter=1000 --useaoflagger --aoflagger-strategy=bandpass1GMRT_StokesI.lua \
    --imsize=1024 --soltype-list="['complexgain']" --solint-list="['5sec']" \
    --soltypecycles-list=[0] --smoothnessconstraint-list="[0.]" --msinnchan=2688 --msinstartchan=30 \
    --robust=-0.25 --forwidefield --removemostlyflaggedstations --skymodelsetjy \
    --useaoflaggerbeforeavg=False --ampresetvalfactor=100 --bandpass --bandpass-stop=1 \
    --keepusingstartingskymodel --useaoflagger-correcteddata \
    --aoflagger-strategy-correcteddata=bandpass2GMRT_RRLL.lua <your.ms.3C147>
```

This step produces a solution file `bandpass_skyselfcalcycle001_your.ms.3C147.copy.avg.h5` (or similar). To avoid clutter, it is easy to copy the bandpass H5 file(s) to a separate directory, `/<path>/bandpass_h5/`.

## Direction-independent self-calibration

It is best to run this step in a separate directory from the bandpass step above to avoid mixing up output.

```bash
python  /<path>/lofar_facet_selfcal/facetselfcal.py -i <imagename> --uvminim=10 \
    --multiscale --multiscale-start=0 --imsize=8192 \
    --soltype-list="['scalarphase','complexgain']" --solint-list="['20s','1min']" \
    --nchan-list=[4,8] --soltypecycles-list=[0,2] \
    --smoothnessconstraint-list="[50.,50.]" --robust=0.0 --forwidefield \
    --removemostlyflaggedstations --aoflagger-strategy=bandpass1GMRT_StokesI.lua \
    --msinnchan=2688 --msinstartchan=30 \
    --preapplybandpassH5-list="['/<path>/bandpass_h5/*.h5']" \
    --useaoflagger-correcteddata \
    --aoflagger-strategy-correcteddata=spikyGMRT_allvispol.lua --startfromgsm \
    --useaoflagger --preapplybandpassH5-updateweights=False \
    --useaoflagger-correcteddata-selfcalcycle-list=[3] \
    --useaoflagger-afterbandpassapply \
    --aoflagger-strategy-afterbandpassapply=defaultGMRT_allvispol.lua <your.ms.TARGETNAME>
```

Here is it assumed the [bandpass](https://github.com/rvweeren/lofar_facet_selfcal/wiki/uGMRT-processing#bandpass-and-flux-scale-calibration) solution file(s) are matching this pattern location `/<path>/bandpass_h5/*.h5`

## Direction-dependent self-calibration

It is best to run this step in a separate directory from the direction-independent self-calibration step above to avoid mixing up output.