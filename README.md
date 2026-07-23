# Balkanlar Turu — Yol Rehberi

**2–12 Ağustos 2026 · 2 aile / 7 kişi · 2 araç · 10 gece**
İstanbul çıkışlı halka güzergah: gidiş Adriyatik sahilinden, dönüş iç hattan.

## Sayfalar

| | |
|---|---|
| [**Yol rehberi**](balkan-turu-web.html) | Gün gün program, sınır kapıları, uyarılar, konaklama. **Tamamen çevrimdışı çalışır** — yolda kullanılacak olan budur. |
| [**Etkileşimli harita**](balkan-turu-harita.html) | Gerçek harita üzerinde kaydırılabilir/yakınlaştırılabilir rota. **İnternet ister** (harita döşemeleri için). |

## Dosya rolleri

Markdown dosyaları yazım katmanıdır; HTML'ler elle sürdürülür, markdown'dan **üretilmez**.

- `balkan-turu-ozet.md` — güzergah özeti ve diğer dosyalara bağlantı veren merkez
- `gun-gun-program.md` — gün gün kalkış saatleri, sürüş bacakları, görülecek yerler
- `konaklama.md` — konaklama önerileri, rezervasyon öncelik sırası, bütçe
- `pratik-notlar.md` — vize, EES, sınır kapıları, araç evrakları, vinyet, para birimleri
- `balkan-turu-web.html` — dört markdown dosyasının sentezi, tek dosya, çevrimdışı
- `balkan-turu-harita.html` — çevrimiçi döşeli harita; Leaflet dosyaya gömülü, CDN yok

Bir gezi bilgisi (tarih, sürüş süresi, sınır kapısı, konaklama) genellikle **hem** bir markdown dosyasında **hem de** HTML'de yaşar. Aralarında otomatik bağ yoktur — birini değiştirirken diğerini de güncelleyin.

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

- Her iki sayfa da `noindex, nofollow` ile işaretlidir; arama motorlarında çıkmaları istenmez. (Proje sayfalarında `robots.txt` etkisizdir — arama motorları onu alan adı kökünden okur, bu yüzden meta etiketi kullanılmıştır.)
- iPhone'da: Safari'de açıp **Paylaş → Ana Ekrana Ekle**. Yolda garantili çevrimdışı kopya için rehberi **Paylaş → Yazdır → PDF olarak kaydet** ile alın; yazdırma stili tüm günleri açık gösterir.
