## Processing ASKAP Data with facetselfcal

For ASKAP processing with `facetselfcal`, the expected starting point is data that have already been processed by the standard ASKAP reduction pipeline.
Primary-beam correction is not handled by facetselfcal and must be applied by the user.

As with other telescopes, a typical workflow is:
1. Run direction-independent (DI) self-calibration.
2. Optionally extract a smaller region to speed up DD processing.
3. Run direction-dependent (DD) self-calibration using a directions file.

For a description of core self-calibration controls (solution types, intervals, smoothness, and cycle logic), see [Basic direction-independent self-calibration settings](FACETSELFCAL-OVERVIEW#basic-direction-independent-self-calibration-settings).
For telescope-specific defaults and automatic behavior, see [Defaults and automatic behavior (ASKAP)](#defaults-and-automatic-behavior-askap). For generic extraction behavior and list-based calibration controls, see [FACETSELFCAL-OVERVIEW](FACETSELFCAL-OVERVIEW).

---

## Direction-independent self-calibration (example: 800-1088 MHz)

```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py -i imageDI --robust=0 --forwidefield --noarchive \
    --fitspectralpol=7 --solint-list="['1min','30min','30min']" \
    --soltype-list="['scalarphase','scalarcomplexgain','complexgain']" \
    --soltypecycles-list=[0,2,4] --smoothnessconstraint-list=[100.,100.,100.] \
    --imsize=7200 --pixelscale=2 --channelsout=8 --niter=45000 --start=0 --stop=6 \
    --multiscale --multiscale-start=0 --parallelgridding=4 --multiscalemaxscales=6 \
    --paralleldeconvolution=1200 --remove-outside-center --remove-outside-center-box=3 \
    <your_target.ms>
```

### Note on extraction in the DI step

The options:

```bash
--remove-outside-center --remove-outside-center-box=3
```

create an extracted dataset covering a `3 x 3` degree region, intended for subsequent DD calibration. The extracted Measurement Set is named `<your_target.ms>.copy.extracted` (see the [extraction section](FACETSELFCAL-OVERVIEW#extraction-options-in-facetselfcal)).

- If you do not plan to run DD, you can remove these options.
- If you do plan to run DD, adjust the extraction size to your science target and field.

For full extraction behavior and all extraction modes, see [Extraction options in facetselfcal](FACETSELFCAL-OVERVIEW#extraction-options-in-facetselfcal).

---

## Direction-dependent self-calibration (example)

```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py -i imageDD --robust=0 --skipbackup --forwidefield \
    --noarchive --fitspectralpol=7 --solint-list="['1min','3min','30min']" \
    --soltype-list="['scalarphase','scalarphase','scalarcomplexgain']" \
    --soltypecycles-list=[0,0,1] --smoothnessconstraint-list=[100.,150.,100.] \
    --imsize=5400 --pixelscale=2 --channelsout=8 --niter=40000 --start=0 --stop=5 \
    --multiscale --multiscale-start=0 --parallelgridding=5 --multiscalemaxscales=6 \
    --paralleldeconvolution=1200 --DDE --ddpsfgrid=3 --facetdirections=directions.txt \
    --antennaconstraint-list="['core',None,None]" \
    <your_target.ms>.copy.extracted
```

Here `--imsize=5400` covers the extracted `3 x 3` degree region with `--pixelscale=2`.

---

## Example `directions.txt`

Directions can be handpicked (for example in DS9 by inspecting DI/DD images):

```text
#RA DEC start solints smoothness soltypelist_includedir
255.6321173 -79.3199021 0 ['32sec','1min','20min'] [50,75,10] [True,True,True]
250.3772287 -78.8696388 0 ['2min','4min','60min'] [100,150,100] [True,True,True]
263.6294995 -79.8025368 0 ['1min','3min','60min'] [100,150,100] [True,True,True]
262.5670819 -79.0884724 0 ['1min','3min','60min'] [100,150,100] [True,True,True]
261.5275992 -78.5853316 0 ['1min','3min','60min'] [100,150,100] [True,True,True]
257.0264932 -78.2236613 0 ['1min','3min','60min'] [100,150,100] [True,True,True]
254.3671809 -79.7124638 0 ['1min','3min','60min'] [100,150,100] [True,True,True]
257.0288632 -80.0444420 0 ['1min','3min','60min'] [100,150,100] [True,True,False]
258.1397011 -79.1231119 0 ['1min','3min','60min'] [100,150,100] [True,True,True]
261.7221000 -78.8456017 0 ['1min','3min','60min'] [100,150,100] [True,True,True]
254.5139036 -78.1059148 0 ['1min','3min','60min'] [100,150,100] [True,True,True]
```

Ensure the per-direction list lengths match your `--soltype-list`. In this example the last direction is excluded from the `scalarcomplexgain` solve.
The per-direction columns (`start`, `solints`, `smoothness`, `soltypelist_includedir`) are described in the [directions file section of the MeerKAT page](MeerKAT-processing#direction-dependent-self-calibration).

---

## Defaults and automatic behavior (ASKAP)

If options are not explicitly set, facetselfcal applies ASKAP-related defaults:

- `--pixelscale` (if omitted):
  - `< 1.0 GHz`: `2.0` arcsec
  - `1.0-1.4 GHz`: `1.5` arcsec
  - `1.4-2.0 GHz`: `1.0` arcsec
- `--channelsout=auto`: resolves to `8` for ASKAP.
- `--fitspectralpol=auto`: derived from `channelsout`; with `channelsout=8` this becomes `fitspectralpol=5`.
- `--robust` (if omitted): defaults to `-0.5`.
- `--uvminim` (if omitted): defaults to `10` (same non-LOFAR default).

Notes:

- The examples above use `--fitspectralpol=7`, which is an intentional override relative to the `auto` value.
- `--forwidefield` sets `--doflagging=False` and disables `--clipsolutions` (see [Solution-based flagging (`--doflagging`)](FACETSELFCAL-OVERVIEW#solution-based-flagging---doflagging)).
- If `--parallelgridding=0` or `--paralleldeconvolution=0`, these are auto-tuned from image size.
- If extraction uses `--remove-outside-center-box=auto`, the ASKAP minimum extraction size is tied to primary-beam scaling (`1.83 * (850 MHz / frequency)` in degrees).
- There is no ASKAP-specific `--auto` preset comparable to LOFAR and MeerKAT, so manual tuning of key parameters is expected.
