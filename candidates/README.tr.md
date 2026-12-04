# Adaylar

> English: [README.md](README.md)

Yayımlanan her aday kendi klasörünü alır: `candidates/<KİMLİK>/`. Kimlik `GBTDS-FFP-YYYY-NNN` biçimindedir (tepe yılı ve sıra numarası).

| Dosya | Ne var |
|---|---|
| `lightcurve.csv` | Aday konumunda zorlanmış fark fotometrisi (sütunlar `docs/formats.tr.md`'de). |
| `fit.json` | PSPL uyumu: t0, tE, u0, kaynak akısı, karışım akısı, belirsizlikler, χ²/dof. |
| `checks.md` | Aşağıdaki yayın kontrol listesi ve her maddenin kanıtı. |
| `figure.png` | Uyum ve kalıntılarla ışık eğrisi; tepedeki fark görüntüsü pulları. |
| `used_observations.csv` | Kullanılan gözlemler (MAST DOI'sinin girdisi). |
| `environment.txt` | Paket sürümleri ve boru hattının commit'i. |
| `summary.tr.md` | Duyuru için kısa Türkçe özet. |

## Yayın kontrol listesi (aday, T2)

1. Hareketli cisim değil: geçiş bulunmadı; tepenin konumu epoch'tan epoch'a kaymıyor.
2. Kalıcılık değil: önceki pozlarda aynı piksellerde doymuş ya da parlak kaynak yok.
3. Gökyüzü kayması değil: o epoch'lardaki kontrol konumu kayması olağan aralıkta; düzeltilmiş fark akısı kullanılıyor.
4. Komşu epoch'lar tutarlı: düzgün bir yükseliş ve iniş var, tek epoch'luk sıçrama değil.
5. Yıldız gibi biçim: ayna S/N düşük; fark pulu PSF'ye benziyor.
6. Birden çok dither ya da dedektör konumunda görülüyor (varsa).
7. Bilinen değişken değil: Gaia DR3 değişken kataloğunda ve OGLE değişken listelerinde eşleşme yok.
8. PSPL uyumu makul (χ²/dof ≲ 2) ve sınıflandırıcının mikromercek olasılığı eşiğin üstünde.

## Güçlü aday (T3)

T2'ye ek olarak şunlardan en az ikisi:

- (a) bağımsız yeniden ölçüm (başka bir referans görüntü ya da kalibre görüntülerde zorlanmış fotometri);
- (b) resmî uyarı akışıyla (RAPID) ya da resmî GBTDS boru hattı çıktısıyla örtüşme;
- (c) ikinci filtre varsa genliğin filtreden bağımsız olması;
- (d) OGLE, KMTNet ya da MOA arşivlerinde o konumda daha önce değişkenlik görülmemesi.
