# gbtds-findings

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24845645.svg)](https://doi.org/10.5281/zenodo.24845645)

Results, data products and code from an independent search for short microlensing events, including free-floating planet candidates, in public data from the Nancy Grace Roman Space Telescope Galactic Bulge Time Domain Survey (GBTDS).

> Türkçesi: [README.tr.md](README.tr.md)

**Status:** v0.1 — method, release checklist and formats published before any data were examined. No candidates have been released yet.

## What is here

| Path | Contents |
|---|---|
| `candidates/` | One folder per released candidate: light curve, fit, checks, figure. See [candidates/README.md](candidates/README.md). |
| `docs/formats.md` | Column definitions for light curves and candidate tables. |
| `paper/` | Research Note (RNAAS) and announcement templates. |
| `pipeline/` | The analysis code, cleaned for public use (added before the first release). |
| `ACKNOWLEDGMENTS.md` | Required acknowledgment and data-citation text for Roman and MAST data. |
| `CITATION.cff` | How to cite this repository. |

Every document has a Turkish translation next to it (`*.tr.md`).

## Method in brief

1. Catalog-free difference imaging (DIA) on Roman WFI Level 2 images: a spatially varying convolution kernel matches a reference image to each epoch.
2. Forced photometry at every DIA detection and at random control positions. The median control χ per epoch is subtracted to remove the residual sky offset left in the difference image.
3. Moving-object (asteroid) crossings are rejected from the epoch-to-epoch motion of the peak.
4. Point-source point-lens (PSPL) fits and a tabular foundation-model classifier (TabPFN) rank microlensing candidates against variables and artifacts.
5. Each candidate passes a fixed list of checks before release (see `candidates/README.md`).

## Evidence levels

- **Candidate (T2):** all internal checks pass. Released here with a Zenodo DOI.
- **Strong candidate (T3):** at least two independent lines of evidence in addition. Described in a Research Note.

A single short event does not prove a free-floating planet. Findings here are always described as candidates.

## Data

All Roman science data are public with no exclusive-access period and are served by MAST. Each release lists the exact observations it used and cites a MAST DOI for them.

## License

Code: MIT (see `LICENSE`). Data products and text: CC BY 4.0, except TabPFN classifier outputs, which are CC BY-NC 4.0 (see `LICENSE-data.md`). TabPFN is not included; it is licensed separately by Prior Labs for non-commercial use.
