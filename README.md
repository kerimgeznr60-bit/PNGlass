# PNGlass Android

PNGlass'in Android WebView tabanlı APK projesi. GitHub Actions, her `main` dalı gönderiminde APK üretir.

## GitHub'a yükleme

1. Bu ZIP dosyasını çıkar.
2. İçindeki tüm dosya ve klasörleri GitHub'da oluşturduğun `PNGlass` deposunun kök dizinine yükle.
3. Dosyaların `.github/workflows/` dahil klasör yapısını koru.
4. `main` dalına gönderimden sonra GitHub deposunda **Actions** sekmesini aç.
5. Başarılı `Build PNGlass APK` çalışmasını seç.
6. Sayfanın altındaki **Artifacts** bölümünden `PNGlass-APK` dosyasını indir.
7. ZIP içindeki `app-debug.apk` dosyasını Android telefonuna aktar ve yükle.

## Kalıcı sürüm indirme bağlantısı

GitHub deposunda yeni bir tag oluşturup `v1.0` gibi gönderirsen `Publish PNGlass APK Release` iş akışı otomatik olarak GitHub Releases altında APK yayınlar.

## Notlar

- Bu ilk sürüm debug imzalı APK üretir; kişisel test ve kurulum için uygundur.
- Mağazaya dağıtım veya güncelleme zinciri için ayrıca kendi anahtarınla imzalanmış release APK/AAB yapılandırılmalıdır.
- PNGlass HTML dosyası Android uygulamasının içine gömülüdür.
- Dosya seçici WebView üzerinden Android dosya seçiciyi açar.
