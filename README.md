# Kafa Kafaya 💘🎲

2–8 kişilik parti ve quiz oyunu uygulaması (Android).

**İçerik:** 176 bilgi sorusu, 70 'Beni tanıyor musun' sorusu, 70 emoji bulmacası, 102 yasaklı kelime kartı, 78 doğruluk/cesaret kartı, 60 'Bu mu O mu' ikilisi, 97 sıcak patates kategorisi, Alnında için 7 kategoride 300+ kelime.

## İçindeki oyunlar
- 🕵️ **Casus Kim?** (3+ kişi): Herkes aynı yeri görür, biri casustur; sorgulayın ve oylayın
- 👑 **Kim Daha Olası?** (3+ kişi): 3-2-1'de herkes birini gösterir, taç toplanır
- ✋ **Ben Daha Önce Hiç...** (2+ kişi): Masum itiraf cümleleri
- 🟠 **Alnında**: Telefonu alnına koy, partnerin anlatsın; aşağı eğ = doğru, yukarı kaldır = pas (7 kategori + karışık)
- 🥔 **Sıcak Patates**: Kategoriden bir şey söyle, pas ver; patates gizli bir sürede patlar
- 🧠 **Bilgi Yarışması**: 10 soru, 20 saniye süre, hızlı cevaba bonus puan (48 soruluk havuz)
- 💞 **Beni Tanıyor musun?**: Partnerinin cevabını tahmin et, o onaylasın
- 🎬 **Emoji Tahmin**: Film ve atasözü bulmacaları, ilk bilen kazanır
- 🗣️ **Yasaklı Kelimeler**: Tabu tarzı, 60 saniye
- 🔥 **Doğruluk mu Cesaret mi**: Tatlı ve romantik sorular ve görevler
- ⚖️ **Bu mu O mu?**: Partnerinin seçimini gizlice tahmin et
- 🏆 **Geceyi bitir**: Kazanan, konfeti ve kaybedene tatlı bir ceza

Puanlar telefonda saklanır. Geri tuşu oyundan menüye döner. Sesli efektler ve titreşim var.

APK sabit bir anahtarla imzalanır (`app/quizgecesi.jks`), yeni sürümler eskisinin üzerine kurulur.

## APK nasıl derlenir

### Android Studio ile (en kolay)
1. Android Studio'yu aç → **Open** → bu `QuizGecesi` klasörünü seç.
2. Gradle senkronizasyonunun bitmesini bekle (ilk seferde internetten paket indirir).
   - "SDK bulunamadı" derse: **Tools → SDK Manager**'dan **Android 14 (API 34)** kur.
3. Menüden **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
4. Sağ altta çıkan bildirimden **locate**'e tıkla. APK burada olur:
   `app/build/outputs/apk/debug/app-debug.apk`

### Komut satırıyla
```bash
# Windows
gradlew.bat assembleDebug
# macOS / Linux
./gradlew assembleDebug
```
(JDK 17 ve Android SDK kurulu olmalı. `local.properties` içine `sdk.dir=...` yolunu yaz ya da `ANDROID_HOME` ayarla.)

## Telefona kurma
- APK'yı telefona at (WhatsApp'tan kendine, Drive, USB kablosu...).
- Dosyaya dokun → "Bilinmeyen kaynaklardan yüklemeye izin ver" uyarısında izin ver → **Yükle**.
- Ya da telefon USB ile bağlıysa Android Studio'da ▶ **Run** tuşu doğrudan kurar.

## Soruları değiştirmek
Tüm içerik `app/src/main/assets/index.html` dosyasının başındaki listelerde:
`QUIZ`, `KNOW`, `EMOJI`, `TABOO`, `TRUTH`, `DARE`, `THISTHAT`.
Yeni satır ekleyip tekrar derlemen yeterli. Dosyayı bilgisayarda tarayıcıyla açıp önce deneyebilirsin.

## Teknik
- Saf Android `Activity` + `WebView`, harici kütüphane yok.
- AGP 8.5.2, Gradle 8.7, compileSdk/targetSdk 34, minSdk 26 (Android 8.0+).
