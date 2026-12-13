MX KING LED CONTROLLER — PROJECT ANDROID

Status:
- Ini adalah project Android Studio yang membungkus prototipe LED Mapping dalam aplikasi Android WebView.
- Belum berupa APK yang sudah dikompilasi.
- Belum terhubung ke ESP8266; kontrol warna/brightness/efek masih simulasi UI.

CARA MEMBUAT APK (Windows):
1. Install Android Studio versi terbaru.
2. Ekstrak folder MXKing_LED_Android.
3. Buka Android Studio > Open > pilih folder MXKing_LED_Android.
4. Tunggu Gradle Sync selesai. Jika diminta, install Android SDK Platform 35 dan Android Gradle Plugin yang disarankan.
5. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Setelah selesai, klik "locate" pada notifikasi Build. APK debug ada di app/build/outputs/apk/debug/app-debug.apk.

Fitur prototipe yang tersedia:
- Tambah titik dengan tombol Tambah LED lalu sentuh lokasi pada gambar.
- Geser titik LED.
- Ketuk titik untuk membuka popup jumlah LED (+/-), ubah nama, dan hapus titik.
- Total titik dan total LED otomatis.
- Pilihan warna, brightness, efek, speed, dan tombol power demo.

Catatan pengembangan:
- Pin data WS2812B, jenis board ESP8266, mode Wi-Fi, urutan LED fisik, dan protokol komunikasi belum ditentukan.
