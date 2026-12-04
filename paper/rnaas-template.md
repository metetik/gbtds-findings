# RNAAS template: short microlensing candidate

> Türkçesi: [rnaas-template.tr.md](rnaas-template.tr.md)

Limits (RNAAS guidelines, check again before submitting): 1,500 words including title, headers, caption and references; abstract at most 150 words; **one** figure **or** one table; no author fee. Notes usually appear within about three business days.

Word budget: title 20 · abstract 150 · 1 Introduction 150 · 2 Data 150 · 3 Method 350 · 4 Candidate 300 · 5 Checks 200 · caption 80 · acknowledgments 60 · references 40.

---

**Title:** A short-timescale microlensing candidate in early Nancy Grace Roman Space Telescope Galactic Bulge data

**Author:** Muhammed Emin Tetik — Independent researcher, ORCID 0000-0003-1742-4160

**Abstract (≤150 words).** We report [ID], a [tE]-day microlensing candidate found in public Roman WFI [filter] data of the Galactic bulge taken during [commissioning / GBTDS season]. The event was found with catalog-free difference imaging and forced photometry, and survives checks against moving objects, detector persistence, subtraction residuals and known variables. A point-source point-lens fit gives t0 = [ ], tE = [ ] d and u0 = [ ]. Its timescale is consistent with a [free-floating planet / low-mass lens], but a single event of this kind cannot establish the lens mass. Light curve, fit and code are available at [Zenodo DOI].

**1 Introduction.** Why short events matter (free-floating planet demographics); Roman's cadence; one sentence on this independent search.

**2 Data.** Program and ID (GBTDS 1420 or the commissioning program), detector, filter, number of epochs, time span, cadence. The MAST DOI for the observations used.

**3 Method.**
- Reference image and spatially varying kernel fit (DIA).
- Detection on the difference images; forced photometry at detections and at random control positions; per-epoch control-median offset removed.
- Moving-object rejection.
- PSPL fit; classifier (TabPFN) trained on injected events in real control light curves.
- Completeness and false-alarm numbers from injection tests.

**4 Candidate.** Position, peak time, fit parameters with uncertainties, χ²/dof. Figure: light curve with fit and residuals; inset difference stamps at peak and baseline.

**5 Checks.** The release checklist (persistence, moving object, sky offset, neighbouring epochs, PSF shape, dithers, known variables) and the independent evidence that raised it to a strong candidate.

**Acknowledgments.** Roman + MAST text from `ACKNOWLEDGMENTS.md`, with program ID.

**Data availability.** Zenodo DOI of this repository's release; MAST data DOI.

**References.** Paczyński (1986); Alard & Lupton (1998); Roman User Documentation (2022-); TabPFN-3.5 technical report (arXiv:2609.17895); the Roman Core Community Survey report (arXiv:2505.10574).
