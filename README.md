# OZI-MUSIC

Windows masaüstünde, simgelerin arkasında çalışan müzik paneli: dönen plak, zamanlı şarkı sözleri, görselleştirici, saat ve hava durumu. Spotify'ın Windows uygulamasında çalan şarkıyı izler.

## Kurulum

1. Bilgisayarında Spotify'ın Windows uygulaması kurulu olsun.
2. **Releases** bölümünden `OZI-MUSIC-Kurulum-0.1.0.exe` dosyasını indir ve çalıştır.
3. Dosya imzasız olduğu için Windows "Bilgisayarınızı korudu" uyarısı verebilir. Devam etmek istersen **Ek bilgi → Yine de çalıştır**'a bas. Akıllı Uygulama Denetimi açık olan bilgisayarlar dosyayı tamamen engelleyebilir.

## Spotify girişi (isteğe bağlı)

Giriş yalnızca sıradaki şarkıların kartları içindir. Plak, durdur/devam, sözler ve görselleştirici girişsiz çalışır.

Açılan pencereye bir Spotify **Client ID** yazılır. Spotify bir Client ID'yi en fazla 5 kişiye açtığı için herkes kendininkini oluşturur (Spotify Premium gerekir). Adımlar pencerede yazar. Pencereyi sonradan açmak için: saatin yanındaki OZI simgesine sağ tık → **Spotify hesabı**.

## Bilmen gerekenler

- Söz bulmak için çalan ve sıradaki şarkının adı, sanatçısı ve süresi [LRCLIB](https://lrclib.net)'e gönderilir.
- Görselleştirici sistem sesini, plak ise farenin yerini ve sol tıkı okur. Giriş yapıldığında Spotify penceresindeki tık, Enter ve Q da izlenir. Bunlar kaydedilmez ve gönderilmez.
- Spotify erişim anahtarı yalnızca bu bilgisayarda, Windows ile şifrelenmiş olarak durur.
- Hava durumu, Windows'un bildirdiği konuma göre gelir. Yaklaşık konum (1 km) yalnızca Open-Meteo'ya gönderilir, kaydedilmez. Görünmüyorsa Windows **Ayarlar → Gizlilik ve güvenlik → Konum** bölümünde konumu ve masaüstü uygulamalarının iznini aç. Kaynak: [Open-Meteo.com](https://open-meteo.com) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- Arka plan fotoğrafı: NASA/NOAA Blue Marble.

OZI-MUSIC, Spotify'ın ürünü değildir ve Spotify tarafından onaylanmamıştır.
