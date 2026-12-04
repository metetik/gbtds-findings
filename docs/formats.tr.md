# Veri biçimleri

> English: [formats.md](formats.md)

## `lightcurve.csv`

Aday konumunda her epoch için bir satır.

| Sütun | Tür | Anlam |
|---|---|---|
| `mjd` | float | Pozun orta zamanı, MJD (TDB). |
| `exposure_id` | str | Roman poz kimliği. |
| `filter` | str | WFI filtresi. |
| `flux_diff` | float | Epoch'un kontrol kayması çıkarıldıktan sonraki fark akısı. |
| `flux_err` | float | 1σ belirsizlik; kontrol konumlarının saçılması 1 olacak şekilde ölçeklenmiş. |
| `ctrl_offset` | float | Epoch'un kontrol χ medyanı (`flux_diff`'ten zaten çıkarılmış). |
| `peak_snr` | float | Fark pulundaki en güçlü pikselin S/N'si. |
| `mirror_snr` | float | Ters işaretli tepenin S/N'si (çift kutuplar ve çıkarma kalıntıları için). |
| `peak_dx`, `peak_dy` | float | Tepenin zorlanmış konumdan uzaklığı, piksel. |
| `x_det`, `y_det` | float | Dedektör üzerindeki konum, piksel. |
| `coverage` | float | PSF izinde geçerli piksellerin oranı. |
| `dq` | int | İzdeki piksellerin birleşik veri kalitesi bayrakları. |

Akı birimi her yayının `fit.json` dosyasında yazar (`flux_unit`).

`fit.json` içindeki `classifier` nesnesi TabPFN çıktısı taşır ve CC BY-NC 4.0 (ticari olmayan) ile lisanslıdır; öteki bütün alanlar CC BY 4.0'dır. Bkz. `LICENSE-data.tr.md`.

## `fit.json`

Alanlar İngilizce sürümdeki örnekle aynıdır: kimlik, konum (`ra`, `dec`), model (PSPL), `t0`, `tE`, `u0`, kaynak ve karışım akısı, belirsizlikler, `chi2_dof`, epoch sayısı, sınıflandırıcı ve olasılığı (`classifier`, CC BY-NC 4.0), akı birimi ve kanıt düzeyi (`level`: T2 ya da T3).
