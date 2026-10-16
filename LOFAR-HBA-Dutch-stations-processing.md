## LOFAR HBA Dutch stations-only processing with facetselfcal (`--auto`)

This page summarizes what `--auto` does for LOFAR HBA when running with Dutch stations only (not international-baseline mode).

For shared option behavior and extraction details, see [FACETSELFCAL-OVERVIEW](FACETSELFCAL-OVERVIEW).

---

## Typical usage

### Direction-independent (DI) auto run

```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py -i <imageDI_target> --auto <yourtarget.ms>
```

### Direction-dependent (DD) auto run

Here `<yourtarget.ms>.copy.extracted` stands for the extracted Measurement Set produced by the DI step (its exact name is written to `misc/extracted_ms.txt`), and `<imsize>` is the image size printed in the terminal after extraction. See [Extraction options in facetselfcal](FACETSELFCAL-OVERVIEW#extraction-options-in-facetselfcal).

```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py -i <imageDD_target> --auto --DDE --imsize=<imsize> <yourtarget.ms>.copy.extracted
```

---

## What `--auto` does in DI mode (LOFAR HBA, Dutch-only)

When `--auto` is used for LOFAR HBA Dutch stations-only data without `--DDE`, facetselfcal sets or tunes the following:

- enables `--forwidefield`
- enables `--update-uvmin` if the user did not set it
- enables `--autofrequencyaverage` if the user did not set it
- enables `--update-multiscale` for HBA if the user did not set it
- sets `--usemodeldataforsolints=True`
- if `--start=0` and `--stop` is not set, defaults to `--stop=10` (the general facetselfcal default)

### What is solved in auto DI mode

Unless you override them, the starting solve types come from the general facetselfcal defaults:

- `--soltype-list="['tecandphase','tecandphase','scalarcomplexgain']"`
- `--soltypecycles-list=[0,999,3]`
- `--smoothnessconstraint-list=[0.,0.,5.]`

In practice for LOFAR HBA Dutch-only DI auto mode this means:

1. **First `tecandphase` solve**  
   This is the main fast solve at the start of the DI loop. It solves for:
   - **TEC**: the dispersive ionospheric term
   - **phase**: the non-dispersive phase term

2. **Second `tecandphase` entry**  
   This is not always active. During the automatic solint calculation, facetselfcal can repurpose it as an extra constrained solve if the source is too weak for a stable all-array fast solve. In that case it can split the solve into:
   - a **core-constrained** solve first
   - optionally a **remote** solve as the following perturbation

3. **`scalarcomplexgain` solve**  
   This is the slower amplitude and phase solve in Stokes I, intended to capture bandpass-like and gain-amplitude structure after the fast phase/TEC corrections have stabilized the data.

### How auto DI determines solution intervals

With `--usemodeldataforsolints=True`, facetselfcal recomputes solution intervals during the run from the current `MODEL_DATA`.

It estimates, per MS, the compact-model:

- flux
- noise
- integration time
- channel width

and then updates the solve settings from those quantities.

For LOFAR HBA Dutch-only data this means:

- the first `tecandphase` solint is recomputed from the model S/N each cycle
- if that solve would be too difficult on the full Dutch array, facetselfcal can switch to a **core-only** solve first
- if conditions allow, the next perturbation can be turned into a **remote** solve
- otherwise that second step is disabled

For `scalarcomplexgain`:

- the solint is also recomputed from model S/N
- it is prevented from becoming unrealistically short or long
- if the data are too weak for a stable frequency-dependent gain solve, facetselfcal can switch to a solve with antenna constraint `all` and `nchan=0` (no frequency dependence)
- if the target is too faint for a meaningful slow gain solve, that solve can be disabled

### How auto DI sets smoothness constraints

For the default LOFAR HBA Dutch-only DI chain:

- the `tecandphase` solves start with no frequency smoothness constraint (`0.0`)
- the `scalarcomplexgain` solve starts with `5 MHz`

During the automatic gain-solve update, facetselfcal can increase the gain smoothness constraint:

- shorter/stronger gain solves keep about `5 MHz`
- slower/weaker gain solves are increased to about `15 MHz`

So in practice, the smoothness for `scalarcomplexgain` is not fixed: it is adjusted according to the estimated gain-solve difficulty from the current model.

Relevant default values (if not set by user):

- `--pixelscale=1.5` (HBA Dutch-only)
- `--uvminim=80` (DI LOFAR default)
- `--robust=-0.5`
- `--channelsout=6` when `--channelsout=auto`
- `--fitspectralpol=3` for `channelsout=6` when `--fitspectralpol=auto`

Flagging behavior with DI auto:

- because `--forwidefield` is enabled, facetselfcal sets `--doflagging=False` and disables `--clipsolutions` (see [Solution-based flagging (`--doflagging`)](FACETSELFCAL-OVERVIEW#solution-based-flagging---doflagging)).

Optional dynamic update:

- if `--update-channelsout` is explicitly enabled, `channelsout` can increase with image dynamic range during self-calibration.

---

## What `--auto` does in DD mode (LOFAR HBA, Dutch-only)

When `--auto --DDE` is used for LOFAR HBA Dutch stations-only data, facetselfcal applies DD-specific auto settings:

- sets `--usemodeldataforsolints=False`
- if no `--facetdirections` are provided, enables `--auto-directions`
- enables `--mask-extended` if not set by user
- enables `--multiscale` if not set by user
- sets `--multiscale-start=0`
- keeps `--forwidefield` enabled

DD solve list defaults set by auto:

- `--soltype-list="['scalarphase','scalarcomplexgain','scalarphase','scalarcomplexgain']"`
- `--soltypecycles-list=[0,2,4,999]`
- `--solint-list="['32sec','20min','192sec','60min']"`
- `--smoothnessconstraint-list=[25,15,25,15]`
- `--antennaconstraint-list="[None,None,'core',None]"`
- `--antenna-averaging-factors-list="['superterp:8,corebutsuperterp:4,closeremote:2,mediumremote:1,distantremote:1',None,None,None]"`
- `--antenna-smoothness-factors-list="['core:1,remote:0.5',None,None,None]"`

Imaging defaults relevant for DD:

- `--uvminim=10` in DDE mode for LOFAR (instead of `80`)
- `--pixelscale=1.5` remains the HBA Dutch-only default if not explicitly changed

### How `--auto-directions` behaves in LOFAR DD

If enabled (automatically when `--auto --DDE` is used without a direction file), directions are re-estimated per DD cycle from the current image:

1. Build calibration-error maps at multiple scales.
2. Detect and merge artifact candidates.
3. Remove close duplicates and cap the number of directions based on cycle and imaged area.
4. Write cycle-specific direction files used by the solver.

Output is written to:

- `directions/directions_XXX.txt`
- `facet_regions/directions_XXX.reg`
- diagnostics under `errormaps_dd/` and `plots/`

If too few directions remain, provide manual directions with `--facetdirections`.
