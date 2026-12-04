# Teşekkür ve veri atfı

> English: [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md)

Bu repoya dayanan her yayın ve her not aşağıdaki üç parçayı içerir. Metni resmî sayfalardan **yayın günü** kopyala, çünkü değişebiliyorlar.

## 1. Roman verisi

Roman teşekkür sayfasındaki standart metni kullan: <https://roman-docs.stsci.edu/acknowledgements>. Metin "This work is based [in part] on observations made with the NASA Nancy Grace Roman Space Telescope" ile başlar ve taramanın adı ile program numarasıyla biter.

| Veri | Tarama ya da program | Numara |
|---|---|---|
| Galaktik Şişkin Zaman Alanı Taraması | GBTDS | 1420 |
| Devreye alma verisi | Verinin geldiği devreye alma programı | dosya başlığında |

## 2. MAST

Aynı sayfadaki MAST cümlesini ekle. Çalışma Roman Research Nexus'u kullandıysa onun cümlesini de ekle. Bu proje şu an kullanmıyor.

## 3. Veri DOI'si

MAST, her makalenin kullandığı verinin tam listesi için bir DOI vermesini istiyor (<https://archive.stsci.edu/publishing/data-attributions>).

1. Boru hattı okuduğu gözlemleri `mast/used_observations.csv` dosyasına yazar (sütunlar `obs_id`, `file_name`, `program_id`, `filter`, `mjd`).
2. Bu listeyi MAST DOI portalına yükle (yaklaşık 10.000 gözleme kadar). Daha büyük kümeler için archive@stsci.edu'dan toplu DOI iste.
3. DOI'yi Veri bölümünün sonunda ver. AASTeX'te `\dataset[DOI]{https://doi.org/...}` kullanılır.

## 4. Yazılım

Yayının kullandığı paketleri sürümleriyle an: `roman_datamodels`, `astropy`, `numpy`, `scipy`, `pandas`, `tabpfn`. Her yayının listesi kendi `environment.txt` dosyasında.
