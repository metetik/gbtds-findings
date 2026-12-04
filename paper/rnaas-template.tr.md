# RNAAS şablonu: kısa mikromercek adayı

> English: [rnaas-template.md](rnaas-template.md)

Not İngilizce gönderilir; bu dosya şablonun Türkçe açıklamasıdır.

Sınırlar (RNAAS kuralları; göndermeden önce yeniden kontrol et): başlık, ara başlıklar, şekil yazısı ve kaynaklar dahil 1.500 kelime; özet en fazla 150 kelime; **tek** şekil **ya da** tek tablo; yazar ücreti yok. Notlar genelde yaklaşık üç iş günü içinde yayımlanır.

Kelime bütçesi: başlık 20 · özet 150 · 1 Giriş 150 · 2 Veri 150 · 3 Yöntem 350 · 4 Aday 300 · 5 Kontroller 200 · şekil yazısı 80 · teşekkür 60 · kaynaklar 40.

---

**Başlık:** Erken Roman Galaktik Şişkin verisinde kısa zaman ölçekli bir mikromercek adayı

**Yazar:** Muhammed Emin Tetik — Bağımsız araştırmacı, ORCID 0000-0003-1742-4160

**Özet.** [KİMLİK] adlı, [tE] günlük bir mikromercek adayını bildiriyoruz. Aday, Roman WFI'nin [filtre] filtresiyle [devreye alma / GBTDS sezonu] sırasında alınan herkese açık bulge verisinde bulundu. Katalogsuz fark görüntüleme ve zorlanmış fotometriyle bulundu; hareketli cisim, dedektör kalıcılığı, çıkarma kalıntısı ve bilinen değişken kontrollerinden geçti. PSPL uyumu t0, tE ve u0 değerlerini veriyor. Zaman ölçeği [serbest gezegen / düşük kütleli mercek] ile uyumlu, ama bu türden tek bir olay mercek kütlesini kanıtlayamaz. Işık eğrisi, uyum ve kod [Zenodo DOI] adresinde.

**1 Giriş.** Kısa olayların neden önemli olduğu (serbest gezegen demografisi), Roman'ın kadansı ve bu bağımsız aramayı anlatan bir cümle.

**2 Veri.** Program ve numarası (GBTDS 1420 ya da devreye alma programı), dedektör, filtre, epoch sayısı, zaman aralığı, kadans ve kullanılan gözlemlerin MAST DOI'si.

**3 Yöntem.**
- Referans görüntü ve uzayda değişen çekirdek uyumu (DIA).
- Fark görüntülerinde tespit. Tespitlerde ve rastgele kontrol konumlarında zorlanmış fotometri. Her epoch'ta kontrol medyanı kayması çıkarılır.
- Hareketli cisim ayıklama.
- PSPL uyumu. Sınıflandırıcı (TabPFN), gerçek kontrol eğrilerine eklenen yapay olaylarla eğitilir.
- Enjeksiyon testlerinden tamlık ve yanlış alarm sayıları.

**4 Aday.** Konum, tepe zamanı, uyum parametreleri ve belirsizlikleri, χ²/dof. Şekil: uyum ve kalıntılarla ışık eğrisi; içinde tepe ve taban fark pulları.

**5 Kontroller.** Yayın kontrol listesi (kalıcılık, hareketli cisim, gökyüzü kayması, komşu epoch'lar, PSF biçimi, dither'lar, bilinen değişkenler) ve adayı güçlü adaya yükselten bağımsız kanıtlar.

**Teşekkür.** `ACKNOWLEDGMENTS.tr.md`'deki Roman ve MAST metni, program numarasıyla.

**Veri erişimi.** Bu reponun yayınının Zenodo DOI'si ve MAST veri DOI'si.

**Kaynaklar.** Paczyński (1986); Alard & Lupton (1998); Roman User Documentation (2022-); TabPFN-3.5 teknik raporu (arXiv:2609.17895); Roman çekirdek topluluk taramaları raporu (arXiv:2505.10574).
