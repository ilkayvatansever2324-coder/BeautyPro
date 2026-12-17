# BeautyPro Android

BeautyPro, güzellik salonları için müşteri, randevu, hizmet, personel ve gelir-gider takibi sunan bir Android WebView demo uygulamasıdır.

## APK'yı GitHub üzerinden oluşturma

Bu depo kökünde `app/`, `build.gradle`, `settings.gradle` ve `.github/workflows/android-build.yml` bulunmalıdır.

1. Bu ZIP'i açın.
2. İçindeki **tüm dosya ve klasörleri** GitHub deponuzun ana dizinine yükleyin. `app` ve `.github` klasörleri gizli/alt klasörler olarak kalmalı; dosyaları başka bir klasörün içine taşımayın.
3. GitHub'da **Actions** sekmesini açın.
4. **Build BeautyPro APK** iş akışını seçin.
5. **Run workflow** düğmesine basın.
6. İşlem yeşil tik ile tamamlanınca çalışmaya girin.
7. Sayfanın altındaki **Artifacts** bölümünden `BeautyPro-debug-apk` dosyasını indirin.
8. İndirilen artifact ZIP'ini telefonda açın; içindeki `app-debug.apk` dosyasını kurun.

Ayrıca `main` veya `master` dalına yeni commit gönderildiğinde iş akışı otomatik çalışır.

## Gerekli yapı

- Java 17
- Android Gradle Plugin 8.7.3
- Gradle 8.9
- Android SDK Platform 35
- Minimum Android sürümü: API 23

GitHub Actions iş akışı bu araçları otomatik kurar; bilgisayarınıza Android Studio kurmanız gerekmez.

## Yerel derleme

Android Studio ile bu klasörü açın ve **Build > Build Bundle(s) / APK(s) > Build APK(s)** seçin.

## Prototip sınırları

- Bu kaynak kod ZIP'i APK dosyası değildir; APK GitHub Actions veya Android Studio ile derlenir.
- Çıktı `debug APK` test sürümüdür; Play Store yayını için imzalı release/AAB ve ek yayın hazırlığı gerekir.
- Uygulama HTML demosunu cihaz içindeki WebView'de açar. Demo verileri cihaz/tarayıcı depolamasında kalır.
- Bulut veritabanı, gerçek kullanıcı doğrulaması, çok işletmeli güvenli veri ayrımı, gerçek ödeme, SMS ve WhatsApp entegrasyonları bu prototipte yoktur.
- Giriş ekranı demo amaçlıdır; gerçek güvenli kimlik doğrulaması değildir.
