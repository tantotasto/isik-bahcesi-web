<div align="center">

<img src="index.512x512.png" width="112" alt="Işık Bahçesi simgesi">

# Işık Bahçesi

**Sakin, uzun soluklu bir ışık toplama (idle) oyunu.**
Küreye dokun, minik ışık yaratıkları büyüt, bahçeni dört çağ boyunca genişlet.

**[▶ Tarayıcıda oyna](https://tantotasto.github.io/isik-bahcesi-web/)** · **[⬇ Android APK](https://github.com/tantotasto/isik-bahcesi-web/releases/latest)** · Sürüm **v0.7.14**

</div>

<p align="center">
  <img src="ekran/1-bahce.png" width="200" alt="Alacakaranlık Bahçesi">
  <img src="ekran/2-ay-ormani.png" width="200" alt="Ay Ormanı">
  <img src="ekran/4-takimyildiz.png" width="200" alt="Takımyıldız Ağacı">
</p>

## Nasıl oynanır?

1. **Dokun.** Ortadaki ışık küresine dokununca ışık toplarsın. Saniyede 4 ve üstü dokunuşta *elle toplama* başlar: otomatik kazanç durur, her dokunuş üretimin 2 katını taşır.
2. **Yaratık al.** Işıkla 12 farklı yaratık alırsın. Her biri kendi kendine ışık üretir. Belirli seviyelerde (10, 25, 50, 100…) üretimleri ikiye katlanır.
3. **Yeniden Doğ.** Yeterince ışık topladığında bahçeyi sıfırlayıp **Yıldız Tozu** kazanırsın. Toz kalıcıdır: üretimi artırır, Takımyıldız Ağacı'nda ve süs mağazasında harcanır. Süs almak bonusunu düşürmez.
4. **Yeni çağlara geç.** Her çağ yeni yaratıklar, yeni bir gökyüzü, müzik tınısı ve yeni bir mekanik getirir.
5. **Bırak, geri gel.** Oyun kapalıyken de ışık birikir. Uzak kaldığın süre uzadıkça oran kademeli düşer ama hiçbir zaman sıfırlanmaz.

## Dört çağ

| Çağ | Nasıl açılır | Getirdikleri |
|---|---|---|
| 1 · Alacakaranlık Bahçesi | Başlangıç | İlk yaratıklar, görev zinciri, süs mağazası |
| 2 · Ay Ormanı | 5. yaratık **ve** 2 Yeniden Doğuş | **Işık Yağmuru**, yaratık **sinerjileri** |
| 3 · Yıldız Denizi | Işık Ağacı **ve** 5 Yeniden Doğuş | 15 düğümlü **Takımyıldız Ağacı**, yaratık **evrimi** (Parlak, Göksel) |
| 4 · Işığın Kaynağı | 12. yaratık **ve** 26 Yeniden Doğuş | **Yükseliş** ve Kozmik Öz, **seferler**, Öz yükseltmeleri, Yıldız seviyeleri |

Ay Ormanı açıldıktan sonra Yeniden Doğuş'la ilk bölgeye dönsen de **Işık Yağmuru** yağar. Temel bekleme süresi 40–75 saniyedir. Yeterince yıldız yakalarsan x3 Çılgınlık başlar.

30 görevlik başlangıç zincirinden sonra sonsuz **Yıldız Görevleri** başlar. Her yaratığın 6 süsü var; seferlerden nadir süsler de gelebilir.

<p align="center">
  <img src="ekran/3-isik-yagmuru.png" width="200" alt="Işık Yağmuru">
  <img src="ekran/5-magaza.png" width="200" alt="Süs mağazası">
  <img src="ekran/6-isigin-kaynagi.png" width="200" alt="Işığın Kaynağı">
</p>

## Kurulum

### Tarayıcı (bilgisayar, Android, iPhone)
[tantotasto.github.io/isik-bahcesi-web](https://tantotasto.github.io/isik-bahcesi-web/) adresini aç. Kurulum gerekmez.

**iPhone'da uygulama gibi kullanmak için:** Safari'de adresi aç → **Paylaş** (yukarı ok) → **Ana Ekrana Ekle**. Oyun tam ekran açılır, ilk açılıştan sonra internetsiz de çalışır.

### Android (APK)
1. [Son sürümün sayfasından](https://github.com/tantotasto/isik-bahcesi-web/releases/latest) `IsikBahcesi.apk` dosyasını indir.
2. Dosyayı aç. Telefon sorarsa tarayıcına "bilinmeyen uygulamaları yükleme" izni ver.
3. Yeni sürüm çıktığında oyunda **Ayarlar** sekmesinde "Yeni sürüm mevcut, indir" düğmesi görünür. Yeni APK eskisinin üstüne kurulur, ilerlemen korunur.

## Bilmen gerekenler

- **Kayıt** cihazında tutulur (tarayıcıda site verisi, Android'de uygulama verisi). Hesap ya da bulut kaydı yok. Tarayıcı verisini silersen ilerleme de silinir.
- **Reklam düğmeleri şu an deneme modunda:** gerçek reklam gösterilmez, ödül birkaç saniye sonra kendiliğinden verilir.
- **Kişisel veri toplanmaz**, analiz aracı yok. Android sürümü internete yalnızca yeni sürüm kontrolü için (GitHub) bağlanır.
- **Dil:** şimdilik yalnızca Türkçe. İngilizce desteği planlanıyor.
- **Yavaş mı?** Ayarlar → Grafik kalitesi → **Düşük**.

## Son sürüm: v0.7.14

- Android: yeni sürüm çıkınca ana ekranda "Yeni sürüm hazır" bildirimi gelir; İndir ile sürüm sayfası açılır.

v0.7.13:

- Takımyıldız artık Işık Ağacı ve 5 Yeniden Doğuş ile açılıyor (önceden 8). Kilit ekranında ilerlemen görünür.
- Kaç kez Yeniden Doğduğun artık Bahçe ekranında yazıyor.
- Işık Yağmuru daha sık: 40–75 saniyede bir, Yeniden Doğuş’tan sonra da.
- Çevrimdışı kazanç düzeltmeleri: kısa ayrılıklar artık kayba uğramıyor, alınmamış dönüş ödülü yeniden açılışta görünüyor.

v0.7.12:

- Yeni özellikler açılınca kısa tanıtım kartları çıkıyor: Takımyıldız, Mağaza, Yeniden Doğuş, Işık Yağmuru, sinerji, Yıldız Görevleri, evrim, Seferler, Yükseliş ve Öz Mağazası. Her kart bir kez gösterilir.
- Yeni oyunculara kısa bir başlangıç rehberi ve bahçeye isim verme adımı.
- Ay Ormanı için 5. yaratık ve 2 Yeniden Doğuş gerekir.

v0.7.11:

- Reklam hakları ayrıldı: 15 dakikalık 2x takviye günde 10, 1 saatlik ışık günde 5 kez. Kalan hak sayısı artık gösterilmiyor.

v0.7.10:

- Reklam hakları artık bahçenin sağ kenarında küçük daireler olarak, yalnız hak hazırken görünür. 2x takviye 30 dakikadan 15 dakikaya indi.

v0.7.9:

- Ay Ormanı artık 5. yaratık ve 2 Yeniden Doğuş ister (önceden yaklaşık 5 dakikada açılıyordu). Açılmış bölgeler korunur.

v0.7.8:

- Yeni oyunculara kısa bir başlangıç rehberi: dokunma, görev, yaratık alma ve elle toplama gösterilir, sonunda bahçeye isim verilir.

v0.7.7:

- Üst satırdaki bahçe adı ekranın tam ortasında duruyor (iPhone'da sağa kayıyordu).

v0.7.6:

- Ekonomi temposu yavaşlatıldı: Yıldız Tozu bonusu kademeli artıyor, süsler ve Takımyıldız düğümleri daha değerli. Eski kayıtlarda kazanılmış bonus aynen korunur.
- Elle toplama x2 oldu; hızlı dokunurken anlık "≈ ışık/sn" kazancı görünüyor.
- Satın alma ve dokunma sesleri artık gecikmeden çalıyor.
- Reklam izlemeyen ya da tüm süsleri olan oyuncuların Yıldız Görevleri'nde takılması düzeltildi.

Tüm sürümler ve notları: [Releases](https://github.com/tantotasto/isik-bahcesi-web/releases)

## Hata ve öneri

Bir hata gördüysen ya da önerin varsa [Issues](https://github.com/tantotasto/isik-bahcesi-web/issues) sekmesinden yazabilirsin. Mümkünse cihazını, tarayıcını ve ekran görüntüsü ekle.

---

<sub>Bu depo oyunun yalnızca derlenmiş web dosyalarını ve sürüm paketlerini içerir; kaynak kod burada yayınlanmıyor. Godot Engine 4 ile yapıldı.</sub>
<br>
<sub>**English:** Işık Bahçesi ("Garden of Light") is a calm idle game made with Godot 4. [Play in the browser](https://tantotasto.github.io/isik-bahcesi-web/) or grab the [Android APK](https://github.com/tantotasto/isik-bahcesi-web/releases/latest). The game is currently Turkish only; English is planned.</sub>
