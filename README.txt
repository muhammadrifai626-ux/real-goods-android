REAL GOODS ANDROID
==================

Web App backend:
https://script.google.com/macros/s/AKfycbw7CTcz-ZBSrgsfkORumcBHMPjLaQq7es_vaLXkKPSNcBQPx8Ov2YDqqOA5pm2tr-1GxA/exec

Fitur wrapper:
- WebView fullscreen tanpa address bar
- JavaScript + DOM storage aktif
- Cookie/session login dipertahankan
- Kamera / galeri untuk Scan Gemini
- Tombol Back Android mengikuti history WebView
- Tampilan offline + tombol Coba Lagi
- Loading screen ringan
- Tidak ada library UI berat
- Min Android 6 (API 23)

BUILD APK DI ANDROID STUDIO
1. Extract folder RealGoodsAndroid.
2. Buka folder tersebut di Android Studio.
3. Tunggu Gradle Sync dan download Android SDK 35 bila diminta.
4. Build > Build App Bundle(s) / APK(s) > Build APK(s).
5. Hasil debug: app/build/outputs/apk/debug/app-debug.apk

RELEASE APK
- Build > Generate Signed App Bundle or APK > APK
- Buat keystore sendiri dan SIMPAN BAIK-BAIK.
- Jangan membagikan keystore/password ke orang lain.

CATATAN
APK tidak menyimpan GEMINI_API_KEY. API key tetap berada di Script Properties GAS.
