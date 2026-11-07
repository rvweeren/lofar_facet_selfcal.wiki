## Processing MWA data with facetselfcal

This page describes a typical self-calibration workflow for Murchison Widefield Array (MWA) data. The example combines several MWA observations of the same field around 200–230 MHz. For the shared facetselfcal concepts and options, see [FACETSELFCAL-OVERVIEW](FACETSELFCAL-OVERVIEW).

> [!WARNING]
> MWA support in facetselfcal is new and has been tested on a limited set of observations only. Inspect the images, the solution plots and the HTML report carefully.

### Input data requirements

The input Measurement Sets must contain all four correlation products (`XX, XY, YX, YY`). Complete the instrumental calibration (bandpass and flux scale) before running facetselfcal, and inspect the calibrated data before continuing.

facetselfcal recognises MWA data from the `TELESCOPE_NAME` (`MWA`) in the `OBSERVATION` table. The usual check that each MS has more than 20 time slots is skipped for MWA, because MWA observations are often short snapshots.

Several observations of the same field (for example, snapshots from different nights) can be given together. They are imaged jointly, while the calibration solutions are determined per MS. With many input MSs, or many stations per MS, turn off the per-MS diagnostic plots (see below).

### Direction-independent self-calibration

An example direction-independent self-calibration run on six MWA observations is:

```bash
python /<path>/lofar_facet_selfcal/facetselfcal.py \
    -i imageDI_MWA \
    --skip-solution-plotting \
    --skip-Ateam-plotting \
    --skip-time-coverage-plotting \
    --skip-UV-coverage-plotting \
    --fitspectralpol=3 \
    --solint-list="['2min','10min']" \
    --soltype-list="['scalarphase','complexgain']" \
    --soltypecycles-list=[0,2] \
    --smoothnessconstraint-list=[8,20] \
    --robust=-0.5 \
    --imsize=2048 \
    --pixelscale=6.0 \
    --channelsout=4 \
    --niter=45000 \
    --multiscale \
    --multiscale-start=1 \
    --uvminim=60 \
    --start=0 \
    --stop=3 \
    --disable-primary-beam \
    obs1.ms obs2.ms obs3.ms obs4.ms obs5.ms obs6.ms
```

Notes on these settings:

- `--skip-solution-plotting`, `--skip-Ateam-plotting`, `--skip-time-coverage-plotting` and `--skip-UV-coverage-plotting` turn off the diagnostic plots that facetselfcal makes for every input MS: the losoto solution plots, the A-team distance plots, the time-coverage plots and the UV-coverage plots. MWA processing often combines a large number of short observations, and making these plots for every MS can then take most of the run time. The solution plots are also slow for each single MS, because an MWA observation has many stations (128 or more tiles) and the plots show the solutions of every station. Leave out `--skip-solution-plotting` (or rerun a single cycle without it) when you want to inspect the solutions.
- `--pixelscale` must be set: facetselfcal has no default pixel scale for the MWA, because the resolution depends strongly on the array configuration (compact or extended) and the frequency. Sample the synthesized beam with at least 4–5 pixels; the example uses 6″ pixels for a restoring beam of about 60″ × 45″. Together with `--imsize`, it sets the imaged field of view (here 2048 × 6″ ≈ 3.4°).
- `--solint-list` and `--soltype-list`: a fast `scalarphase` solve (2 min) from the first cycle, and a slower `complexgain` solve (10 min) from cycle 2 onwards (`--soltypecycles-list=[0,2]`). `complexgain` solves the `XX` and `YY` gains separately, which helps to correct residual differences between the two dipole polarizations.
- `--smoothnessconstraint-list=[8,20]`: the smoothness constraints in MHz. For a bandwidth of about 30 MHz these keep the solutions smooth across the band while following the frequency dependence of the ionospheric phases.
- `--uvminim=60`: excludes baselines shorter than 60λ from imaging (the default for non-LOFAR telescopes is 10λ). This suppresses the diffuse Galactic emission that the short MWA baselines are sensitive to. The solves use the MWA default inner uv-cut of 250λ (change it with `--uvmin`). For data from the compact configuration, which has only short baselines, check that enough data remain above this cut, and lower `--uvmin` if needed.
- `--robust=-0.5` is also the default for the MWA.
- `--disable-primary-beam` stops WSClean from applying the primary beam, because the input data in this example were already corrected for the beam in the phase center. See [Primary beam](#primary-beam) before you remove it.

With the 1.28 MHz channels of the example data and a 3.4° image, facetselfcal warns about bandwidth smearing at the edge of the image. Data with a finer frequency resolution, or a smaller image, avoid this.

Adjust the image size, solution intervals, smoothness constraints and number of cycles to the observation and the available computing resources.

### Primary beam

When the primary beam is not disabled, WSClean applies the MWA primary beam through EveryBeam (with `-apply-primary-beam` or, for DD runs, `-apply-facet-beam`). facetselfcal then downloads the MWA full embedded element beam model (`mwa_full_embedded_element_pattern.h5`) to `mwapy/data/` in the run directory, if it is not already present. If `mwa_full_embedded_element_pattern.h5` is already in the run directory, it is moved to `mwapy/data/` instead of downloaded. This requires internet access on the first run.

facetselfcal checks whether the imaged field of view is small enough for a reliable beam correction, using a primary beam FWHM of 25° at 150 MHz, scaled with frequency. If the image is too large, `--disable-primary-beam` is enforced automatically.

> [!IMPORTANT]
> The beam correction in WSClean assumes that the visibilities still contain the full primary beam. MWA calibration often already corrects the data for the beam in a specific direction (for example, the phase center). If your data are already beam-corrected, WSClean would apply the beam a second time and the flux densities would be wrong. Check how your data were calibrated before you decide whether WSClean may apply the beam. If they are beam-corrected, or if you are not sure, use `--disable-primary-beam`.

The example above sets `--disable-primary-beam` because its input data were already corrected for the beam in the phase center, so WSClean does not apply it again. Unlike for MeerKAT, uGMRT and the VLA, facetselfcal has no separate image-based primary beam correction for the MWA. With `--disable-primary-beam`, the images therefore contain only the beam correction that was already applied to the data.

### Extraction

To speed up the next steps, a region of interest can be extracted after the final DI cycle with a DS9 region file. For example, add:

```bash
--remove-outside-center \
--remove-outside-center-box=target_region.reg \
--remove-outside-center-avgtimestep=2
```

`--remove-outside-center-avgtimestep=2` averages the extracted data in time by a factor of 2. If the DI self-calibration has already finished, rerun only the last cycle with `--start=3 --stop=3` and the extraction options. The extracted MSs are written as `<obs>.ms.copy.extracted`. For all extraction options, see [Extraction options in facetselfcal](FACETSELFCAL-OVERVIEW#extraction-options-in-facetselfcal).

### Direction-dependent self-calibration

For direction-dependent calibration and the directions file format, see the [direction-dependent section of the MeerKAT page](MeerKAT-processing#direction-dependent-self-calibration). Of the antenna-constraint selectors (`--antennaconstraint-list`), only `all` is available for the MWA.

## Defaults and automatic behavior (MWA)

- `--robust`: `-0.5`.
- `--uvmin` (solves): `250`λ. `--uvminim` (imaging): `10`λ.
- `--pixelscale`: no default; it must be set.
- `--noarchive`: enforced.
- Reference antenna: chosen from a predefined list of tiles.
- Primary beam: applied by WSClean/EveryBeam unless `--disable-primary-beam` is set or the image is too large (safe field of view based on a 25° FWHM at 150 MHz). The MWA beam model is downloaded automatically when needed. This default assumes that the data have not been corrected for the beam already; use `--disable-primary-beam` if they have.
- The minimum-number-of-time-slots check is skipped.
