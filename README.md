# Real Goods Android

Aplikasi Android ringan untuk Web App Real Goods.

URL produksi sudah tertanam:
https://script.google.com/macros/s/AKfycbw7CTcz-ZBSrgsfkORumcBHMPjLaQq7es_vaLXkKPSNcBQPx8Ov2YDqqOA5pm2tr-1GxA/exec

## Fitur wrapper
- Full-screen WebView tanpa address bar Chrome
- JavaScript, DOM storage, cookies aktif untuk GAS
- Kamera / galeri untuk input Scan Gemini
- Back Android mengikuti history WebView
- Progress loading
- Halaman offline ringan
- Ikon vector Real Goods
- Min Android 6.0 (API 23)

## Build APK
1. Buka folder ini di Android Studio terbaru.
2. Tunggu Gradle Sync selesai.
3. Build > Build APK(s).
4. APK debug biasanya berada di `app/build/outputs/apk/debug/app-debug.apk`.

Untuk distribusi internal permanen, gunakan Build > Generate Signed App Bundle or APK dan buat keystore milik Real Goods.

## Build APK via GitHub Actions

Project ini sudah memiliki workflow `.github/workflows/build-apk.yml`.

1. Buat repository GitHub baru.
2. Upload seluruh isi folder `RealGoodsAndroid` ke root repository (jangan upload folder pembungkus di atasnya).
3. Buka tab **Actions** → **Build Real Goods APK** → **Run workflow**.
4. Setelah job selesai hijau, buka run tersebut lalu download artifact **RealGoods-debug-apk**.
5. Extract artifact ZIP; di dalamnya ada `app-debug.apk` yang bisa dipindahkan ke Android dan di-install.

Workflow memakai Java 17 dan Gradle 8.9 agar cocok dengan Android Gradle Plugin project ini.
