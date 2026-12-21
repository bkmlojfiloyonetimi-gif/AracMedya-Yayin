# Ortak M3U kaynakları

Yalnızca uygulama kullanıcılarına dağıtma hakkınız olan M3U dosyalarını ekleyin.

Yöneticiler dosyaları ortak kataloğa ekleyip etkinleştirmek için [M3U yönetim panelini](../lists-admin.html) kullanabilir. `live` türünde etkinleştirilen kaynaklar kullanıcıların Canlı TV listelerine otomatik eklenir. Kullanıcıların uygulama içinden eklediği kişisel M3U adresleri cihazlarında ayrı olarak saklanır.

1. GitHub deposunda `lists` klasörünü açıp **Add file → Upload files** ile `.m3u` dosyanızı yükleyin ve değişikliği kaydedin.
2. `media_catalog.json` dosyasını düzenleyin; `sources` dizisine dosyanız için bir kayıt ekleyin. Dosya adresi şu biçimdedir:
   `https://raw.githubusercontent.com/bkmlojfiloyonetimi-gif/AracMedya-Yayin/main/lists/dosya-adi.m3u`
3. Kaydı `enabled: true` ve doğru türle (`film`, `series`, `live` veya `radio`) ekleyin. Uygulama kataloğu açılışta yeniler; ilgili ekrandaki **Yenile** düğmesi de kaynakları tekrar indirir.

Örnek dizi kaydı:

```json
{
  "id": "licensed-series",
  "name": "Diziler",
  "type": "series",
  "url": "https://raw.githubusercontent.com/bkmlojfiloyonetimi-gif/AracMedya-Yayin/main/lists/diziler.m3u",
  "enabled": true
}
```

Her `id` benzersiz olmalıdır. Bir kaynağı geçici olarak kapatmak için `enabled` değerini `false` yapabilirsiniz. Dizi/bölüm adları `Dizi adı**1. Sezon 1. Bölüm` biçiminde olursa uygulama dizi → sezon → bölüm olarak gruplar. Uygulama kataloğu ağ yokken son başarılı kataloğu önbellekten kullanır.
