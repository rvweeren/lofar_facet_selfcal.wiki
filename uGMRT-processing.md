
## Processing uGMRT Data with facetselfcal

***
> [!WARNING]
> uGMRT data processing with facetselfcal is still experimental (code below requires facetselfcal version 17.14.0 or higher)


---

For telescope-specific defaults and automatic behavior, see [Defaults and automatic behavior (uGMRT/GMRT)](#defaults-and-automatic-behavior-ugmrtgmrt). For generic extraction behavior and list-based calibration controls, see [FACETSELFCAL-OVERVIEW](FACETSELFCAL-OVERVIEW).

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
    --niter=1000 --aoflagger --aoflagger-strategy=bandpass1GMRT_StokesI.lua \
    --imsize=1024 --soltype-list="['complexgain']" --solint-list="['5sec']" \
    --soltypecycles-list=[0] --smoothnessconstraint-list="[0.]" --msinnchan=2688 --msinstartchan=30 \
    --robust=-0.25 --forwidefield --skymodelsetjy --no-aoflaggerbeforeavg \
    --ampresetvalfactor=100 --bandpass --bandpass-stop=1 \
    --keepusingstartingskymodel --aoflagger-correcteddata \
    --aoflagger-strategy-correcteddata=bandpass2GMRT_RRLL.lua <your.ms.3C147>
```

This facetselfcal run produces a solution file `bandpass_skyselfcalcycle001_your.ms.3C147.copy.avg.h5` (or similar). 

> [!NOTE]
> This step requires a Singularity container with CASA installed (because of the `--skymodelsetjy`). Alternatively, if you do not have Singularity container with CASA installed you can use a LOFAR (DP3 format) skymodel, see [below](https://github.com/rvweeren/lofar_facet_selfcal/wiki/uGMRT-processing#other-bandpass-calibrator-models).


### Optimizing GMRT Data Selection

When reducing GMRT data, the parameters `--msinstartchan` and `--msinnchan` are critical for isolating the frequency range with good sensitivity. These parameters define the sub-selection of channels from the original observation:

* **`--msinstartchan=<value>`**: Specifies the index of the starting channel.
* **`--msinnchan=<value>`**: Specifies the total number of channels to include.

The final selected channel range spans from `msinstartchan` to `msinstartchan + msinnchan`. The optimal values depend on your total recorded channels (typically 2048 or 4096) and the specific frequency band used.

#### Calculating Parameters Automatically
If the desired frequency range is known, you can use the `facetselfcal` utility to calculate the correct values for your Measurement Set (MS). This will also ensure that the output MS of `facetselfcal` can be averaged by factors of 3 and 4 in frequency later (i.e., the number of output frequency channels will be divisible by 3 and 4).

```python
import sys
# Update the path to your local lofar_facet_selfcal installation
sys.path.insert(1, "/<path>/lofar_facet_selfcal/")
from facetselfcal.main import *

# Define input parameters:
ms_name = 'your.ms' # this should be a dataset where no cutting was done before with msinnchan and msinstartchan
f_min = 555.e6   # Minimum usable frequency in Hz
f_max = 812.5e6 # Maximum usable frequency in Hz

# Calculate the required startchan and nchan
get_startchan_nchan(get_frequencies_from_ms(ms_name), f_min, f_max)
```


### Removing bad antennas from the bandpass solutions

Carefully inspect the bandpass solutions plots to find bad antennae. The plots can be found in the directory solution_plots_<your.ms.3C147>.copy.avg (or similar). Bad antenna can then be flagged on the facetselfcal **input** MS as follows:

```python
import sys
sys.path.insert(1, "/<path>/lofar_facet_selfcal/")
from facetselfcal.main import *
flag_antenna_taql('<your.ms.3C147>',['C05','W04'])
```

After flagging rerun the facetselfcal bandpass calibration using precisely the same command. Verify that the bad antenna solutions are not visible anymore in the plots. Alternatively, you can rerun the facetselfcal bandpass calibration by adding the option `--flag-antenna-list="['C05','W04']"` to the command.

 
### Other bandpass calibrator models
For sources that do not have (detailed) CASA models (e.g., 3C196, 3C380, and 3C295) you can download these LOFAR [LINC](https://git.astron.nl/RD/LINC/-/tree/master/skymodels?ref_type=heads) model and use them as follows:

```bash
python  /<path>/lofar_facet_selfcal/facetselfcal.py -i 3C380_bandpass --uvmin=500 --uvminim=10 \
    --niter=1000 --aoflagger --aoflagger-strategy=bandpass1GMRT_StokesI.lua \
    --imsize=1024 --soltype-list="['complexgain']" --solint-list="['5sec']" \
    --soltypecycles-list=[0] --smoothnessconstraint-list="[0.]" --msinnchan=2688 --msinstartchan=30 \
    --robust=-0.25 --forwidefield --skymodel=3C380_8h_SH.skymodel --no-aoflaggerbeforeavg \
    --ampresetvalfactor=100 --bandpass --bandpass-stop=1 \
    --keepusingstartingskymodel --aoflagger-correcteddata \
    --aoflagger-strategy-correcteddata=bandpass2GMRT_RRLL.lua <your.ms.3C380>
```

### Combining multiple bandpass solutions (optional)
If multiple bandpass H5 solution files were produced (e.g. from separate bandpass calibrator scans), you can optionally merge them into a single solution file with the `merge_bandpass.py` helper script before using it in the DI step:

```bash
python /<path>/lofar_facet_selfcal/submods/merge_bandpass.py merged_output.h5 bandpass_solution1.h5 bandpass_solution2.h5 ... bandpass_solutionN.h5 --phase-from-first
```

This averages the amplitudes of all the input solutions in the output, while `--phase-from-first` copies the phase solutions from the first input file and only merges phases for antennas that are missing there (useful because phases can be less stable to average across scans (e.g., due to the ionosphere), while amplitudes/bandpass shapes tend to be more repeatable). The merged file can then be placed in `/<path>/bandpass_h5/` and referenced with `--preapplybandpassH5-list` (pointing directly to the file rather than using a wildcard).

The script combines the `phase000` and `amplitude000` soltabs over the union of antennas from all inputs, keeping polarizations independent, and weights each input by its number of time slots. Phases are referenced to a common antenna, amplitudes are combined independently, and flags are handled per antenna/frequency/polarization. The output contains two time slots at the global minimum and maximum of the input times.

For the full list of options (e.g. `--method {average,median}`, `--reference-antenna`, `--flag-policy {any,all}`, `--amplitude-from-first`), see:
```bash
python /<path>/lofar_facet_selfcal/submods/merge_bandpass.py -h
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
    --preapplybandpassH5-list="['/<path>/bandpass_h5/bandpass*.h5']" \
    --aoflagger-correcteddata \
    --aoflagger-strategy-correcteddata=spikyGMRT_allvispol.lua --startfromgsm \
    --aoflagger --preapplybandpassH5-updateweights=False \
    --aoflagger-correcteddata-selfcalcycle-list=[3] \
    --aoflagger-afterbandpassapply \
    --aoflagger-strategy-afterbandpassapply=defaultGMRT_allvispol.lua <your.ms.TARGETNAME>
```

Here is it assumed the [bandpass](https://github.com/rvweeren/lofar_facet_selfcal/wiki/uGMRT-processing#bandpass-and-flux-scale-calibration) solution file(s) are matching this pattern location `/<path>/bandpass_h5/*.h5`. If you produced a merged bandpass file, point directly to that file (e.g. `--preapplybandpassH5-list="['/<path>/bandpass_h5/merged_output.h5']"`) and do not use a wildcard.

If `--flag-antenna-list=[<list of antenna names>]` was specified during the bandpass step also add it to the DI step.

Use the same values as in the bandpass step for `--msinstartchan` and `--msinnchan`, [as explained here](https://github.com/rvweeren/lofar_facet_selfcal/wiki/uGMRT-processing#optimizing-gmrt-data-selection)

Carefully inspect the solutions plots to find bad antennae and timeranges for the target field data. The plots can be found in the directory solution_plots_<your.ms.TARGETNAME>.copy.avg (or similar). For example, the first 2.5 hrs of C08 can be flagged on the **input** MS as follows:

```python
import sys
sys.path.insert(1, "/<path>/lofar_facet_selfcal/")
from facetselfcal.main import *
flag_antenna_timerange_ms('<your.ms.TARGETNAME>', '00:00:00..02:30:00', 'C08') # timerange is relative to the start time (hh:mm:ss)
```
Re-run the DI self-calibration after flagging new bad antennas or problematic time ranges.


### Starting models 
The above DI example with the `--startfromgsm` starts from a very low resolution global sky model made from VLSS, TGSS, WENSS, and NVSS. It is advisable to use a better starting model (in particular for band4 and band5 observations). Various options exists:
* `--skymodel`: a skymodel in DP3 format, you can make one with [PyBDSF](https://pybdsf.readthedocs.io/en/latest/) and use the the `write_catalog` function (`format='bbs'`).
* `--startfromimage --skymodel=<FITSIMAGE>`: a FITS image (for example one from SPAM named `<SOURCENAME>.SP2B.FITS`)
* `--startfromtgss`: start from a TGSS image (using [SkyView](https://skyview.gsfc.nasa.gov/)), most useful for band2 (and maybe band3)  

### Extraction

After you are happy with your DI self-calibration carry out an extraction step, following the explanation [here](https://github.com/rvweeren/lofar_facet_selfcal/wiki/FACETSELFCAL-OVERVIEW#extraction-of-region-of-interest-or-splitting-corrected-data). Note that after extraction the imsize corresponding to the extracted region will be printed in the terminal. You can use this one for the direction-dependent self-calibration step below.

## Direction-dependent self-calibration

It is best to run this step in a separate directory from the direction-independent self-calibration step above to avoid mixing up output. An example of a DD-self calibration step would look like:

```bash
python  /<path>/lofar_facet_selfcal/facetselfcal.py -i <imagename> --forwidefield \
    --solint-list="['1min','30min']" --soltype-list="['scalarphase','complexgain']" \
    --nchan-list=[1,1] --soltypecycles-list=[0,1] --smoothnessconstraint-list=[100.,100.] \ 
    --imsize=<set by extracted region> --uvmin=10 --multiscale --multiscale-start=0 --DDE \
    --facetdirection=directions.txt --robust=0 --aoflagger-strategy=spikyGMRT_allvispol.lua \
    --no-aoflaggerbeforeavg --avgfreqstep=4 <your.ms.TARGETNAME.extracted>
```

An example direction.txt file:
```
#RA DEC start solints smoothness soltypelist_includedir
232.5170019 60.4056949 0 ['1min','2min'] [75,40] [True,True] # bright source
232.2339306 59.8700401 0 ['4min','30min'] [150,120] [True,True]
232.8301263 59.9264713 0 ['4min','30min'] [150,120] [True,True]
232.3397824 60.8176331 0 ['4min','30min'] [150,120] [True,True]
232.5042433 59.9051482 0 ['4min','30min'] [150,120] [True,True]
```

As a general rule, pick sources with a peak flux higher than about 10 mJy for band4 observations. More information about the direction file format can be found [here](https://github.com/rvweeren/lofar_facet_selfcal/wiki/MeerKAT-processing#direction-dependent-self-calibration). Sources with a peak flux larger than 0.1 Jy or so will require more customized setting to produce the best results.

---

## Defaults and automatic behavior (uGMRT/GMRT)

If options are not explicitly set, facetselfcal applies GMRT-related defaults:

- `--pixelscale` (if omitted):
  - Band 2 (`< 250 MHz`): `3.0` arcsec
  - Band 3 (`250-500 MHz`): `1.25` arcsec
  - Band 4 (`500-1000 MHz`): `0.75` arcsec
  - Band 5 (`>= 1.0 GHz`): `0.35` arcsec
- `--channelsout=auto`: resolves to `8` for GMRT.
- `--fitspectralpol=auto`: derived from `channelsout`; with `channelsout=8` this becomes `fitspectralpol=5`.
- `--robust` (if omitted): defaults to `-0.5`.
- `--uvminim` (if omitted): defaults to `10` for non-LOFAR telescopes.

Notes:

- In current facetselfcal, there is no dedicated GMRT-specific `--auto` preset block comparable to MeerKAT, so manual tuning of key settings is generally expected.
- `--forwidefield` sets `--doflagging=False` and disables `--clipsolutions` (see [Solution-based flagging (`--doflagging`)](FACETSELFCAL-OVERVIEW#solution-based-flagging---doflagging)).
- If `--parallelgridding=0` or `--paralleldeconvolution=0`, these are auto-tuned from image size (for GMRT, `paralleldeconvolution` is set to `1200` for sufficiently large images).
- If extraction uses `--remove-outside-center-box=auto`, the minimum extraction size for GMRT uses primary-beam scaling.