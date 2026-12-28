# 🧭 Mekan Pusulası

**İstanbul'da nerede ne yenir?** Michelin ve Gault&Millau rozetli restoranlardan mahalle kahvecilerine 938 mekanı tek haritada toplayan, seçme derdini oyuna çeviren bir rehber.

### 👉 [Siteyi aç](https://ferhatmetin34.github.io/mekan-pusulasi/)

Üyelik ve kurulum gerekmez, telefonda ve bilgisayarda çalışır.

| Kör Pusula | Lezzet rotası | Mekan kartları |
|:---:|:---:|:---:|
| <img src="docs/kor-pusula.png" width="240" alt="Kör Pusula ekranı: pusula ve üç ipucu"> | <img src="docs/lezzet-rotasi.png" width="240" alt="Üç duraklı yürüyüş rotası"> | <img src="docs/mekan-karti.png" width="240" alt="Rozet, puan, övgü ve şikayet bilgisi olan mekan kartı"> |

**Bilgisayarda:** İstanbul haritası açılışı kaplar, pusulanın iğnesi fareyi takip eder.

<img src="docs/web.png" alt="Bilgisayar görünümü: İstanbul haritası, Kör Pusula paneli ve büyük pusula">

## Neler yapabilirsin?

- **Kör Pusula:** Site sana bir mekan seçer ama adını söylemez.
- **Bu akşam nereye?** Kiminle, hangi semtte ve ne yemek istediğini seçersin, üç mekan önerir.
- **Hazır seçkiler:** Yılbaşı gecesi, ilk buluşma, Michelin yıldızlılar, Vedat Milor'un önerdikleri, gizli cevherler ve fazlası.
- **Yürüyerek lezzet rotası:** "Kahve, pizza, dondurma" gibi birbirine yakın 3, 4 ya da 5 durak bulur ve rotayı Google Haritalar'da açar.
- **Harita ve filtreler:** İlçe, yemek, mekan türü, amaç, bütçe ve rozete göre süzersin. Bütçesi bilinmeyenleri dahil edip etmemek sana kalır.
- **Türkçe ve İngilizce:** Sağ üstteki TR / EN düğmesiyle dil değişir. İngilizce sayfanın kendi adresi var: `?dil=en`.
- **Listem:** Beğendiğin mekanları kaydeder, hepsini haritada birlikte açarsın.
- **Listemi paylaş:** Listeni bir bağlantıyla paylaşırsın. Liste bağlantının içinde taşınır, sunucu gerekmez. Bağlantıyı açan kişi listeyi görür, isterse kendi listesine ekler; kendi listesi kendiliğinden değişmez.

## Kör Pusula nasıl oynanır?

1. Başlangıç noktanı seç ya da **Konumumu kullan**'a bas.
2. Ne aradığını ve en çok kaç dakika yürüyeceğini söyle.
3. Üç ipucu al: bir bilmece, yorumlardan bir not, bir de yön ve süre. Pusulanın iğnesi mekanın gerçek yönünü gösterir.
4. **Yola çık**'a bas, haritadaki noktaya yürü.
5. Varınca **Geldim, adını aç** de. Mekanın adı ve öne çıkan yemeği açılır.

> Site mekanın o an açık olup olmadığını bilmez. Emin olmak istersen ya da alerjin varsa yola çıkmadan adını aç.

## Kapsam

Kadıköy, Caddebostan ve Suadiye, Ataşehir, Beşiktaş, Karaköy, Taksim ve Beyoğlu, Nişantaşı, Ümraniye, Üsküdar, Çengelköy ve Kandilli.

## Veriler nereden geliyor?

| Bilgi | Kaynak |
|---|---|
| Rozetler | Michelin Rehberi Türkiye 2027, Gault&Millau Türkiye 2026 |
| Vedat Milor önerileri | Gurman Atlas |
| Puan ve yorum sayısı | Google Haritalar, Aralık 2026 |
| Yemek ve amaç etiketleri | yemek.com, Oggusto, Time Out ve Yummy Istanbul listeleri, Google Haritalar aramaları |
| Övülen ve Şikayet satırları | Google yorumlarından özet, şimdilik 210 mekanda |
| Bütçe seviyesi | Google fiyat seviyesi, Michelin simgeleri ve menüler, şimdilik 217 mekanda |
| Mahalle sınırları | © OpenStreetMap katkıcıları (ODbL) |

Ayrıntılı kaynak notu sitenin en altındaki **Kaynaklar ve notlar** bölümünde.

**Akılda tutulması gerekenler**

- Puanlar, fiyatlar ve açık ya da kapalı bilgisi okunduğu tarihe aittir, kendiliğinden güncellenmez.
- Şikayetler az sayıda yoruma dayanır, bazıları tek kişinin görüşü olabilir.
- Yürüyüş süreleri mesafeden tahmin edilir.
- Bu bağımsız bir projedir. Adı geçen rehberler, siteler ve mekanlarla bağlantısı yoktur.

## Gizlilik

- Konum yalnızca düğmeye basınca ve izin verince alınır, hesap tarayıcıda yapılır. Koordinatlar kaydedilmez ve siteden gönderilmez.
- Listen ve Kör Pusula'daki son mekanın yalnızca kendi tarayıcında saklanır.
- Google Haritalar bağlantıları seni Google'a götürür, orada Google'ın kuralları geçerlidir.

## Geliştirme

Sayfanın kodu ve verisi tek dosyada: [`index.html`](index.html). Derleme adımı yok, düz HTML, CSS ve JavaScript.

Tek ek kütüphane [GSAP](https://gsap.com) (`vendor/`). Lezzet rotasının kaydırdıkça çizilmesi ve açılış haritasının yaklaşması için kullanılır. Yalnızca geniş ekranda yüklenir, hareketi azaltmayı seçenlerde yüklenmez. GSAP kendi [lisansına](https://gsap.com/standard-license) tabidir.

```bash
git clone https://github.com/ferhatmetin34/mekan-pusulasi.git
cd mekan-pusulasi
python3 -m http.server 8000
```

Sonra tarayıcıda `http://localhost:8000` adresini aç. `main` dalına gönderilen her değişiklik GitHub Pages'te birkaç dakika içinde yayına girer.

### Kodda ne nerede?

| Sabit | Ne tutar? |
|---|---|
| `P` | Mekan listesi |
| `MENU` | Yazıya dökülmüş menüler |
| `PC` | Övülen ve Şikayet satırları |
| `BG` | Bütçe seviyeleri: 1 uygun, 2 orta, 3 premium, 4 özel gece. Listede olmayanın bütçesi bilinmiyor |
| `BE` | Yorumdan ya da menüden tahmin edilen bütçe seviyeleri |
| `ED`, `ER`, `EC` | İngilizce sözlük, kalıplar ve Google kategorileri. Sözlükte olmayan metin Türkçe kalır |
| `SK` | Hazır seçkiler |
| `RT` | Lezzet rotası türleri |
| `KB` | Kör Pusula'nın başlangıç noktaları |
| `KM` | Kör Pusula'nın bilmeceleri |

### Mekan kaydındaki başlıca alanlar

| Alan | Anlamı |
|---|---|
| `ad`, `gad` | Mekanın adı ve Google'daki adı |
| `mah`, `adres`, `ilce` | Mahalle, adres ve sitedeki bölge |
| `lat`, `lon` | Koordinatlar |
| `tur` | `restoran`, `meyhane`, `kafe`, `bar`, `etkinlik` |
| `ye` | Yemek etiketleri, örneğin `pizza`, `kahve` |
| `ves` | Amaç etiketleri: `dogum`, `sevgili`, `romantik`, `ilk`, `yilbasi` |
| `mich`, `gm`, `vm` | Michelin, Gault&Millau ve Vedat Milor bilgisi |
| `g` | Google: puan, yorum sayısı, iyi yorum, kötü yorum |
| `durum` | Boş: açık, `gecici`: geçici kapalı, `kalici`: listede gösterilmez |

## Katkı

Kapanan bir mekan, yanlış bir bilgi ya da eklenmesini istediğin bir yer varsa [issue aç](https://github.com/ferhatmetin34/mekan-pusulasi/issues).
