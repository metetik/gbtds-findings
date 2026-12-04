# Acknowledgments and data citation

> Türkçesi: [ACKNOWLEDGMENTS.tr.md](ACKNOWLEDGMENTS.tr.md)

Every release and every note based on this repository includes the three parts below. Copy the wording from the official pages **on the day of publication**; they change.

## 1. Roman data

Use the standard text on the Roman acknowledgments page: <https://roman-docs.stsci.edu/acknowledgements>. It starts with "This work is based [in part] on observations made with the NASA Nancy Grace Roman Space Telescope" and ends by naming the survey and program ID.

| Data | Survey / program | ID |
|---|---|---|
| Galactic Bulge Time Domain Survey | GBTDS | 1420 |
| Commissioning data | The commissioning program the data came from | from the file header |

## 2. MAST

Add the MAST sentence from the same page. If the work used the Roman Research Nexus, add its sentence too. This project currently does not.

## 3. Data DOI

MAST asks that every paper cite a DOI for the exact data it used (<https://archive.stsci.edu/publishing/data-attributions>).

1. The pipeline writes the observations it read to `mast/used_observations.csv` (columns `obs_id`, `file_name`, `program_id`, `filter`, `mjd`).
2. Upload that list to the MAST DOI portal (up to about 10,000 observations). For larger sets, request a bulk DOI from archive@stsci.edu.
3. Cite the DOI near the end of the Data section. In AASTeX, use `\dataset[DOI]{https://doi.org/...}`.

## 4. Software

Cite the packages the release used, with versions: `roman_datamodels`, `astropy`, `numpy`, `scipy`, `pandas`, `tabpfn`. The list for each release is in its `environment.txt`.
