# BeautyPro Android projesi

Bu proje, BeautyPro HTML demosunu Android WebView içinde açan bir prototiptir.

## APK oluşturma (GitHub Actions ile)
1. ZIP'i çıkarıp içindeki `BeautyPro_Android_Projesi` klasörünü kendi GitHub hesabında yeni bir depoya yükle.
2. Depoda **Actions** sekmesine gir.
3. **Build BeautyPro APK** iş akışını seçip **Run workflow** düğmesine bas (veya `main` dalına yükleme yap).
4. İşlem tamamlanınca çalışmanın altındaki **Artifacts** bölümünden `BeautyPro-debug-apk` dosyasını indir.
5. ZIP içindeki `app-debug.apk` dosyasını Android telefona aktar ve kurulum izni vererek yükle.

## Yerel derleme
Android Studio'da bu klasörü açıp Gradle senkronizasyonunu bekle. Ardından **Build > Build Bundle(s) / APK(s) > Build APK(s)** seç.

## Önemli sınırlar
- Bu kaynak proje henüz APK değildir; APK GitHub Actions veya Android Studio üzerinde derlenmelidir.
- Üretilen debug APK test amaçlıdır; Play Store için imzalı release/AAB gerekir.
- Demo verileri cihazda tutulur. Bulut, gerçek hesap doğrulama, çok işletmeli güvenli veri ayrımı, ödeme ve mesajlaşma altyapısı bulunmaz.
- Demo giriş ekranı gerçek kimlik doğrulaması değildir.
