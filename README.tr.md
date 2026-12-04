# gbtds-findings

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24845645.svg)](https://doi.org/10.5281/zenodo.24845645)

Nancy Grace Roman Uzay Teleskobu'nun Galaktik Şişkin Zaman Alanı Taramasının (GBTDS) herkese açık verisinde kısa mikromercek olaylarını, serbest gezegen adayları dahil, arayan bağımsız bir çalışmanın sonuçları, veri ürünleri ve kodu.

> English: [README.md](README.md)

**Durum:** v0.1 — yöntem, yayın kontrol listesi ve biçimler, veriye bakılmadan önce yayımlandı. Henüz yayımlanmış aday yok.

## İçerik

| Yol | Ne var |
|---|---|
| `candidates/` | Yayımlanan her aday için bir klasör: ışık eğrisi, uyum, kontroller, şekil. Bkz. [candidates/README.tr.md](candidates/README.tr.md). |
| `docs/formats.md` | Işık eğrisi ve aday tablolarının sütun tanımları. |
| `paper/` | Araştırma notu (RNAAS) ve duyuru şablonları. |
| `pipeline/` | Herkese açık kullanım için temizlenmiş analiz kodu (ilk yayından önce eklenir). |
| `ACKNOWLEDGMENTS.md` | Roman ve MAST verisi için zorunlu teşekkür ve veri atfı metni. |
| `CITATION.cff` | Bu reponun nasıl atıf alacağı. |

Her belgenin yanında Türkçe çevirisi var (`*.tr.md`).

## Yöntem kısaca

1. Roman WFI Seviye 2 görüntülerinde katalogsuz fark görüntüleme (DIA): uzayda değişen bir evrişim çekirdeği referans görüntüyü her epoch'a eşler.
2. Her DIA tespitinde ve rastgele kontrol konumlarında zorlanmış fotometri. Fark görüntüsünde kalan gökyüzü kaymasını gidermek için her epoch'ta kontrol χ'sinin medyanı çıkarılır.
3. Hareketli cisim (asteroit) geçişleri, tepenin epoch'tan epoch'a kaymasından ayıklanır.
4. Nokta kaynak nokta mercek (PSPL) uyumu ve tablo verisi için bir temel model sınıflandırıcısı (TabPFN), mikromercek adaylarını değişken yıldızlardan ve artefaktlardan ayırır.
5. Her aday yayımlanmadan önce sabit bir kontrol listesinden geçer (bkz. `candidates/README.tr.md`).

## Kanıt düzeyleri

- **Aday (T2):** tüm iç kontrollerden geçmiş. Burada Zenodo DOI ile yayımlanır.
- **Güçlü aday (T3):** buna ek olarak en az iki bağımsız kanıt. Bir araştırma notunda anlatılır.

Tek bir kısa olay serbest gezegeni kanıtlamaz. Buradaki bulgular her zaman aday olarak sunulur.

## Veri

Roman'ın tüm bilim verisi özel kullanım süresi olmadan herkese açıktır ve MAST'tan sunulur. Her yayın kullandığı gözlemleri tek tek listeler ve onlar için bir MAST DOI'si verir.

## Lisans

Kod: MIT (bkz. `LICENSE`). Veri ürünleri ve metin: CC BY 4.0; TabPFN sınıflandırıcı çıktıları ise CC BY-NC 4.0 (bkz. `LICENSE-data.tr.md`). TabPFN bu repoda yer almaz; Prior Labs tarafından ticari olmayan kullanım için ayrıca lisanslanır.
