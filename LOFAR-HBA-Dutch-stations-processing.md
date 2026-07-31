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

```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py -i <imageDD_target> --auto --DDE --imsize=<imsize> <yourtarget.extracted.ms>
```

---

## What `--auto` does in DI mode (LOFAR HBA, Dutch-only)

When `--auto` is used for LOFAR HBA Dutch stations-only data and without `--DDE`, facetselfcal sets/tunes the following:

- enables `--forwidefield`
- enables `--update-uvmin` if the user did not set it
- enables `--autofrequencyaverage` if the user did not set it
- enables `--update-multiscale` for HBA if the user did not set it
- sets `--usemodeldataforsolints=True`
- if `--start=0` and `--stop` is not set, defaults to `--stop=10`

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

- `--uvminim=10` in DDE mode for LOFAR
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
