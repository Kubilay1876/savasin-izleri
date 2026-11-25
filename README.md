# Savaşın İzleri: 1939–1945 Dijital Tarih Müzesi

II. Dünya Savaşı'nı (1939–1945) bir dijital müze gibi anlatan, iki dilli (Türkçe / İngilizce) bir web sitesi. Site yalnızca **HTML ve CSS** ile hazırlanmıştır; JavaScript, framework ya da sunucu kullanılmamıştır.

🔗 **Canlı site:** https://kubilay1876.github.io/savasin-izleri/

*English version of the site:* https://kubilay1876.github.io/savasin-izleri/en/

---

## Ekip

| Ad Soyad | Öğrenci No |
|---|---|
| Kubilay Çoban | — |
| Yağız Tan | — |

**Ders:** YBS215 Web Tasarımına Giriş · Piri Reis Üniversitesi, İktisadi ve İdari Bilimler Fakültesi, Yönetim Bilişim Sistemleri Bölümü · Güz 2026

---

## Site içeriği

Site, bir müzenin salonları gibi düzenlenmiş altı ana bölümden ve altı muharebe detay sayfasından oluşur.

| Sayfa | İçerik |
|---|---|
| **Ana Sayfa** | Savaşa kısa giriş, temel bilgiler ve sergi salonlarına yönlendirme |
| **Cepheler** | Üç kıtadan dokuz muharebe kartı; her kart kendi detay sayfasına açılır |
| **Harita** | 1 Eylül 1939 sınırlarıyla interaktif harita; savaşın ana aktörleri renkli, muharebeler numaralı ve tıklanabilir |
| **Kronoloji** | 1939'dan 1945'e 19 önemli olay, yıllara atlama menüsüyle |
| **İnsanî Yüz** | Bombalanan şehirler, Holokost, göç, cephe gerisinde hayat ve savaş yıllarında Türkiye |
| **Kaynaklar** | Güvenilir arşivlere bağlantılar ve görsellerin lisans bilgileri |

**Muharebe detay sayfaları:** Paris, Britanya, Barbarossa, Midway, El Alamein, Stalingrad, Normandiya, Ardennes ve Berlin. Her sayfada bir künye kutusu (tarih, yer, taraflar, komutanlar, sonuç) ile *Arka plan → Muharebe → Sonuç ve önemi* bölümleri bulunur.

---

## Kullanılan teknikler

- **Semantik HTML:** `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `ol`, `dl`
- **CSS Grid ve Flexbox** ile sayfa düzenleri (kart ızgarası, iki sütunlu detay sayfaları)
- **Duyarlı (responsive) tasarım:** masaüstü, tablet ve telefon için `@media` sorguları
- **JavaScript'siz menüler:** mobil menü ve dil seçici `<details>` / `<summary>` etiketleriyle çalışır
- **CSS animasyonları:** dil seçicideki dönen dünya ikonu `@keyframes` ve `animation-delay` ile yapılmıştır
- **`:target` seçicisi:** kronolojide bağlantıyla gelinen olay altın renginde vurgulanır
- **İnteraktif harita:** 1939 sınırlarını gösteren SVG harita görseli; üzerindeki noktalar `position: absolute` ve yüzdelik koordinatlarla yerleştirilmiş linklerdir, bilgi kutuları `:hover` ile açılır
- **Tıklanabilir kartlar:** kart içindeki bağlantının `::after` öğesi kartın tamamını kaplar
- **Erişilebilirlik:** "içeriğe geç" bağlantısı, `aria-label` ve `aria-current` kullanımı, `prefers-reduced-motion` ile hareketi azaltma desteği
- **İki dil:** İngilizce sayfalar `en/` klasöründedir; `hreflang` etiketleriyle birbirine bağlanır

---

## Klasör yapısı

```
savasin-izleri/
├── index.html              Ana sayfa
├── cepheler.html           Cepheler
├── harita.html             1939 haritası
├── kronoloji.html          Kronoloji
├── insani-yuz.html         Savaşın insanî yüzü
├── kaynaklar.html          Kaynaklar
├── paris.html  britanya.html  barbarossa.html
├── midway.html  el-alamein.html  stalingrad.html
├── normandiya.html  ardennes.html  berlin.html
├── en/                     Tüm sayfaların İngilizce sürümü
├── css/style.css           Tüm sayfaların ortak tasarımı
├── images/                 Tarihî fotoğraflar ve harita görselleri (harita-avrupa.svg, harita-pasifik.svg)
└── favicon.svg             Sekme ikonu
```

---

## Bilgisayarda açmak

Depoyu indirip `index.html` dosyasına çift tıklamanız yeterlidir. Kurulum gerekmez.

---

## Görseller

Fotoğraflar Wikimedia Commons'tan alınmıştır. Paris fotoğrafı (CC BY-SA 3.0 DE) dışındakilerin tamamı **kamu malıdır (public domain)**.

| Görsel | Kaynak |
|---|---|
| Normandiya, 1944 | Robert F. Sargent / U.S. Coast Guard — [Wikimedia](https://commons.wikimedia.org/wiki/File:Into_the_Jaws_of_Death_(6414569).jpg) |
| Stalingrad, 1943 | Fotoğrafçısı bilinmiyor — [Wikimedia](https://commons.wikimedia.org/wiki/File:Festung_Stalingrad_1943.jpg) |
| Berlin, 1945 | USAAF — [Wikimedia](https://commons.wikimedia.org/wiki/File:Berlin-1945.jpg) |
| Britanya Muharebesi, 1940 | Alman hava kuvvetleri, IWM C 5422 — [Wikimedia](https://commons.wikimedia.org/wiki/File:Heinkel_He_111_over_Wapping,_East_London.jpg) |
| Midway, 1942 | U.S. Navy — [Wikimedia](https://commons.wikimedia.org/wiki/File:USS_Yorktown_(CV-5)_sinking,_7_June_1942.jpg) |
| El Alamein, 1942 | Sgt. Len Chetwyn, IWM E 18474 (sahnelenmiş çekim) — [Wikimedia](https://commons.wikimedia.org/wiki/File:El_Alamein_1942_-_British_infantry.jpg) |
| Paris, 1940 | Bundesarchiv, Bild 101I-126-0347-09A / Gutjahr, CC BY-SA 3.0 DE — [Wikimedia](https://commons.wikimedia.org/wiki/File:Bundesarchiv_Bild_101I-126-0347-09A,_Paris,_Deutsche_Truppen_am_Arc_de_Triomphe.jpg) |
| Barbarossa, 1941 | Sovyet sınırını geçen Alman askerleri — [Wikimedia](https://commons.wikimedia.org/wiki/File:German_troops_crossing_the_Soviet_border.jpg) |
| Ardennes, 1945 | U.S. Army, NARA 531239 — [Wikimedia](https://commons.wikimedia.org/wiki/File:American_290th_Infantry_Regiment_infantrymen_fighting_in_snow_during_the_Battle_of_the_Bulge.jpg) |

**Harita verisi:** Kıyı çizgileri [Natural Earth](https://www.naturalearthdata.com/) (kamu malı). 1939 sınırları [CShapes 2.0](https://icr.ethz.ch/data/cshapes/) veri setinden (Schvitz ve diğ., ETH Zürih, 2022; CC BY-NC 4.0) alınmış, Avusturya, Çek toprakları ve Karpat Ukraynası'ndaki 1938–39 değişikliklerine göre düzenlenmiştir.

## Başvurulan kaynaklar

- [ABD Ulusal Arşivleri](https://www.archives.gov/research/military/ww2/photos)
- [Imperial War Museums](https://www.iwm.org.uk/)
- [Holokost Ansiklopedisi (USHMM)](https://encyclopedia.ushmm.org/tr)
- [ABD Deniz Kuvvetleri Tarih Arşivi](https://www.history.navy.mil/)

---

*Bu site, tarihî olayları eğitim amacıyla ve insanî bir bakış açısıyla sunmak için hazırlanmıştır.*
