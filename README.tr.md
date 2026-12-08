# platform-specs

Sosyal medya ve mesajlaşma platformlarının video ve dosya yükleme sınırları; yalnız platformların resmî yardım sayfalarından.

Tarayıcıda çalışan video ve görsel araçları sunan [SociHUB](https://socihub.app) tarafından tutulur. Aynı veri [sosyal medya video ölçüleri rehberinde](https://socihub.app/tr/rehberler/sosyal-medya-video-olculeri) kullanılır.

## İçinde ne var
- `data/limits.csv` ve `data/limits.json`: kural başına bir satır; 7 platform için 62 kural: instagram (11), tiktok (8), youtube (9), x (25), whatsapp (6), discord (2), gmail (1).
- Her satırda `source_url` (değerin alındığı resmî sayfa) ve `checked` (o sayfanın son açıldığı gün) vardır. 13 resmî sayfa, 2026-11-23 ile 2026-12-08 arasında kontrol edildi.
- Platformun kendi sayfasında yazmayan değer için satır yoktur. Boşluklar tahminle doldurulmaz.

## Alanlar
| Alan | Anlamı |
|---|---|
| `platform` | Platform anahtarı: instagram, tiktok, youtube, x, whatsapp, discord, gmail. |
| `target` | Kuralın geçerli olduğu hedef, ör. `instagram-reels`, `x`, `x-api`, `youtube-encoding`. |
| `scope` | `app` uygulama ya da web sitesi · `api` geliştirici API’si · `guidance` resmî öneri sayfası. |
| `rule` | Kural adı (aşağıdaki tablo). |
| `min` | Alt sınır. Boyut ve oran `GxY` biçiminde (genişlik x yükseklik ya da oranın solu x sağı). |
| `max` | Üst sınır, `min` ile aynı biçim. |
| `allowed` | İzin verilen ya da önerilen değerler (kodek, renk örnekleme, kap). JSON’da dizi, CSV’de dikey çizgiyle ayrılmış. |
| `unit` | Birim: px, p, fps, Mbps, MB, GB, s, min, h, kHz. Oran ve değer listelerinde boş. |
| `kind` | `limit` platform uygular · `recommend` platformun önerisi · `info` bilgi. |
| `account` | Kuralın özgü olduğu hesap türü (`free`, `premium`, `nitro`). Boşsa bütün hesaplar. |
| `exclusive` | Sınırın kendisi dahil değilse `true` (tam altında ya da üstünde). Değilse boş. |
| `source_url` | Değerin alındığı resmî sayfa. |
| `checked` | Kaynak sayfanın son açıldığı gün (YYYY-AA-GG). |

## Kurallar
| Kural | Anlamı |
|---|---|
| `ratio` | En-boy oranı aralığı. |
| `min_side` | Karenin kısa kenarı. |
| `fps` | Kare hızı. |
| `duration` | Video süresi. |
| `reach_duration` | Platformun, üstünde videonun yeni izleyicilere önerilmediğini söylediği süre. |
| `video_codec` | Video kodeki. |
| `chroma` | Renk örnekleme. |
| `scan` | Aşamalı ya da geçmeli tarama. |
| `gop` | Kare grubu (GOP) yapısı. |
| `audio_rate` | Ses örnekleme hızı. |
| `audio_channels` | Ses kanal düzeni. |
| `record_duration` | Uygulama içi kameranın kaydedebildiği süre. |
| `container` | Dosya kabı (MP4, MOV, WebM). |
| `side` | Karenin her kenarı. |
| `size` | Dosya boyutu. |
| `faststart` | Dizin (moov) dosyanın başında. |
| `audio_codec` | Ses kodeki. |
| `resolution` | Kare boyutu, piksel olarak genişlik x yükseklik. |
| `resolution_portrait` | Dikey videoda kare boyutu. |
| `bitrate` | Video bit hızı. |
| `height` | Kare yüksekliği (720p, 1080p gibi). |
| `long_video` | Videonun uzun sayıldığı süre. |
| `height_long` | Uzun videoda kare yüksekliği (`long_video`). |
| `android_duration` | Android uygulamasından yüklemede süre. |
| `size_slow` | Yavaş bağlantıda dosya boyutu. |
| `height_slow` | Yavaş bağlantıda kare yüksekliği. |
| `status_duration` | Durum videosunun süresi. |
| `document_size` | Belge olarak gönderildiğinde dosya boyutu. |

## Uygulama sınırı ve API sınırı
`scope` = `api` olan satırlar geliştirici API’sini anlatır; API sınırları çoğu zaman uygulamadakinden farklıdır (en açık örnek X). `scope` = `guidance` olan satırlar yükleme sınırı değil, öneri sayfasıdır. Yalnız platformun uygulamada uyguladığını istiyorsan `scope` = `app` ve `kind` = `limit` ile süz.

## Nasıl güncel tutuluyor
Her kaynak en geç 60 günde bir ve platform bir değişiklik duyurduğunda yeniden açılır. Değişiklikler tarihiyle `CHANGELOG.md` dosyasında.

## Hata mı buldun?
Aksini söyleyen resmî sayfanın bağlantısıyla [bir kayıt aç](https://github.com/socihubapp/platform-specs/issues).

## Lisans
CC BY 4.0. Kaynak olarak “SociHUB platform-specs” yaz ve [bu depoya](https://github.com/socihubapp/platform-specs) ya da [socihub.app](https://socihub.app) adresine bağlantı ver.
