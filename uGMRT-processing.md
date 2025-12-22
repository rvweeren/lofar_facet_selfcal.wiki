
## Processing uGMRT Data with facetselfcal

***
> [!WARNING]
> uGMRT data processing with facetselfcal is still experimental (code below requires facetselfcal version 17.9.0 or higher)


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

If your **uGMRT** data is in _lta_ format, convert it to _UVFITS_ using `listscan` and `gvfits`. You can use [SPAM](https://www.intema.nl/doku.php?id=huibintema:spam:start) developed by Huib Intema for this process. Alternatively, download the data directly from the GMRT archive in UVFITS format.

### Convert UVFITS to MeasurementSet (MS)

To convert the _UVFITS_ file to a CASA MeasurementSet:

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

This will generate multiple MS named `<your.ms>.<SOURCENAME>`, one for each source.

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
> The example below is for a band4 observation with 400 MHz bandwidth. Other bands require adjusted setting.

##  Bandpass and flux-scale calibration 

An example for a 4096 channel 3C147 observation:

```bash
python  /<path>/lofar_facet_selfcal/facetselfcal.py -i 3C147_bandpass --uvmin=500 --uvminim=10 \
    --niter=1000 --useaoflagger --aoflagger-strategy=bandpass1GMRT_StokesI.lua \
    --imsize=1024 --soltype-list="['complexgain']" --solint-list="['5sec']" \
    --soltypecycles-list=[0] --smoothnessconstraint-list="[0.]" --msinnchan=2688 --msinstartchan=30 \
    --robust=-0.25 --forwidefield --skymodelsetjy --useaoflaggerbeforeavg=False \
    --ampresetvalfactor=100 --bandpass --bandpass-stop=1 \
    --keepusingstartingskymodel --useaoflagger-correcteddata \
    --aoflagger-strategy-correcteddata=bandpass2GMRT_RRLL.lua <your.ms.3C147>
```

This step produces a solution file `bandpass_skyselfcalcycle001_your.ms.3C147.copy.avg.h5` (or similar). 

> [!NOTE]
> This step requires a Singularity container with CASA installed (because of the `--skymodelsetjy`). Alternatively, if you do not have Singularity container with CASA installed you can use a LOFAR (DP3 format) skymodel, see below.

### Removing bad antennas from the bandpass solutions

Carefully inspect the bandpass solutions plots to find bad antennae. The plots can be found in the directory plotlosoto<your.ms.3C147>.copy.avg (or similar). Bad antenna can then be flagged on the facetselfcal **input** MS as follows:

```python
import sys
sys.path.insert(1, "/<path>/lofar_facet_selfcal/")
from facetselfcal.main import *
flag_antenna_taql('<your.ms.3C147>',['C05','W04'])
```

After flagging rerun the facetselfcal bandpass calibration using precisely the same command. Verify that the bad antenna solutions are not visible anymore in the plots. Alternatively, you can rerun the facetselfcal bandpass calibration by adding the option `--flag-antenna-list="['C05','W04']"` to the command.

 
### Other bandpass calibrator models
For sources that do not have (detailed) CASA models (e.g., 3C196, 3C380, and 3C295) you can download these LOFAR [LINC](https://git.astron.nl/sweijen/LINC/-/tree/master/skymodels?ref_type=heads) model and use them as follows:

```bash
python  /<path>/lofar_facet_selfcal/facetselfcal.py -i 3C380_bandpass --uvmin=500 --uvminim=10 \
    --niter=1000 --useaoflagger --aoflagger-strategy=bandpass1GMRT_StokesI.lua \
    --imsize=1024 --soltype-list="['complexgain']" --solint-list="['5sec']" \
    --soltypecycles-list=[0] --smoothnessconstraint-list="[0.]" --msinnchan=2688 --msinstartchan=30 \
    --robust=-0.25 --forwidefield --skymodel=3C380_8h_SH.skymodel --useaoflaggerbeforeavg=False \
    --ampresetvalfactor=100 --bandpass --bandpass-stop=1 \
    --keepusingstartingskymodel --useaoflagger-correcteddata \
    --aoflagger-strategy-correcteddata=bandpass2GMRT_RRLL.lua <your.ms.3C380>
```


## Direction-independent self-calibration

To avoid clutter, copy the bandpass H5 file(s) produced above to a separate directory, `/<path>/bandpass_h5/`. 
It is best to run the **direction-independent (DI)** self-calibration step in a separate directory from the [bandpass step](https://github.com/rvweeren/lofar_facet_selfcal/wiki/uGMRT-processing#bandpass-and-flux-scale-calibration) above to avoid mixing up output.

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

If `--flag-antenna-list=[<list of antenna names>]` was specified during the bandpass step also add it to the DI step.

Carefully inspect the solutions plots to find bad antennae and timeranges. The plots can be found in the directory plotlosoto<your.ms.TARGETNAME>.copy.avg (or similar). For example, the first 2.5 hrs of C08 can be flagged on the **input** MS as follows:

```python
import sys
sys.path.insert(1, "/<path>/lofar_facet_selfcal/")
from facetselfcal.main import *
flag_antenna_timerange_ms('<your.ms.TARGETNAME>', '00:00:00..02:30:00', 'C08') # timerange is relative to the start time (hh:mm:ss)
```

### Starting models 
The above DI example with the `--startfromgsm` starts from a very low resolution global sky model made from VLSS, TGSS, WENSS, and NVSS. It is advisable to use a better starting model (in particular for band4 and band5 observations). Various options exists:
* `--skymodel`: a skymodel in DP3 format, you can make one with [PyBDSF](https://pybdsf.readthedocs.io/en/latest/) and use the the `write_catalog` function (`format='bbs'`).
* `--startfromimage --skymodel=<FITSIMAGE>`: a FITS image (for example one from SPAM named `<SOURCENAME>.SP2B.FITS`)
* `--startfromtgss`: start from a TGSS image (using [SkyView](https://skyview.gsfc.nasa.gov/)), most useful for band2 (and maybe band3)  


## Direction-dependent self-calibration

It is best to run this step in a separate directory from the direction-independent self-calibration step above to avoid mixing up output.