# Data formats

> Türkçesi: [formats.tr.md](formats.tr.md)

## `lightcurve.csv`

One row per epoch at the candidate position.

| Column | Type | Meaning |
|---|---|---|
| `mjd` | float | Mid-exposure time, MJD (TDB). |
| `exposure_id` | str | Roman exposure identifier. |
| `filter` | str | WFI filter. |
| `flux_diff` | float | Difference flux after subtracting the per-epoch control offset. |
| `flux_err` | float | 1σ uncertainty, rescaled so control positions have unit scatter. |
| `ctrl_offset` | float | Median control χ for the epoch (already removed from `flux_diff`). |
| `peak_snr` | float | S/N of the strongest pixel in the difference stamp. |
| `mirror_snr` | float | S/N of the opposite-sign peak (dipoles and subtraction residuals). |
| `peak_dx`, `peak_dy` | float | Offset of the peak from the forced position, in pixels. |
| `x_det`, `y_det` | float | Position on the detector, in pixels. |
| `coverage` | float | Fraction of the PSF footprint with valid pixels. |
| `dq` | int | Combined data-quality flags of the footprint. |

Flux units are stated in each release's `fit.json` (`flux_unit`).

The `classifier` object in `fit.json` holds TabPFN outputs and is licensed under CC BY-NC 4.0 (non-commercial); every other field is CC BY 4.0. See `LICENSE-data.md`.

## `fit.json`

```json
{
  "id": "GBTDS-FFP-2026-001",
  "ra": 0.0, "dec": 0.0,
  "model": "PSPL",
  "t0": 0.0, "tE": 0.0, "u0": 0.0,
  "f_source": 0.0, "f_blend": 0.0,
  "errors": {"t0": 0.0, "tE": 0.0, "u0": 0.0},
  "chi2_dof": 0.0, "n_epochs": 0,
  "classifier": {"method": "tabpfn", "p_microlensing": 0.0, "license": "CC-BY-NC-4.0"},
  "flux_unit": "",
  "level": "T2"
}
```
