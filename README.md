# Balkanlar Turu — Yol Rehberi

**2–12 Ağustos 2026 · 2 aile / 7 kişi · 2 araç · 10 gece**
İstanbul çıkışlı halka güzergah: gidiş Adriyatik sahilinden, dönüş iç hattan.

## Sayfalar

| | |
|---|---|
| [**Yol rehberi**](balkan-turu-web.html) | Gün gün program, sınır kapıları, uyarılar, konaklama — yolda hızlı bakış. Giriş noktası budur. |
| [**Detaylı plan**](balkan-turu-detayli-plan.html) | Her durak için tek tek gezilecek yerler (süre/ücret), yöresel yeme-içme, fotoğraf noktaları ve isteğe bağlı ek rotalar. Rehberden linklidir. |
| [**Yeme-içme & otopark**](balkan-turu-yeme-otopark.html) | Her durakta ne/nerede yenir (isim isim mekân önerisi) ve iki aracı nereye park ederiz — pratik ek. Mekân ve otopark adları 📍 Google Haritalar'a linklidir. Rehberden ve detaylı plandan linklidir. |
| [**Etkileşimli harita**](balkan-turu-harita.html) | Gerçek harita üzerinde kaydırılabilir/yakınlaştırılabilir rota. **İnternet ister** (harita döşemeleri için). |

Sayfalar GitHub Pages üzerinden **internet ile** kullanılır; ortak görünüm için `tokens.css` + `guide.css` link'lenir. Çevrimdışı gerektiğinde `.md` özet dosyaları okunabilir (ya da rehber **Yazdır → PDF** ile kaydedilebilir).

## Dosya rolleri

Markdown dosyaları yazım katmanıdır; HTML'ler elle sürdürülür, markdown'dan **üretilmez**.

- `balkan-turu-ozet.md` — güzergah özeti ve diğer dosyalara bağlantı veren merkez
- `gun-gun-program.md` — gün gün kalkış saatleri, sürüş bacakları, görülecek yerler
- `detayli-plan.md` — durak durak derin içerik: gezilecek yerler (süre/ücret), yeme-içme, fotoğraf, ek rotalar
- `yeme-icme-otopark.md` — durak durak yeme-içme (imza yemek + isim isim mekân) ve otopark rehberi
- `konaklama.md` — konaklama önerileri, rezervasyon öncelik sırası, bütçe
- `pratik-notlar.md` — vize, EES, sınır kapıları, araç evrakları, vinyet, para birimleri
- `balkan-turu-web.html` — özet dört markdown dosyasının (özet/gün-gün/konaklama/pratik) sentezi
- `balkan-turu-detayli-plan.html` — `detayli-plan.md`'nin sentezi; rehberden linkli detaylı ek sayfa
- `balkan-turu-yeme-otopark.html` — `yeme-icme-otopark.md`'nin sentezi; yeme-içme &amp; otopark ek sayfası
- `balkan-turu-harita.html` — çevrimiçi döşeli harita; Leaflet dosyaya gömülü, CDN yok
- `tokens.css` — ortak tasarım token'ları (renk/tema/font); üç HTML de link'ler
- `guide.css` — ortak rehber bileşen stilleri; `balkan-turu-web.html`, detaylı plan + yeme-otopark link'ler

Bir gezi bilgisi (tarih, sürüş süresi, sınır kapısı, konaklama) genellikle **hem** bir markdown dosyasında **hem de** HTML'de yaşar. Aralarında otomatik bağ yoktur — birini değiştirirken diğerini de güncelleyin. Saat/km rakamları ayrıca `detayli-plan.md` + `balkan-turu-detayli-plan.html` ikilisinde de tekrar eder; bir gün değişirse orayı da güncelleyin.

## Üçüncü taraf bileşenler ve atıflar

**Leaflet 1.9.4** — BSD 2-Clause License
Copyright (c) 2010–2023, Volodymyr Agafonkin · Copyright (c) 2010–2011, CloudMade
Kütüphane `balkan-turu-harita.html` içine gömülmüştür; lisansın tam metni o dosyanın başındaki yorum bloğunda korunmaktadır.
<https://github.com/Leaflet/Leaflet>

**Harita döşemeleri ve rota verisi** — © OpenStreetMap katkıcıları, ODbL 1.0
Döşeme görselleri çalışma anında `tile.openstreetmap.org` adresinden alınır. Haritadaki rota çizgisi de OpenStreetMap verisinden türetilmiştir.
<https://www.openstreetmap.org/copyright>

**Rota geometrisi** — OSRM ile hesaplandı, sonuç statik olarak dosyaya gömüldü; çalışma anında OSRM'ye istek gitmez.
<https://project-osrm.org/>

> OpenStreetMap'in döşeme sunucusu bağışlarla yürüyen, hafif kullanım için bir servistir. Bu sayfa kişisel kullanım içindir; ciddi trafik alması halinde ücretli bir döşeme sağlayıcısına geçilmelidir.

Gezi metinleri ve sayfa tasarımı depo sahibine aittir.

## Notlar

- Tüm sayfalar `noindex, nofollow` ile işaretlidir; arama motorlarında çıkmaları istenmez. (Proje sayfalarında `robots.txt` etkisizdir — arama motorları onu alan adı kökünden okur, bu yüzden meta etiketi kullanılmıştır.)
- Sayfalar ortak stil dosyalarını (`tokens.css` / `guide.css`) link'ler ve GitHub Pages üzerinden internetle çalışır. **Garantili çevrimdışı kopya** için rehberi/detaylı planı **Paylaş → Yazdır → PDF olarak kaydet** ile alın (yazdırma stili tüm günleri açık gösterir), ya da `.md` özet dosyalarını yanınıza alın.
- iPhone'da hızlı erişim: Safari'de açıp **Paylaş → Ana Ekrana Ekle**.
