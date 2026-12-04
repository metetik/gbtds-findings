# Candidates

> Türkçesi: [README.tr.md](README.tr.md)

Each released candidate gets its own folder, `candidates/<ID>/`, where the ID is `GBTDS-FFP-YYYY-NNN` (year of the peak, running number).

| File | Contents |
|---|---|
| `lightcurve.csv` | Forced difference photometry at the candidate position (columns in `docs/formats.md`). |
| `fit.json` | PSPL fit: t0, tE, u0, source flux, blend flux, uncertainties, χ²/dof. |
| `checks.md` | The release checklist below, with the evidence for each item. |
| `figure.png` | Light curve with the fit and residuals, plus difference-image stamps at the peak. |
| `used_observations.csv` | The observations used (input to the MAST DOI). |
| `environment.txt` | Package versions and pipeline commit. |
| `summary.tr.md` | A short Turkish summary for the announcement. |

## Release checklist (candidate, T2)

1. Not a moving object: no crossing found, and the peak position does not drift between epochs.
2. Not persistence: no saturated or bright source on the same pixels in earlier exposures.
3. Not a sky offset: the control-position offset for those epochs is in its usual range, and the corrected difference flux is used.
4. Neighbouring epochs agree: a smooth rise and fall, not a single-epoch jump.
5. Star-like shape: low mirror S/N; the difference stamp looks like the PSF.
6. Seen at more than one dither or detector position, where available.
7. Not a known variable: no match in the Gaia DR3 variable catalogue or in OGLE variable lists.
8. Reasonable PSPL fit (χ²/dof ≲ 2), and the classifier's microlensing probability is above threshold.

## Strong candidate (T3)

T2, plus at least two of:

- (a) an independent re-measurement (another reference image, or forced photometry on calibrated images);
- (b) a match with the official alert stream (RAPID) or with official GBTDS pipeline output;
- (c) achromatic amplitude, if a second filter exists;
- (d) no earlier variability at that position in OGLE, KMTNet or MOA archives.
